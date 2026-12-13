[English](README.md) | **Bahasa Indonesia**

# React Quiz App

Kuis web yang dibuat dengan React. Setelah login sederhana, pengguna menjawab 10 soal trivia pilihan ganda yang diambil dari API [Open Trivia Database](https://opentdb.com/), satu soal per layar, dengan hitung mundur 5 menit. Di akhir, aplikasi menampilkan skor, nilai huruf, dan tinjauan setiap jawaban.

Aplikasi ini dibuat sebagai tugas penilaian untuk posisi Frontend Developer Intern. Daftar tugasnya disimpan di `task.md` (dalam bahasa Indonesia).

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/react-quiz-app-1.webp" width="100%" alt="React Quiz App" />
</p>
<p align="center">
  <img src="docs/screenshots/react-quiz-app-2.webp" width="49%" alt="React Quiz App" />
  <img src="docs/screenshots/react-quiz-app-3.webp" width="49%" alt="React Quiz App" />
</p>

## Fitur

- Halaman login yang menerima username dan kata sandi apa pun asalkan tidak kosong. Tidak ada autentikasi sungguhan: status login dan username disimpan di `localStorage`, dan halaman kuis serta hasil dilindungi oleh route guard.
- 10 soal pilihan ganda yang diambil dari API Open Trivia DB. Entitas HTML pada respons API didekode, dan pilihan jawaban diacak.
- Satu soal per halaman. Memilih jawaban langsung berpindah ke soal berikutnya.
- Bilah progres, penghitung soal, penghitung soal terjawab, dan hitung mundur 5 menit. Ketika waktu habis, kuis berakhir dan jawaban yang sudah diberikan dinilai.
- Halaman hasil dengan jumlah benar, salah, dan tidak terjawab, skor persentase, nilai (Excellent, Good, Fair, Try Again), serta kartu tinjauan untuk setiap soal yang menampilkan jawaban terpilih dan, untuk jawaban salah, jawaban yang benar.
- Dukungan melanjutkan kuis: progres (soal, indeks saat ini, jawaban, sisa waktu) disimpan di `localStorage` pada setiap perubahan. Saat halaman kuis dibuka lagi, sebuah dialog menanyakan apakah ingin melanjutkan atau mulai baru.
- Dialog konfirmasi logout, tombol ulangi, tampilan memuat, dan tampilan galat dengan tombol coba lagi.
- Tata letak responsif.

## Teknologi

- React 19 dengan Vite
- React Router DOM
- Axios
- Tailwind CSS 4
- API Open Trivia DB
- ESLint

## Struktur proyek

```
src/
  components/ProtectedRoute.jsx   mengarahkan ke /login bila belum login
  pages/
    LoginPage.jsx
    QuizPage.jsx                  pengambilan soal, timer, progres, lanjutkan, logout
    ResultPage.jsx                skor, nilai, tinjauan
  services/triviaApi.js           panggilan Axios ke opentdb.com
  utils/                          decodeHtml, shuffle
  App.jsx, main.jsx, index.css
task.md                           daftar tugas penilaian (bahasa Indonesia)
```

## Memulai

Prasyarat: Node.js dan npm.

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # build produksi
npm run preview   # pratinjau hasil build
npm run lint      # ESLint
```

Koneksi internet diperlukan untuk mengambil soal dari `https://opentdb.com/api.php?amount=10&type=multiple`.

## Konteks

Tugas penilaian Frontend Developer Intern. Tidak ada pengujian otomatis.
