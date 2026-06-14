# Change Request: Acara dengan Beberapa Tingkatan (Multi-Level Meeting)

| Item | Nilai |
|------|--------|
| **ID** | CR-MEETING-001 |
| **Tanggal** | 2026-06-09 |
| **Status** | Implemented |
| **Prioritas** | Medium |

---

## 1. Ringkasan

Saat ini satu acara (`meeting`) hanya boleh memiliki **satu tingkatan** (`idLevel`).  
Permintaan: acara bisa menggabungkan **beberapa tingkatan** — misalnya KBM gabungan Balita + TK dalam satu jadwal.

**Prinsip:** solusi sesederhana mungkin. Tidak mengubah alur besar (template, recurrence, peserta, QR) — hanya memperluas cara menentukan tingkatan yang boleh ikut.

---

## 2. Masalah saat ini

| Area | Perilaku sekarang |
|------|-------------------|
| Model `meetings` | Field tunggal `idLevel: string` |
| Form admin acara | Dropdown pilih **1** tingkatan |
| Auto-peserta saat acara dibuat | Filter person by **1** rentang umur tingkat |
| QR kehadiran | Cek umur person vs **1** tingkat acara |
| Penugasan guru | Guru hanya cocok jika `teacher.idLevel === meeting.idLevel` |
| Kategori materi acara | Diambil dari tingkat yang dipilih (satu) |

**Dampak bisnis:** admin harus membuat acara duplikat untuk tingkatan berbeda padahal kegiatan fisiknya sama.

---

## 3. Usulan perubahan (versi sederhana)

### 3.1 Data model

Tambah field array; pertahankan `idLevel` untuk kompatibilitas data lama.

```ts
// meetings
idLevel?: string;      // legacy — jangan dipakai untuk acara baru
idLevels: string[];    // wajib minimal 1 item untuk acara baru
```

**Aturan migrasi (sekali jalan):**
- Jika `idLevels` kosong dan `idLevel` ada → set `idLevels = [idLevel]`
- Setelah migrasi, semua kode baca **`idLevels` dulu**; `idLevel` hanya fallback

Tidak perlu koleksi atau tabel baru.

### 3.2 Aturan bisnis (tetap sederhana)

| Aturan | Definisi |
|--------|----------|
| **Siapa boleh jadi peserta otomatis?** | Person di wilayah acara **dan** umur masuk rentang **salah satu** tingkatan di `idLevels` |
| **QR daftar hadir otomatis** | Sama: umur person cocok dengan **minimal satu** tingkat di `idLevels` |
| **Guru boleh mengelola acara** | `teacher.idLevel` ada di dalam `idLevels` (sama seperti wilayah yang sudah ada) |
| **Kategori materi** | Gabungan kategori unik dari **semua** tingkat terpilih |
| **Tampilan UI** | Tampilkan nama tingkat dipisah koma, mis. `Balita, TK A` |

Tidak ada prioritas tingkat, tidak ada kuota per tingkat — cukup OR logic.

### 3.3 API

**Request (create / update):**
```json
{
  "name": "KBM Gabungan",
  "idLevels": ["<idLevelBalita>", "<idLevelTKA>"],
  "materialCategories": ["..."]
}
```

**Response:** kembalikan `idLevels` + array `levels` (join nama) untuk tampilan.

**Validasi:**
- `idLevels` wajib, array tidak kosong
- Setiap ID harus ada di koleksi `levels`
- Duplikat di array ditolak atau di-dedupe otomatis

**Backward compatibility:**
- Masih terima `idLevel` (string) di request lama → konversi ke `idLevels: [idLevel]`
- Response tetap sertakan `idLevel` (= elemen pertama `idLevels`) selama 1–2 rilis, lalu deprecated

### 3.4 UI (minimal)

| Halaman | Perubahan |
|---------|-----------|
| Admin → Manajemen Acara | Ganti dropdown tingkat tunggal → **multi-select** (Autocomplete MUI) |
| Daftar & detail acara | Chip / teks: semua nama tingkat |
| Siswa / guru | Tidak perlu form baru; acara muncul jika mereka masuk salah satu tingkat |

