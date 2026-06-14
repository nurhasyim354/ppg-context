

# Konteks Proyek PPG

Project ini adalah aplikasi SaaS untuk tracking progress penguasaan siswa terhadap materi pada setiap daerah.
Mencakup manajemen materi, manajemen guru, manajemen acara, manajemen siswa, kehadiran siswa, manajemen tingkatan siswa, manajemen wilayah.
Struktur wilayah: Daerah → Desa → Kelompok.
Orang tua dapat memantau progress materi dan kehadiran anaknya (melalui API `my-children`; UI khusus orang tua belum ada di routing utama).
Harus mobile friendly, pengguna orang awam IT, harus simpel.

**Aktor pada aplikasi ini:**
- Super admin
- Admin (pusat)
- Admin Daerah / Admin Desa / Admin Kelompok (mutasi data dibatasi cakupan Person tertaut)
- Siswa (ada di kelompok)
- Guru
- PJP Kelompok / PJP Desa (Penanggung Jawab Program — penugasan via `programOfficers`, beberapa person per wilayah)
- Orang tua siswa (bisa memiliki anak lintas kelompok/desa/daerah)

**Acara** bisa diadakan di tingkat daerah, desa, atau kelompok.

---

## Struktur Workspace

Workspace di `/home/nurhasyim/local/sources/ppg` berisi dua repo independen (masing-masing punya `.git` sendiri):

| Folder | Peran |
|--------|-------|
| `ppg-api/` | Backend REST API (Node/Express + TypeScript + MongoDB) |
| `ppg-ui/` | Frontend SPA (React + TypeScript + MUI + Tailwind) |
| `ppg-scripts/` | Helper scripts — **abaikan** |

Tidak ada `docker-compose` di root; masing-masing punya `Dockerfile` sendiri.

---

## ppg-api

**Stack:** Node.js, Express 4, TypeScript, MongoDB (driver resmi), JWT (`jsonwebtoken`), Google OAuth (`google-auth-library`), bcryptjs, express-validator, dayjs.

**Struktur src:**
```
src/
├── index.ts              # bootstrap Express, mount semua route ke /api
├── config/               # env.ts, database.ts (MongoClient singleton), cors, logger
├── controllers/          # BaseController + controller per domain
├── routes/               # satu file per domain
├── models/               # BaseModel (CRUD generik + pagination) + model per koleksi
├── middleware/           # auth.ts (JWT Bearer), validator, logger, dateConverter
├── services/
├── types/
└── utils/
```

**Cara jalankan:**
```bash
npm run dev    # ts-node-dev
npm run build && npm start   # produksi
```

**Env wajib:** `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `MONGODB_URI`, `JWT_SECRET`, `PORT`  
**Env opsional:** `MONGODB_DB_NAME` (default `ppg-db`), `JWT_EXPIRES_IN`, `GOOGLE_REDIRECT_URI`, `CORS_ALLOWED_ORIGINS`. WhatsApp OTP: **`WHATSAPP_LOGIN_ENABLED`** (`true` untuk mengaktifkan endpoint/UI companion login WA); lalu `WHATSAPP_SEND_ENABLED`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_OTP_TEMPLATE_NAME`, `WHATSAPP_OTP_TEMPLATE_LANG`, `WHATSAPP_GRAPH_API_VERSION`.

### Model MongoDB (koleksi utama)

