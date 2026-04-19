# Portfolio Website + CV

Project ini berisi website portofolio pribadi yang sudah memenuhi brief tugas:

- Home / About Me
- CV / Resume
- Portfolio / Projects
- Skills
- Contact
- File `CV_Muhammad_Iqbal_Ardiansyah.pdf` yang bisa diunduh dari website

## File penting

- `index.html`: konten utama website
- `styles.css`: tampilan dan responsivitas
- `script.js`: navigasi mobile, animasi reveal, dan filter proyek
- `CV_Muhammad_Iqbal_Ardiansyah.pdf`: salinan CV asli yang dipakai untuk tombol download
- `CV_Portofolio.pdf`: versi PDF cadangan hasil generator di project
- `scripts/generate_cv.py`: script untuk membuat ulang PDF CV versi project
- `assets/`: foto yang diekstrak dari CV dan gambar proyek

## Yang perlu kamu personalisasi

Kalau kamu ingin lebih personal lagi, kamu bisa:

- mengganti `assets/extracted-profile.png` jika nanti ingin memakai versi foto dengan resolusi lebih tinggi
- menambah link LinkedIn jika sudah punya
- menambah sertifikat formal jika ada
- menyesuaikan narasi proyek di `index.html` agar semakin dekat dengan pengalaman yang ingin ditonjolkan

## Preview website secara lokal

Jalankan server sederhana dari folder project, misalnya:

```powershell
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Regenerate CV PDF

Setelah data di `scripts/generate_cv.py` diubah, jalankan:

```powershell
python scripts/generate_cv.py
```

## Publikasi online dengan GitHub Pages

1. Upload project ini ke repository GitHub.
2. Buka menu `Settings > Pages`.
3. Pada bagian source, pilih branch utama dan folder root.
4. Tunggu proses publish selesai.
5. Gunakan link GitHub Pages sebagai live link untuk pengumpulan.
