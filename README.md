# PRAKTIKUM 2: Pengenalan CSS pada HTML
Pada praktikum ini kita mempelajari bagaimana CSS (Cascading Style Sheets) dapat digunakan untuk mempercantik tampilan halaman web. Ada tiga cara utama penerapan CSS, yaitu inline, internal, dan eksternal. Masing-masing memiliki kelebihan, kekurangan, dan kegunaannya sendiri. Mari kita lihat langkah-langkah yang dilakukan.

1. Membuat dokumen HTML
Kode pertama berisi struktur HTML standar:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <header>
        <h1>CSS Internal dan <i>Inline CSS</i></h1>
    </header>
    <nav>
        <a href="lab2-css-dasar.html">Dasar CSS</a>
        <a href="lab2-css-eksternal.html">Eksternal CSS</a>
        <a href="lab1-tag-dasar.html">HTML Dasar</a>
    </nav>
    <div id="intro">
        <h1>Hello World</h1>
        <p>Kami sedang belajar HTML dan CSS dasar pada matakuliah <b>Pemograman Web</b> di <i>Universitas Pelita Bangsa</i>. Pelajaran pertama yang kami dapat adalah membuat tampilan web sederhana dalam rangka mengenla tag-tag dasar HTML dan CSS.</p>
        <a class="button btn-primary" href="#intro">Informasi Selengkapnya </a>
    </div>
</body>
</html>
```

📌 Penjelasan menariknya:

- Bagian `<header>` digunakan untuk judul utama.
- `<nav>` berfungsi sebagai menu navigasi antar halaman.
- `<div id="intro">` dipakai untuk menampilkan konten pembuka dan tombol (link styled as button).
- Di sini tampilan masih polos, belum ada sentuhan warna atau gaya. Inilah yang nanti diubah dengan CSS.

Hasil :
<img src="/img/h1.png">

2. Mendeklarasikan CSS Internal 
Kode CSS ditulis langsung di dalam tag `<style>` pada `<head>`:
```
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <style>
        body {
            font-family: 'Open Sans', sans-serif;
        }
        header {
            min-height: 80px;
            border-bottom: 1px solid #77CCEF;
        }
        h1{
            font-size: 24px;
            color: #0F189F;
            text-align: center;
            padding: 20px 10px;
        }
        h1 i {
            color: #6d6a6b;
        }
    </style>
</head>
```
📌 Kenapa pakai CSS internal?

- Praktis untuk proyek kecil atau saat ingin mencoba cepat.
- Semua style ada di file yang sama dengan HTML → mudah dipelajari.
📌 Apa yang berubah?

- Font diganti agar lebih modern.
- Header diberi garis bawah.
- Judul lebih rapi dan berwarna.
- Teks miring (<i>) diberi warna berbeda agar lebih menonjol.

Hasil :
<img src="/img/h2.png">

3. Menambahkan Inline CSS

Contohnya:
```
<p style="text-align: center; color: #ccd8e4;">Kami sedang belajar HTML dan CSS dasar pada matakuliah <b>Pemograman Web</b> di <i>Universitas Pelita Bangsa</i>. Pelajaran pertama yang kami dapat adalah membuat tampilan web sederhana dalam rangka mengenla tag-tag dasar HTML dan CSS.</p>
```
📌 Bedanya dengan internal:

- Inline CSS ditempel langsung di elemen HTML dengan atribut style.
- Cepat untuk ubah tampilan satu elemen saja.
- Tapi, kalau halaman besar, inline CSS bikin kode berantakan dan sulit dirawat.
- Hasilnya: teks paragraf lebih rapi karena posisinya di tengah dan warnanya berbeda dari teks default.

Hasil :
<img src="/img/h3.png">

4. Membuat CSS Eksternal 
CSS dipisah dalam file lain, misalnya `style_eksternal.css`:
```
nav {
    background: #20A759;
    color:#fff;
    padding: 10px;
}
nav a {
    color: #fff;
    text-decoration: none;
    padding:10px 20px;
}
nav .active,
nav a:hover {
    background: #0B6B3A;
}
```
Lalu dihubungkan ke HTML dengan:
```
    <link rel="stylesheet" href="style_ekternal.css" type="text/css">
```
📌 Kenapa penting?

- Paling efisien untuk website besar.
- Bisa digunakan berulang di banyak halaman → konsistensi desain terjaga.
- Lebih mudah di-maintenance karena style terpusat.
Hasilnya: navigasi berubah jadi bar berwarna hijau dengan efek hover yang interaktif.

Hasil : 
<img src="/img/h4.png">

5. Menambahkan CSS Selector
Tambahan aturan CSS agar halaman makin menarik:
```
#intro {
background: #418fb1;
border: 1px solid #099249;
min-height: 100px;
padding: 10px;
}

#intro h1 {
    text-align: left;
    border: 0;
    color: #fff;
}

.button {
    padding: 15px 20px;
    background: #bebcbd;
    color: #fff;
    display: inline-block;
    margin: 10px;
    text-decoration: none;
}

.btn-primary {
    background: #E42A42;
}
```
📌 Hal menariknya:

- `#intro` → menargetkan elemen dengan `id="intro"`.
- `.button` → kelas umum untuk tombol.
- `.btn-primary` → variasi tombol utama (warna merah).
- Perpaduan warna biru, merah, dan putih membuat konten lebih hidup.
Hasil :
<img src="/img/h5.png">