| Koleksi | File | Field utama |
|---------|------|-------------|
| `people` | `models/Person.ts` | `name`, `birthDate`, `gender`, `idKelompok/idDesa/idDaerah`, **`idLevel?`** (opsional; kosong → jenjang dari umur via `personLevelService`), `idMother/idFather`, `profileImageStr?` (JPEG base64, maks. 100 KB), kontak, dll. |
| `users` | `models/User.ts` | `email`, `phone?`, `password?`, `nama`, `role`, `googleId?`, `idPerson?`, `idChildren[]`, **`userRoles[]`** (opsional, disimpan di Mongo untuk beberapa peran sekaligus). **`email`** = identitas/login **Google**; **`phone`** (format kanonik, mis. `628…`) = identitas/login **WhatsApp** (OTP). Admin dapat mengatur `phone` lewat API/UI manajemen pengguna (kosongkan untuk menghapus). |
| `whatsapp_otps` | `models/WhatsAppOtp.ts` | Hash OTP login WhatsApp per nomor (`phone`, `codeHash`, `expiresAt`, TTL indeks) |
| `regions` | `models/Region.ts` | `name`, `type` (daerah\|desa\|kelompok), `idDaerah?`, `idDesa?` |
| `levels` | `models/Level.ts` | `name`, `startAge`, `endAge` |
| `materials` | `models/Material.ts` | `title`, `level`, `startAge/endAge`, `part`, `category`, `content`, `position`, **`idKelompok?` / `idDesa?` / `idDaerah?`** (opsional; kosong = materi global) |
| `meetings` | `models/Meeting.ts` | `name`, **`idLevels: string[]`** (min 1; wajib; filter/query hanya pakai field ini), `materialCategories`, jadwal, `notes`, scope wilayah (`idKelompok/idDesa/idDaerah`), template/recurrence. Logika tingkat: `meetingLevelService.ts` |
| `meetingParticipants` | `models/MeetingParticipant.ts` | `idMeeting`, `idPerson`, `status` (h/a/i/s), `attendAt/leaveAt` |
| `teachers` | `models/Teacher.ts` | `idPerson`, `idLevel`, referensi wilayah |
| `programOfficers` | `models/ProgramOfficer.ts` | Penugasan **PJP** (Penanggung Jawab Program): `idPerson`, `assignmentRole` (`pjp_kelompok` \| `pjp_desa`), `idKelompok?` / `idDesa?` / `idDaerah?`. Beberapa person boleh ditugaskan per wilayah. Peran `pjp_*` di JWT dihitung dari koleksi ini (mirip `teacher` dari `teachers`). |
| `facilities` | `models/Facility.ts` | Sarana/prasarana per wilayah: `name`, `acquisitionDate?`, `decommissionDate?`, `notes?`, tepat salah satu `idKelompok` / `idDesa` / `idDaerah` |
| `musyawaroh` | `models/Musyawaroh.ts` | Catatan musyawaroh PJP: `musyawarohDate`, `jenisMusyawaroh` (`pra_5_unsur` \| `5_unsur` \| `kbm` \| `penyampaian_5_unsur`), `idDesa` (wajib), `idKelompok?` (opsional), `hasilMusyawaroh` |
| `monitoringEntries` | `models/MonitoringEntry.ts` | Entri manual laporan monitoring per kelompok/bulan: `values` (key→teks), `kendala?`, `saran?` |
| `materialProgress` | `models/MaterialProgress.ts` | `idPerson`, `idMaterial`, `progressPercentage`, `notes?`, `notesUpdatedAt?`, `notesBy?` (idPerson guru penulis catatan), metadata materi |
| `notificationReads` | `models/NotificationRead.ts` | `idUser`, `notificationKey`, `readAt` — penanda notifikasi sudah dibaca per user |

Semua dokumen punya `_id`, `createdAt`, `updatedAt` dari `BaseDocument`.

### Endpoint API — inventaris lengkap (base `/api`)

Respons standar: `{ status, message?, data?, pagination? }` dari `BaseController`.  
Pencarian umum: `POST …/search` dengan body filter + opsi sort + `page` / `pageSize`.

**Env opsional QR:** **`QR_TOKEN_SECRET`** (default pakai `JWT_SECRET`), **`QR_MEETING_ATTENDANCE_EXPIRES_IN`** (mis. `36h`), **`QR_KELOMPOK_REGISTER_EXPIRES_IN`** (mis. `168h`).

#### `/api/qr`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/redeem-meeting-attendance` | Bearer | Body `{ token }`. JWT QR acara. Jika belum ada baris peserta: **pendaftaran otomatis** bila wilayah person sesuai acara dan umur cocok **salah satu** tingkat di `idLevels` acara — lalu status **hadir**. Jika sudah peserta: hanya perbarui hadir. |
| POST | `/redeem-kelompok-register` | — | **Tanpa middleware auth.** Dengan Bearer + body hanya `{ token }` + JWT berisi `idPerson`: mutasi Person tertaut. **Atau** body lengkap registrasi publik (`name`, `gender`, `birthDate`, minimal salah satu `phone`/`email`) tanpa Bearer — mutasi/buat Person. Jika body berisi field formulir registrasi, Bearer **diabaikan** (jalur publik). |

**Pembuatan token QR:**  
- `POST /api/meetings/:id/qr-attendance-token` — admin wilayah (`manageOnly`-scope) atau guru dengan penugasan wilayah/tingkat yang cocok dengan acara. Respons: `{ token, meetingId, expiresAt }`.  
- `POST /api/regions/:id/qr-register-token` — `id` harus wilayah bertipe **kelompok**; pemanggil harus boleh mengelola wilayah itu (`canManageExistingRegion`). Respons: `{ token, idKelompok, kelompokName?, expiresAt }`.

**UI:** tautan publik `/qr/meeting-attendance?t=…` (perlu login untuk redeem); **`/qr/kelompok-register?t=…` boleh dipakai tanpa login** (isi formulir di halaman); pengguna yang sudah punya akun tertaut Person tetap bisa redeem otomatis dengan Bearer.

