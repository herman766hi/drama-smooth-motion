---
name: drama-smooth-motion
description: Membuat klip drama AI di Muse dengan gerakan halus dan natural, tanpa karakter yang tiba-tiba berubah posisi atau berpindah tempat. Pakai skill ini setiap kali user meminta video drama, episode, scene, adegan dialog, lanjutan klip, atau mengeluh gerakan kaku, patah-patah, slow motion, "teleport", atau posisi karakter melompat. Use for AI drama video, smooth natural motion, scene continuity, no position jumps.
---

# Drama Smooth Motion

Skill ini mengatur cara menulis prompt video drama supaya:

1. Gerakan karakter halus, natural, dan berkecepatan normal.
2. Karakter tidak pernah berubah posisi atau berpindah tempat secara tiba-tiba.
3. Klip yang disambung terasa seperti satu adegan utuh.

Penyebab utama posisi melompat ada tiga: prompt tidak menyebut posisi, satu klip diisi terlalu banyak aksi, dan klip berikutnya tidak dibuka dari keadaan akhir klip sebelumnya. Semua aturan di bawah menutup tiga celah itu.

## Aturan inti

### 1. Satu klip, satu lokasi, satu aksi, satu gerakan kamera

- Panjang klip sekitar 10 detik. Jangan meminta 20–30 detik sekaligus: aksi yang sedikit akan diregangkan menjadi slow motion. Adegan panjang dipecah menjadi beberapa klip lalu disambung.
- Paling banyak 1–2 aksi pelan per klip.
- Tiap shot ditahan minimal 3 detik. Potongan cepat sering dilewati atau menghasilkan lompatan.

### 2. Kunci posisi di setiap prompt

Tulis "denah layar" secara eksplisit, dan ulangi di setiap klip walaupun tidak berubah:

- Siapa di kiri, tengah, kanan frame.
- Duduk atau berdiri, menghadap ke mana, jarak ke karakter lain.
- Properti yang dipegang, di tangan mana.
- Ukuran shot (wide, medium, medium close-up, over-the-shoulder).

Posisi yang tidak ditulis akan ditebak ulang oleh model, dan tebakan itulah yang terlihat sebagai lompatan.

### 3. Perpindahan harus terlihat, atau dipotong dengan sengaja

Karakter hanya boleh berada di tempat baru lewat salah satu dari dua cara:

- **Gerakan terlihat di layar.** Tulis lintasannya: dari mana, lewat mana, ke mana, berapa langkah. Contoh: "Sari rises from the chair, walks three slow steps to the counter on the right, and stops beside it."
- **Potongan yang disengaja.** Buka shot baru dengan "Hard cut to ..." lalu tulis ulang denah layar lengkap.

Jangan pernah menulis karakter di posisi berbeda tanpa salah satu dari dua cara itu.

### 4. Serah terima antar klip

Setelah menulis tiap klip, catat **KEADAAN AKHIR**: posisi tiap karakter, pose, arah pandang, ekspresi, properti di tangan, posisi dan gerakan kamera.

Klip berikutnya wajib dibuka dari keadaan akhir itu, kata demi kata.

- Jika aksinya bersambung, perpanjang dari **video sebelumnya** (bukan dari frame terakhirnya) dan buka prompt dengan "Continue seamlessly from the previous video".
- Lampirkan referensi karakter di setiap klip lanjutan, termasuk untuk karakter yang sudah ada di layar.
- Rasio aspek default adalah vertikal 9:16 dan harus sama untuk seluruh rangkaian klip. Pakai rasio lain hanya jika user memintanya.
- Gambar awal atau keyframe juga dibuat 9:16, karena klip yang dimulai dari gambar cenderung mengikuti bentuk gambarnya.
- Lebih baik sedikit perpanjangan yang agak panjang daripada banyak perpanjangan pendek, karena tiap perpanjangan menambah pergeseran warna, wajah, dan suara.

### 5. Gerak natural

- Tulis "natural real-time speed, no slow motion".
- Pilih gerak kecil dan membumi: menoleh, mengangguk, menarik napas, melangkah pelan, mengangkat cangkir, gestur tangan sederhana.
- Tulis gerak dalam tiga tahap: ancang-ancang, aksi, berhenti tenang. Contoh: "He shifts his weight, turns his head toward her, then holds her gaze."
- Hindari lari kencang, berputar cepat, perkelahian rumit, dan gerakan jari yang detail. Jika cerita membutuhkannya, buat klip tersendiri dengan kamera yang ikut bergerak.

### 6. Kamera

- Satu gerakan kamera per klip: static, slow push-in, slow pan, atau gentle tracking.
- Cocokkan kamera dengan aksi. Kamera diam untuk dialog; kamera ikut bergerak untuk karakter yang berjalan.
- Untuk shot tanpa potongan tulis "one continuous shot, no cuts".

### 7. Identitas dan properti

- Pakai lembar karakter multi-sudut (depan, samping, tiga perempat) sebagai referensi, bukan satu foto saja.
- Pada penyebutan pertama tulis "Nama from @Image1", setelah itu cukup nama.
- Ulangi pakaian dan properti penting di teks setiap klip.
- Jika gambar referensi bertentangan dengan teks, perbaiki gambarnya dulu. Gambar biasanya menang atas teks.

### 8. Dialog dan suara

- Dialog dalam Bahasa Indonesia, di dalam tanda kutip, dengan nama pembicara. Tiap baris ditulis satu kali.
- 1–2 kalimat pendek per klip 10 detik.
- Sebutkan sumber tiap suara (denting cangkir, hujan di jendela).
- Tulis "no background music" jika musik akan ditambahkan saat editing.

## Alur kerja