Tidak mengubah layout halaman lain kecuali label tingkat.

### 3.5 Person & siswa — **tidak ubah model, hanya ubah pencocokan**

Dalam PPG, **siswa = Person** (data di koleksi `people`). Akun `user` dengan peran `siswa` hanya menaut ke Person lewat `idPerson`.

| Aspek | Sekarang | Setelah multi-level |
|-------|----------|---------------------|
| **Model `people`** | `idLevel` **opsional**. Kosong → jenjang dari **`birthDate`** → umur → rentang `levels`. Terisi → override manual (mis. pindah jenjang) | **`idLevel?: string`** sudah didukung; fallback umur tetap default |
| **Registrasi / profil siswa** | Form person: nama, tanggal lahir, kelompok, dll. | **Tidak berubah** |
| **Materi & prestasi** | Materi sesuai umur person; progress per `idPerson` | **Tidak berubah** (tetap satu jenjang efektif dari umur) |
| **Peserta acara** | Satu baris `meetingParticipants` per `(idMeeting, idPerson)` | **Sama** — tidak ada baris per tingkat |
| **Siapa masuk acara?** | Umur person cocok dengan **satu** `meeting.idLevel` + wilayah kelompok/desa/daerah | Umur person cocok dengan **salah satu** level di `meeting.idLevels` + wilayah sama |
| **Dashboard siswa** | Acara mendatang: filter `meeting.idLevel ∈ level(person)` | Filter: **`idLevels` berpotongan** dengan level yang dihitung dari umur person |
| **QR hadir** | `personEligibleForMeetingByAge` cek 1 tingkat | Cek **OR** semua tingkat di `idLevels` |
| **Hak baca acara (siswa/orang tua)** | Detail acara jika sudah ada di `meetingParticipants` | **Tidak berubah** |

**Contoh**

- Acara gabungan: `idLevels = [Balita, TK A]`
- Ani (umur masuk Balita) di Kelompok X → **boleh** jadi peserta / scan QR
- Budi (umur masuk TK A) di Kelompok X → **boleh**
- Citra (umur SD) di Kelompok X → **tidak** (umur tidak masuk rentang Balita maupun TK A)
- Acara hanya TK A → Ani **tidak** ikut (meski acara gabungan sebelumnya bisa)

**Orang tua:** tidak berubah — tetap memantau anak per `idPerson`; tiap anak dinilai umur sendiri terhadap `idLevels` acara.

**Yang perlu diubah di kode (bukan di data Person):**

- `qrMeetingEnrollmentService.personEligibleForMeetingByAge`
- `MeetingController.createMeetingParticipants`
- `PersonController.getPersonDashboard` (query acara mendatang: `idLevels` bukan hanya `idLevel`)

---

## 4. File / modul yang terdampak

### Backend (`ppg-api`)
- `types/meeting.ts` — tambah `idLevels`
- `models/Meeting.ts` — simpan & index `idLevels`
- `middleware/validator.ts` — validasi array
- `controllers/MeetingController.ts` — peserta otomatis, filter guru, kategori materi
- `services/qrMeetingEnrollmentService.ts` — `personEligibleForMeetingByAge` multi-level
- `controllers/PersonController.ts` — dashboard acara mendatang siswa
- `controllers/QrController.ts` — (memanggil service di atas)
- `services/readScopeFilterService.ts` — jika ada filter `idLevel` ketat
- `services/pjpMonitoringReportService.ts` — hitung acara per tingkat
- Script migrasi sekali: backfill `idLevels` dari `idLevel`

### Frontend (`ppg-ui`)
- `types/meeting.ts`
- `pages/admin/MeetingManagement.tsx` — multi-select tingkat
- `components/MeetingList.tsx`, `MeetingDetails.tsx` — tampilan multi-level
- `pages/teacher/meetingsNotes.tsx`, `TeacherHome.tsx` — matching `idLevels`
- `pages/Dashboard.tsx` — filter acara mendatang (sudah pakai beberapa level person)