#### `/api/auth`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/login` | — | Body `{ email, password }`; JWT + user (nama & `profileImageStr` dari Person jika tertaut) |
| POST | `/google` | — | Body `{ code }` OAuth; upsert user Google; JWT + objek user (terisi `idPerson` jika email cocok dengan `Person`) |
| POST | `/whatsapp/request-otp` | — | Aktif jika **`WHATSAPP_LOGIN_ENABLED`**. Jika **`WHATSAPP_SEND_ENABLED=false`**, body respons menyertakan **`otp`** dan **`devOtpHint`** (kode yang sama) untuk pengembangan |
| POST | `/whatsapp/verify` | — | Aktif jika **`WHATSAPP_LOGIN_ENABLED`**. Body `{ phone, code }` … |
| GET | `/profile` | Bearer | Profil user login; **`nama`**, **`email`**, **`phone`**, **`profileImageStr`**, **`gender`** diambil dari **Person** dulu (jika tertaut), fallback ke User (`data` juga: `foto`, `role`, `userRoles`, `idPerson`, `googleId`) |
| PUT | `/profile` | Bearer | Body `{ fullName?, email?, phone?, newPassword? }` — tanpa password saat ini; jika akun punya Person tertaut, field yang sama (`name`, `email`, `phone`) ikut diperbarui di koleksi `people` |

#### `/api/people`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar person + pagination |
| POST | `/import-kelompok` | Bearer + **manageOnly** | Body `{ idKelompok, rows[] }`. Impor anggota ke satu kelompok; duplikat dicek **fuzzy nama + tanggal lahir** (threshold 82%) terhadap person di desa yang sama. Status per baris: `created`, `duplicate`, `duplicate_other`, `duplicate_batch`, `invalid`, `error`. Maks. 2000 baris. |
| GET | `/:id` | Bearer | Detail person |
| GET | `/:id/dashboard` | Bearer | Ringkasan dashboard: person + kelompok, % kehadiran, % progress materi agregat, **`teacherNotesThisWeekCount`** (catatan guru diperbarui minggu ISO ini), acara mendatang per level, materi per kategori (current/prev level), dll. |
| GET | `/:id/family` | Bearer | Ayah, ibu, anak (via `idFather`/`idMother` pada anak + `User.idChildren` akun terkait), pasangan (co-parent dari anak), saudara |
| POST | `/self-register` | Bearer | Registrasi person pertama kali oleh pengguna yang belum punya `idPerson`; tautkan ke akun login, kembalikan JWT baru + profil user |
| POST | `/create` | Bearer + **manageOnly** | Buat person (+ validator) |
| PUT | `/:id` | Bearer + **manageOnly** | Update |
| PATCH | `/:id/profile-image` | Bearer | Body `{ profileImageStr }` (data URL JPEG base64, maks. 100 KB). Diizinkan untuk diri sendiri, orang tua anak, atau **manageOnly**. |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus |

#### `/api/regions`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar wilayah + filter |
| GET | `/all/:type` | Bearer | Semua region untuk `type` (mis. daerah/desa/kelompok) |
| GET | `/:id` | Bearer | Detail |
| POST | `/create` | Bearer + **manageOnly** | Buat. **`type: daerah`** → hanya **`super_admin`**. Desa/kelompok: **`super_admin` / `admin`** bebas; **`admin_daerah` / `admin_desa`** hanya dalam hierarki Person mereka (lihat RBAC). **`admin_kelompok`** tidak boleh menambah wilayah baru. |
| PUT | `/:id` | Bearer + **manageOnly** | Update — hanya wilayah dalam cakupan user (kecuali bypass admin utama). |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus — sama seperti update. |

#### `/api/materials`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar materi |
| GET | `/categories` | Bearer | Daftar kategori |
| GET | `/:id` | Bearer | Detail |
| POST | `/create` | Bearer + **manageOnly** | Buat |
| PUT | `/:id` | Bearer + **manageOnly** | Update |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus |

**Materi:** CRUD memakai **`manageOnly`**. Dokumen tanpa `idKelompok/idDesa/idDaerah` adalah **materi global** (hanya `super_admin` / `admin`). Untuk materi per wilayah, isi **tepat salah satu** dari `idKelompok`, `idDesa`, atau `idDaerah`. Judul tidak lagi dijamin unik global (unik per kombinasi judul + lingkup materi). Setelah upgrade, jika deployment memakai indeks unik lama pada `title`, hapus manual di Mongo jika bentrok.

#### `/api/levels`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar tingkatan |
| GET | `/:id` | Bearer | Detail |
| POST | `/create` | Bearer + **adminOnly** | Buat |
| PUT | `/:id` | Bearer + **adminOnly** | Update |
| DELETE | `/:id` | Bearer + **adminOnly** | Hapus |