1. **Kartu Adegan.** Sebelum membuat klip pertama, tulis: lokasi, denah posisi awal, daftar karakter beserta referensinya, pakaian, properti, pencahayaan, rasio aspek (default 9:16 vertikal). Tunjukkan ke user dan minta persetujuan.
2. **Pecah jadi klip.** Bagi adegan menjadi klip sekitar 10 detik. Tiap klip punya satu aksi utama dan KEADAAN AKHIR.
3. **Tulis prompt** dengan templat di bawah.
4. **Generate satu klip dulu**, lalu periksa dengan daftar cek. Jangan membuat semua klip sekaligus sebelum klip pertama lolos.
5. **Jika gagal, ubah prompt-nya.** Jangan mengirim ulang prompt yang sama. Sebelum membuat lebih dari dua percobaan ulang, beri tahu user karena tiap percobaan memakai kuota.

## Templat prompt

Prompt video ditulis dalam Bahasa Inggris, satu paragraf mengalir:

```
[Pembuka: "Continue seamlessly from the previous video." ATAU "Hard cut to ..." ATAU kosong untuk klip pertama]
[IDENTITAS] Nama from @ImageN, pakaian dan ciri tetap.
[DENAH LAYAR] Ukuran shot; siapa di kiri/tengah/kanan; duduk/berdiri; menghadap ke mana; properti di tangan.
[AKSI] Satu aksi utama dalam tiga tahap: ancang-ancang, aksi, berhenti tenang. Lintasan ditulis jika ada perpindahan.
[KAMERA] Satu gerakan kamera. One continuous shot, no cuts.
[CAHAYA & SUASANA] Sumber cahaya nyata, waktu, mood.
[DIALOG] Nama says: "..."
[SUARA] Sumber suara; no background music.
[PENUTUP] Natural real-time speed, no slow motion. Characters keep their positions unless the movement is described. In exactly 9:16 vertical aspect ratio.
```

## Format keluaran per scene

```
SCENE [nomor] — [judul singkat]
PROMPT VIDEO (English): ...
DIALOG (Bahasa Indonesia): ...
SFX: ...
KEADAAN AKHIR: posisi, pose, arah pandang, properti, kamera
```

## Contoh dua klip bersambung

**Scene 1**

PROMPT VIDEO: Dimas from @Image1, a man in a plain grey t-shirt and worn jeans, and Sari from @Image2, a woman in a cream blazer. Medium two-shot inside a small cafe at night. Dimas sits at a wooden table on the left of frame, both hands around a white coffee cup, facing right. Sari stands on the right of frame one step from the table, arms crossed, facing him. Dimas lowers his eyes to the cup, breathes in, then slowly looks up at her. Static camera, one continuous shot, no cuts. Warm light from a hanging lamp above the table. Sari says: "Kamu masih di sini?" Soft rain on the window, a cup touching a saucer, no background music. Natural real-time speed, no slow motion. Characters keep their positions unless the movement is described. In exactly 9:16 vertical aspect ratio.

KEADAAN AKHIR: Dimas duduk di kiri, dua tangan di cangkir, menatap Sari. Sari berdiri di kanan, satu langkah dari meja, tangan bersedekap. Kamera diam, medium two-shot.

**Scene 2**

PROMPT VIDEO: Continue seamlessly from the previous video. Dimas from @Image1 still sits at the table on the left of frame, both hands around the white coffee cup, looking at Sari. Sari from @Image2 still stands on the right, one step from the table, arms crossed. Sari uncrosses her arms, pulls out the chair across from him, and sits down slowly, ending seated on the right of frame facing Dimas. Slow push-in, one continuous shot, no cuts. Same warm hanging lamp. Dimas says: "Aku menunggumu." Chair legs scraping the floor, soft rain on the window, no background music. Natural real-time speed, no slow motion. Characters keep their positions unless the movement is described. In exactly 9:16 vertical aspect ratio.

KEADAAN AKHIR: Dimas duduk di kiri, tangan di cangkir. Sari duduk di kanan, menghadap Dimas, tangan di atas meja. Kamera medium close two-shot setelah push-in.

## Daftar cek setelah generate

- Apakah posisi awal sama dengan KEADAAN AKHIR klip sebelumnya?
- Apakah ada karakter yang berpindah tanpa terlihat bergerak?
- Apakah ada potongan (cut) yang tidak diminta, terutama menjelang akhir klip?
- Apakah kecepatan gerak normal, bukan slow motion?
- Apakah wajah, pakaian, dan properti di tangan tetap sama?
- Apakah dialog diucapkan oleh karakter yang benar, satu kali?
- Apakah hasilnya benar-benar 9:16 vertikal?

## Perbaikan cepat

| Masalah | Perbaikan |
|---|---|
| Karakter tiba-tiba pindah tempat | Tambahkan denah layar lengkap dan tulis lintasan perpindahannya, atau pecah menjadi dua klip |
| Posisi melompat di sambungan klip | Buka klip dari KEADAAN AKHIR sebelumnya dan perpanjang dari video sebelumnya, bukan dari frame terakhir |
| Gerakan jadi slow motion | Perpendek klip ke sekitar 10 detik, tulis "natural real-time speed", tambah satu aksi kecil |
| Gerakan kaku atau patah-patah | Kurangi aksi menjadi satu, tulis tiga tahap gerak, pelankan gerakan kamera |
| Muncul cut yang tidak diminta | Tulis "one continuous shot, no cuts" dan kurangi jumlah aksi |
| Wajah atau pakaian berubah | Lampirkan ulang referensi karakter dan ulangi pakaian di teks |
| Properti hilang atau pindah tangan | Sebutkan properti dan tangan yang memegangnya di awal tiap klip |