---

## 5. Migrasi data

```js
// Pseudocode MongoDB
db.meetings.updateMany(
  { $or: [{ idLevels: { $exists: false } }, { idLevels: { $size: 0 } }] },
  [
    {
      $set: {
        idLevels: {
          $cond: [
            { $ifNull: ["$idLevel", false] },
            ["$idLevel"],
            []
          ]
        }
      }
    }
  ]
);
```

Acara tanpa `idLevel` dan tanpa `idLevels` → perlu review manual (jarang).

---

## 6. Testing (checklist singkat)

- [ ] Buat acara baru dengan 2 tingkatan → tersimpan `idLevels` length 2
- [ ] Peserta otomatis mencakup person dari kedua rentang umur
- [ ] Person hanya tingkat A **tidak** masuk acara tingkat B saja
- [ ] Person tingkat A **masuk** acara gabungan A+B
- [ ] Guru tingkat A bisa jurnal acara gabungan A+B; guru tingkat C tidak
- [ ] QR hadir: umur cocok salah satu tingkat → daftar hadir OK
- [ ] Request lama dengan `idLevel` tunggal masih berfungsi
- [ ] Acara lama setelah migrasi tampil normal di UI

---

## 7. Risiko & mitigasi

| Risiko | Mitigasi |
|--------|----------|
| Kode masih membandingkan `=== idLevel` | Helper tunggal `meetingMatchesLevel(meeting, levelId)` dan `personMatchesMeetingLevels(person, meeting)` |
| Kategori materi bentrok antar tingkat | Union + dedupe nama kategori |
| Performa filter peserta | Maks. tingkat per acara kecil (2–4); query `$in` + OR rentang umur tetap ringan |

---

## 8. Out of scope (sengaja tidak dilakukan)

- Menghapus fallback umur saat `idLevel` kosong (`idLevel` opsional + umur = perilaku baku)
- Satu person terdaftar dua kali di acara yang sama karena dua tingkat
- Kuota peserta per tingkat dalam satu acara
- Harga / biaya per tingkat
- Jadwal berbeda per tingkat dalam satu entitas acara
- Mengubah model `teachers` (tetap satu `idLevel` per penugasan guru)

---

## 9. Estimasi effort (kasar)

| Task | Effort |
|------|--------|
| Model + migrasi + validator API | 0.5 hari |
| Controller (peserta, QR, guru, kategori) | 1 hari |
| UI admin multi-select + tampilan | 0.5 hari |
| Regression test manual | 0.5 hari |
| **Total** | **~2.5 hari** |

---

## 10. Keputusan yang dibutuhkan

1. Setuju pakai field `idLevels: string[]` + keep `idLevel` legacy? **(disarankan: Ya)**
2. Berapa maksimum tingkat per acara? **(disarankan: 5, cukup untuk operasional)**
3. Kapan `idLevel` dihapus dari API? **(disarankan: setelah 1 rilis stabil)**

---

## 11. Helper referensi (implementasi nanti)

```ts
// Sudah diimplementasi: ppg-api/src/services/personLevelService.ts
resolvePersonLevelIds(person)  // idLevel eksplisit ATAU umur → string[]
personMatchesMeetingLevel(person, meetingLevelId)

// Rencana multi-level meeting:
function getMeetingLevelIds(meeting: Meeting): string[] {
  if (meeting.idLevels?.length) return meeting.idLevels;
  return meeting.idLevel ? [meeting.idLevel] : [];
}
```

Semua pengecekan tingkat person ↔ acara sebaiknya melalui helper di atas — satu tempat, mudah dirawat.


Langkah opsional di lingkungan Anda
Jalankan migrasi sekali untuk data existing:


cd ppg-api && npx ts-node src/scripts/migrateMeetingIdLevels.ts