#### `/api/meetings`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar acara. Body standar `filters`, `page`, `pageSize`, `options`. **`templatesOnly: true`** (opsional): hanya dokumen **template** — tidak punya `idMeetingTemplate` bermakna (`$exists: false`, `null`, atau `''`); dipakai `/admin/meetings`. Tanpa flag ini, filter sepenuhnya dari `filters` + cakupan baca user. |
| POST | `/normalize-orphan-templates` | Bearer + **manageOnly** | Body `{ idKelompok?, idDesa?, idDaerah? }` (minimal satu). Rapikan rekaman jadwal **akar** tanpa `idMeetingTemplate` valid (hapus null/string kosong, isi `occurrence` default `weekly` jika kosong) untuk wilayah itu — berguna setelah data legacy/import. |
| POST | `/clone-templates-from-peer-kelompok` | Bearer + **manageOnly** | Body `{ targetIdKelompok }`. Jika kelompok target **belum** punya template acara (akar), salin dari kelompok lain dengan **jumlah template akar terbanyak**; jika sama, dipilih `_id` kelompok terkecil (string). |
| GET | `/:id` | Bearer | Detail |
| POST | `/create` | Bearer + **manageOnly** | Buat acara. Body: `idLevels: string[]` (min 1, maks. 5); respons menyertakan `levels[]`. |
| POST | `/start/:id` | Bearer | Mulai dari template/instance → buka detail pertemuan aktual (dipakai guru dari dashboard) |
| POST | `/:id/sync-participants` | Bearer | Sinkron peserta: tambah yang eligible (multi-level), hapus yang tidak cocok |
| PATCH | `/:id/journal` | Bearer | Perbarui **instance** acara (`idMeetingTemplate` ada): `name`, `notes`, `meetingDate` (minimal satu field). Guru dengan penugasan wilayah/tingkat yang cocok; atau pengguna **`manageOnly`** yang **cakupan wilayahnya mencakup acara tersebut** (lihat RBAC di bawah). |
| PUT | `/:id` | Bearer + **manageOnly** | Update (termasuk `idLevels`) |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus |

#### `/api/meetingParticipants`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar peserta + pagination |
| GET | `/:id` | Bearer | Satu peserta |
| POST | `/create` | Bearer + **manageOnly** | Tambah peserta |
| PUT | `/:id` | Bearer + **manageOnly** | Update peserta |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus |
| GET | `/meeting/:meetingId` | Bearer | Peserta acara yang **cocok tingkat** (`idLevels`): `person.idLevel` override, else umur vs rentang tingkat (anchor **1 Juli tahun ajaran** dari tanggal acara) |
| GET | `/person/:personId` | Bearer | Riwayat peserta per orang |
| GET | `/status/:status` | Bearer | Filter status (`h`/`a`/`i`/`s`) |
| PUT | `/:id/attendance` | Bearer | Update kehadiran (jam datang/pulang, status) |
| GET | `/meeting/:meetingId/stats` | Bearer | Statistik kehadiran untuk satu meeting |

**Status kehadiran:** `h` hadir, `a` tidak hadir, `i` izin, `s` sakit.

#### `/api/users`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer + **adminOnly** | Daftar user |
| PUT | `/:id` | Bearer + **adminOnly** | Update user. Menetapkan **`role: super_admin`** hanya jika pemanggil **`super_admin`** (tidak boleh mengangkat user baru menjadi super admin dari akun `admin` saja). |
| DELETE | `/:id` | Bearer + **adminOnly** | Hapus user |
| GET | `/my-children` | Bearer | Daftar anak yang dipantau (`idChildren`) |
| POST | `/my-children` | Bearer | Tambah anak ke pantauan |
| DELETE | `/my-children/:idPerson` | Bearer | Hapus dari pantauan |

#### `/api/teachers`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar guru |
| GET | `/dashboard` | Bearer | Agregat dashboard guru: jumlah siswa per jenjang, `levelProgresses`, daftar meeting template (untuk halaman lain), **`studentSpotlights`** `{ top, needsAttention }` (peringkat progress materi per siswa dalam penugasan guru). |
| GET | `/attendance-recap` | Bearer | Query `from`, `to` (YYYY-MM-DD). Rekap kehadiran siswa (matriks per tanggal) untuk instance acara di penugasan guru; rentang maks. 120 hari. |
| GET | `/:id` | Bearer | Detail guru |
| POST | `/create` | Bearer + **manageOnly** | Buat |
| PUT | `/:id` | Bearer + **manageOnly** | Update |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus |

#### `/api/program-officers`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar penugasan PJP + filter cakupan baca |
| GET | `/:id` | Bearer | Detail penugasan |
| POST | `/create` | Bearer + **manageOnly** | Body `{ idPerson, assignmentRole, idKelompok? \| idDesa? }` |
| PUT | `/:id` | Bearer + **manageOnly** | Update penugasan |
| DELETE | `/:id` | Bearer + **manageOnly** | Hapus penugasan |

#### `/api/facilities`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar sarana/prasarana + filter cakupan |
| GET | `/:id` | Bearer | Detail sarana |
| POST | `/create` | Bearer + **manageOrPjpOnly** | Buat — wajib tepat satu wilayah (`idKelompok` / `idDesa` / `idDaerah`); PJP hanya pada penugasan wilayah |
| PUT | `/:id` | Bearer + **manageOrPjpOnly** | Update |
| DELETE | `/:id` | Bearer + **manageOrPjpOnly** | Hapus |

#### `/api/musyawaroh`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar musyawaroh + filter cakupan |
| GET | `/:id` | Bearer | Detail musyawaroh |
| POST | `/create` | Bearer + **manageOrPjpOnly** | Buat — wajib `musyawarohDate`, `jenisMusyawaroh`, `idDesa`, `hasilMusyawaroh`; `idKelompok` opsional (harus dalam desa) |
| PUT | `/:id` | Bearer + **manageOrPjpOnly** | Update |
| DELETE | `/:id` | Bearer + **manageOrPjpOnly** | Hapus |

#### `/api/reports`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/pjp-monitoring` | Bearer | Body `{ idKelompok, from, to }` (YYYY-MM-DD). Laporan monitoring + sarana per bulan dalam rentang (maks. 12 bulan). Data otomatis dari siswa/guru/acara/musyawaroh/sarana; baris «Berapa kali pengajian» = jumlah instance acara (`idMeetingTemplate`) per tingkat per bulan; entri manual dari `monitoringEntries`. |
| PUT | `/pjp-monitoring/entries` | Bearer + **manageOrPjpOnly** | Upsert nilai manual per bulan: `{ idKelompok, year, month, key?, value?, kendala?, saran? }` |

#### `/api/notifications`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| GET | `/` | Bearer | Daftar notifikasi belum dibaca: catatan guru materi (diri sendiri + anak di `idChildren`), penugasan guru, penugasan PJP |
| POST | `/mark-read` | Bearer | Body `{ keys: string[] }` — tandai notifikasi sudah dilihat (disembunyikan dari badge/menu) |

#### `/api/progress/materialProgress`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| POST | `/search` | Bearer | Daftar progress + pagination |
| POST | `/bulkUpdate` | Bearer | Body **array** `CreateMaterialProgressDTO[]`; upsert bulk + auto-create progress 0 untuk materi yang belum ada |
| GET | `/byPerson/:idPerson` | Bearer | Query opsional `categories` (comma-separated); progress belum 100% |
| POST | `/:idPerson` | Bearer | Body search options; progress orang tersebut + join data `material` |
| PUT | `/:id` | Bearer | Update satu dokumen progress |
| DELETE | `/:id` | Bearer | Hapus |

#### `/api/stats`
| Method | Path | Auth | Keterangan |
|--------|------|------|------------|
| GET | `/admin-summary` | Bearer + **adminOnly** | Total siswa (person), pengguna, acara; rata-rata progress materi; chart 12 bulan: jumlah meeting, tingkat kehadiran (berdasarkan update participant), dll. |

---

## RBAC backend (`middleware/auth.ts`, `constants.ts`, `services/manageScopeService.ts`, `services/readScopeFilterService.ts`)

| Middleware | Role yang diizinkan (cek gabungan `role` + `userRoles[]` JWT) |
|------------|---------------------|
| `auth` | JWT valid |
| `adminOnly` | `super_admin`, `admin` |
| `manageOnly` | `super_admin`, `admin`, `admin_daerah`, `admin_desa`, `admin_kelompok` |
| `requireRoles(...)` | Argumen apa pun; cocokkan ke gabungan `role` + `userRoles[]` |

**Cakupan wilayah untuk `admin_daerah` / `admin_desa` / `admin_kelompok`:** dihitung dari **`Person`** yang tertaut ke pengguna lewat **`idPerson`** di JWT (`idKelompok`, `idDesa`, `idDaerah` pada dokumen person harus konsisten). Tanpa `idPerson` yang valid, pengguna dengan peran wilayah tersebut **tidak boleh** melakukan mutasi `manageOnly`.

| Peran | Mutasi data (person, region, meeting, guru, peserta, materi scoped) |
|-------|---------------------------------------------------------------------|
| `super_admin` | Semua |
| `admin` | Semua (setara bypass wilayah untuk domain `manageOnly`) |
| `admin_daerah` | Hanya entitas yang secara hierarki berada di **daerah** yang sama dengan anchor Person |
| `admin_desa` | **Desa** anchor dan **kelompok** di bawah desa tersebut |
| `admin_kelompok` | **Hanya kelompok** anchor |

**Materi:** materi tanpa field wilayah = global → hanya `super_admin` / `admin` yang boleh CUD. Materi dengan salah satu `idKelompok` / `idDesa` / `idDaerah` mengikuti aturan cakupan yang sama seperti meeting untuk wilayah tersebut.

**Cakupan baca (list + detail):** `services/readScopeFilterService.ts` menggabungkan `filters` pada **`POST …/search`** dengan klause Mongo sesuai JWT (`role` + `userRoles` + anchor Person / penugasan guru). **`super_admin` / `admin`** tidak mendapat filter tambahan. Yang termasuk: **`POST /api/person/search`** dan **`GET /api/person/:id`** (pemilik data sendiri selalu boleh); **`POST /api/meeting/search`** dan **`GET /api/meeting/:id`** — untuk **`siswa` / `orang_tua` / `user`**, detail acara hanya jika ada baris peserta (`meetingParticipants`) untuk `idPerson` JWT; **`POST /api/teachers/search`** dan **`GET /api/teachers/:id`** (filter wilayah + tingkat seperti penugasan acara); **`POST /api/region/search`**, **`GET /api/region/all/:type`**, **`GET /api/region/:id`**; **`POST /api/material/search`**, **`GET /api/material/categories`** (distinct mengikuti scope yang sama), **`GET /api/material/:id`** — materi global termasuk dalam pola gabungan global + wilayah seperti daftar materi.

**Multi-role:** Array **`userRoles`** boleh disimpan di koleksi `users` (opsional). Saat login, backend menggabungkan `role` utama + `userRoles` tersimpan + **`teacher`** jika ada penugasan guru + **`pjp_kelompok` / `pjp_desa`** jika ada penugasan di `programOfficers`. JWT membawa semua peran gabungan.

Endpoint **`adminOnly`** (stats global, user search/update/delete, level CRUD) tetap hanya `super_admin` / `admin`.

Payload JWT: `{ userId, role, userRoles?: string[], idPerson? }`.

`/api/auth/profile` mengembalikan antara lain `role`, **`userRoles`** (terhitung), dan **`idPerson`**.

---

## ppg-ui

**Stack:** Create React App (react-scripts 5), React 18, React Router 6, MUI 5 + Emotion, Tailwind 3, Chart.js/react-chartjs-2, axios, dayjs.

**Struktur src:**
```
src/
├── App.tsx               # routing + tema MUI + guard rute
├── components/
├── pages/                # admin, teacher, auth, profile, person, dll.
├── services/             # commonService (getApiUrl), *ApiService (Bearer)
├── contexts/             # LanguageContext (i18n)
├── types/
├── utils/
└── i18n/translations.ts
```

**Cara jalankan:**
```bash
npm start      # dev CRA (port 3000)
npm run build  # artefak di build/
```

**Env wajib:** `REACT_APP_BACKEND_URL`, `REACT_APP_GOOGLE_CLIENT_ID`, `REACT_APP_GOOGLE_REDIRECT_URI`  
**Env opsional login WhatsApp:** `REACT_APP_WHATSAPP_LOGIN_ENABLED=true` agar form OTP WhatsApp tampil (harus selaras dengan API **`WHATSAPP_LOGIN_ENABLED`**).

### Auth flow UI

1. `/login` → tombol Google → redirect OAuth.
2. (Opsional) Jika **`REACT_APP_WHATSAPP_LOGIN_ENABLED`** dan API **`WHATSAPP_LOGIN_ENABLED`**: OTP WhatsApp di halaman yang sama.
3. `/auth/google/callback` → ambil `code` dari query → `POST /api/auth/google` → simpan `localStorage` key **`token`** sebagai JSON **`{ token, user }`** (bukan string JWT mentah).
4. Jika `user.idPerson` kosong → `/register-person` (buat/link `Person`).
5. Jika ada → redirect oleh `resolvePostLoginPath` (`utils/authRoles.ts`):
   - Guru **tanpa** peran administratif (`ADMIN_ROLES` — termasuk `super_admin`, `admin`, dan admin wilayah bertingkat) → **`/teacher`** (beranda guru ringkas).
   - Selain itu → **`/dashboard/:idPerson`** (dashboard siswa/anggota).

### Routing frontend (`App.tsx`)

| Path | Guard | Komponen | Fungsi utama |
|------|--------|----------|--------------|
| `/` | redirect | — | Login → `resolvePostLoginPath` (register-person / `/teacher` / dashboard) |
| `/login` | publik | `Login` | Login Google + (opsional) WhatsApp OTP — **`REACT_APP_WHATSAPP_LOGIN_ENABLED`** |
| `/auth/google/callback` | publik | `GoogleCallback` | Tukar code → token |
| `/register-person` | Bearer | `RegisterPerson` | Form person pertama kali; panggil `POST /people/self-register`, simpan JWT + user baru |
| `/profile` | Bearer + Layout | `Profile` | Profil (fetch `/api/auth/profile` — perhatikan bentuk response vs field UI) |
| `/dashboard/:idPerson` | Bearer + **wajib idPerson** | `Dashboard` | Chart & kartu: kehadiran, progress, acara mendatang, materi per kategori |
| `/person/meetings/:idPerson` | idPerson | `MeetingParticipants` | Tabel riwayat kehadiran per acara + filter nama meeting |
| `/person/achievements/:idPerson` | idPerson | `Achievements` | Tabel progress materi; filter status, kategori, judul; pagination |
| `/person/meetings-notes/:idPerson` | idPerson | `MeetingsNotes` | Daftar acara yang pernah diikuti beserta catatan (`notes`) meeting |
| `/person/family/:idPerson` | idPerson | `Family` | Pohon keluarga: orang tua, pasangan, anak, saudara; upload foto profil (`profileImageStr`); penyuntingan relasi |
| `/person/teacher-notes/:idPerson` | idPerson | `TeacherNotes` | Progress materi dikelompokkan per kategori dengan informasi catatan guru |
| `/meetingDetails/:id` | Bearer | `MeetingDetails` | Detail acara; panel peserta; **edit kehadiran & catatan meeting** |
| `/meetingDetails/:id/progress` | Bearer | `MeetingDetailProgress` | Input progress materi per kategori (mode kelas atau per peserta via `location.state`) |
| `/teacher` | Admin atau Guru | `TeacherHome` | **Beranda guru (mobile-first):** acara mendatang dari dashboard API, daftar murid (search person per wilayah guru); tautan ke ringkasan lengkap |
| `/teacher/teacherDashboard` | Admin atau Guru | `TeacherDashboard` | Grafik kehadiran (rekap 90 hari), grafik progress materi per jenjang, sorotan siswa berprestasi & perlu perhatian (**% pencapaian materi** = Σ progress materi ÷ (jumlah materi sesuai umur × 100), sama seperti dashboard person; field API tetap `avgProgress`) — tanpa daftar acara |
| `/teacher/meetingDetails/:id` | sama | `MeetingDetails` | Varian guru |
| `/teacher/meetingDetails/:id/progress` | sama | `MeetingDetailProgress` | Input progress untuk kelas |
| `/teacher/meetingDetails/:id/progress/:idParticipant` | sama | `MeetingDetails` | Rute deep-link guru (layout detail) |
| `/teacher/materials-journal` | sama | `MeetingsNotes` | Tanpa `idPerson` di URL — halaman jurnal materi guru |
| `/teacher/attendance-recap` | sama | `TeacherAttendanceRecap` | Rekap kehadiran siswa per rentang tanggal (matriks) |
| `/pjp/monitoring` | sama | `PjpMonitoringReport` | Laporan monitoring per kelompok; filter rentang tanggal (default bulan berjalan), kolom per bulan; unduh Excel (2 sheet: Monitoring + Sarana) |
| `/pjp/musyawaroh` | `PJP_ROLES` + admin | `MusyawarohManagement` | CRUD musyawaroh (tanggal, jenis, kelompok, desa, hasil) |
| `/pjp/facilities` | sama | `FacilityManagement` | CRUD sarana — UI sama admin, cakupan penugasan PJP |
| `/admin` | `ADMIN_ROLES` (`utils/authRoles.ts`) | `AdminDashboard` | Ringkasan dari `GET /api/stats/admin-summary` + kartu navigasi |
| `/admin/people` | sama | `PeopleList` | CRUD anggota; filter wilayah; ekspor; navigasi keluarga |
| `/admin/users` | sama | `UserManagement` | Daftar user; edit role/nama; hapus; dialog password (bergantung implementasi API) |
| `/admin/teachers` | sama | `TeacherManagement` | CRUD guru; tautkan person, level, wilayah |
| `/admin/program-officers` | sama | `ProgramOfficerManagement` | Penugasan **PJP Kelompok** / **PJP Desa** (beberapa person per wilayah) |
| `/admin/facilities` | sama | `FacilityManagement` | CRUD sarana/prasarana per kelompok, desa, atau daerah |
| `/admin/levels` | sama | `LevelManagement` | CRUD tingkatan umur |
| `/admin/materials` | sama | `MaterialManagement` | CRUD materi **(+ wilayah opsional untuk materi non-global)** |
| `/admin/meetings` | sama | `MeetingManagement` | CRUD acara; filter wilayah **diisi otomatis dari `user.person`** (daerah/desa/kelompok); **`admin_daerah` / `admin_desa` / `admin_kelompok`** dapat mengunci filter pada cakupan mereka |
| `/admin/regions` | sama | `RegionManagement` | Tab daerah/desa/kelompok; CRUD hierarki |
| `*` | — | redirect root | |

**Guard di UI:**

- `ProtectedRouteWithLayout`: ada token.
- `ProtectedRouteRequiresIdPerson`: token + `user.idPerson`.
- `AdminRoute`: token + salah satu `ADMIN_ROLES` di `utils/authRoles.ts` (`super_admin`, `admin`, `admin_daerah`, `admin_desa`, `admin_kelompok`).
- **TeacherRoute**: token + admin (`ADMIN_ROLES`) **atau** role `guru` / `teacher` (`TEACHER_ROLES` di `App.tsx` / `utils/authRoles.ts`).
- **PjpRoute**: token + admin **atau** role `pjp_kelompok` / `pjp_desa` (`PJP_ROLES`). Redirect login PJP-only → `/pjp/musyawaroh`.

**Sidebar (`Layout.tsx`):**

- **Guru:** Beranda (`/teacher`), Ringkasan kelas (`/teacher/teacherDashboard`), Rekap kehadiran (`/teacher/attendance-recap`), Jurnal Materi (`/teacher/materials-journal`).
- **PJP:** Reports Monitoring (`/pjp/monitoring`), Musyawaroh (`/pjp/musyawaroh`), Sarana (`/pjp/facilities`) — ditampilkan jika `hasAnyRole(user, PJP_ROLES)`.
- **Menu utama (semua login):** Dashboard, Kehadiran, Indikator Prestasi, Materi Yang Telah Diajarkan, Catatan Guru, Keluarga — URL memakai `user.idPerson` (item tetap dirender meski `idPerson` belum ada; berpotensi URL rusak sampai registrasi person selesai).
- **Administrasi:** ditampilkan jika `hasAnyRole(user, ADMIN_ROLES)` di `Layout.tsx` (menggabungkan `role` utama dan `userRoles`).

### Halaman / file yang ada tetapi tidak ter-route di `App.tsx`

- `pages/auth/Register.tsx` — di-import di `App.tsx` tetapi **tidak** dipakai di `<Routes>` (dead import).
- `pages/Register.tsx` dipakai sebagai `/register-person`.

---

## Konvensi & Pola

- **Umur PPG (anchor 1 Juli tahun ajaran):** semua perhitungan jenjang, materi, kelayakan acara/QR, laporan PJP, dan field `age` di API memakai umur pada **1 Juli** — bukan hari ini atau tanggal acara mentah. Tahun anchor dari tanggal referensi: **Jan–Jun tahun T → 1 Juli (T−1)**; **Jul–Des tahun T → 1 Juli T**. Helper: `DateUtils.getJuly1Anchor` / `calculateAge` / `birthDateRangeForLevel` di `ppg-api/src/utils/dateUtils.ts`; mirror FE di `ppg-ui/src/utils/dateUtils.ts`. Override manual `person.idLevel` tetap diutamakan.
- **Lapisan API:** `routes` → `controllers` → `models` (Mongo langsung, tanpa ORM).
- **Binding controller:** `bindControllerMethods` agar `this` benar di handler Express.
- **Token di UI:** `localStorage.token` = `{ token, user }`.
- **i18n:** `LanguageContext` + `i18n/translations.ts`; pemilih bahasa di halaman login.

---

## Sistem Role (domain bisnis)

| Role | Akses tipikal |
|------|----------------|
| `super_admin` | Penuh API untuk endpoint `adminOnly` + `manageOnly`. |
| `admin` | Sama seperti super_admin untuk middleware yang ada. |
| `admin_daerah` | Mutasi **`manageOnly`** dalam **daerah** anchor Person (+ desa & kelompok di bawahnya). Bukan `adminOnly`. |
| `admin_desa` | Mutasi dalam **desa** anchor dan kelompok di bawahnya. |
| `admin_kelompok` | Mutasi **hanya kelompok** anchor (dan entitas yang merujuk wilayah tersebut). Tidak membuat wilayah baru. |
| `guru` / `teacher` | Dashboard guru, detail meeting, progress, jurnal. |
| `siswa` | Dashboard pribadi, kehadiran, prestasi, keluarga. |
| `orang_tua` | API `my-children`; belum ada halaman khusus di router. |
| `user` | Default minimal. |

`userRoles[]` di JWT & `User`: bisa berisi `teacher` otomatis jika ada record `Teacher`; **role tambahan** bisa disimpan di dokumen `users.userRoles` dan ikut digabung saat login.

---

## Hal yang Perlu Diperhatikan

1. **README `ppg-api`** bisa tidak sesuai endpoint aktual.
2. **`AdminRoute` vs sidebar:** keduanya memakai `ADMIN_ROLES` / `hasAnyRole` dari `utils/authRoles.ts`.
3. **Pagination:** inkonsistensi 0-based vs 1-based antar layanan UI (`UserManagement` memakai page 1-based untuk API; lainnya bervariasi) — selaraskan dengan `BaseModel`.
4. **`User.idChildren[]`** hanya lewat `/api/users/my-children`, bukan update user biasa.
5. **`Profile.tsx`** mengharapkan bentuk response tertentu dari `/api/auth/profile`; backend mengembalikan `{ status, data: { email, nama, role, ... } }` — pastikan klien mengurai `.data`.
6. **Statistik admin:** `admin-summary` menghitung meeting tanpa `idMeetingTemplate`; kehadiran bulanan dari agregasi `MeetingParticipant` pada rentang `updatedAt`.
