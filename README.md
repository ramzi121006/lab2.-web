
# Lab2web
<p>Nama : Muhamad valentino ramzi</p>
<P>Nim  : 312410454</P>
<p>Kelas: TI.24.A5 </p>

1. Membuat Dokumen HTML

Buat file baru lab2_css_dasar.html dengan struktur dasar HTML.

![Screenshot Step 1](langkah1.png)  


📸 Screenshot hasil tampilan awal

![Screenshot Step 1](hasil1.png)  



2. Menambahkan Internal CSS

Tambahkan CSS pada bagian <head>:

![Screenshot Step 1](langkkah2.png)  



📸 Screenshot setelah menggunakan Internal CSS

![Screenshot Step 1](hasil2.png)  


3. Menambahkan Inline CSS

Tambahkan pada elemen <p>:

![Screenshot Step 1](langkah3.png)  




📸 Screenshot hasil Inline CSS

![Screenshot Step 1](hasil3.png)  


4. Membuat Eksternal CSS

Buat file baru style_eksternal.css:

![Screenshot Step 1](langkah4_.png)  


Tambahkan pada file HTML:

![Screenshot Step 1](langkah4.png)  



📸 Screenshot hasil setelah menggunakan eksternal CSS


![Screenshot Step 1](hasil4.png)  



5. Menambahkan CSS Selector

Edit style_eksternal.css:

![Screenshot Step 1](langkah5_.png)  


📸 Screenshot hasil ID & Class Selector

![Screenshot Step 1](hasil5.png)  

# Pertanyaan

1. Lakukan eksperimen dengan mengubah dan menambah properti dan nilai pada kode CSS
dengan mengacu pada CSS Cheat Sheet yang diberikan pada file terpisah dari modul ini.

2. Apa perbedaan pendeklarasian CSS elemen h1 {...} dengan #intro h1 {...}? berikan
penjelasannya!

4. Apabila ada deklarasi CSS secara internal, lalu ditambahkan CSS eksternal dan inline CSS pada
elemen yang sama. Deklarasi manakah yang akan ditampilkan pada browser? Berikan
penjelasan dan contohnya!

6. Pada sebuah elemen HTML terdapat ID dan Class, apabila masing-masing selector tersebut
terdapat deklarasi CSS, maka deklarasi manakah yang akan ditampilkan pada browser?
Berikan penjelasan dan contohnya! ( <p id="paragraf-1" class="text-paragraf"> )



# **Jawaban Pertanyaan**

## **1. Eksperimen dengan CSS**

Kode awal:

```css
h1 {
    color: blue;
}
```

Hasil eksperimen dengan menambahkan properti:

```css
h1 {
    color: blue;                  /* Warna teks */
    font-size: 32px;              /* Ukuran huruf */
    text-align: center;           /* Rata tengah */
    background-color: #f0f0f0;    /* Latar belakang */
    padding: 10px;                /* Jarak dalam */
    border-radius: 8px;           /* Sudut melengkung */
    box-shadow: 2px 2px 5px gray; /* Bayangan */
}
```

Teks `<h1>` tampil lebih menarik dengan ukuran besar, background abu, dan efek bayangan.

---

## **2. Perbedaan `h1 {...}` dengan `#intro h1 {...}`**

* **`h1 {...}`** → berlaku untuk semua elemen `<h1>` di halaman.
* **`#intro h1 {...}`** → berlaku hanya untuk `<h1>` di dalam elemen dengan `id="intro"`.

**Contoh:**

```html
<div id="intro">
    <h1>Judul di Intro</h1>
</div>
<h1>Judul Biasa</h1>
```

```css
h1 {
    color: blue;   /* Semua h1 biru */
}
#intro h1 {
    color: red;    /* Tapi h1 di dalam #intro jadi merah */
}
```

Hasil: judul biasa = biru, judul dalam intro = merah.

---

## **3. Prioritas CSS (Inline, Internal, Eksternal)**

Urutan prioritas CSS jika konflik:

1. **Inline CSS** → tertinggi
2. **Internal CSS (`<style>`)**
3. **Eksternal CSS (`style.css`)** → terendah

**Contoh:**

```html
<head>
    <link rel="stylesheet" href="style.css"> <!-- Eksternal -->
    <style>
        p { color: green; } /* Internal */
    </style>
</head>
<body>
    <p style="color: red;">Teks Contoh</p> <!-- Inline -->
</body>
```

Jika di **style.css** ada:

```css
p { color: blue; }
```

Hasil di browser: **Teks berwarna merah** karena inline lebih kuat.

---

## **4. ID vs Class (Spesifisitas CSS)**

* **ID (`#id`)** lebih kuat dari **Class (`.class`)**.
* Jika keduanya dipakai pada elemen yang sama, maka **ID menang** jika ada konflik.

**Contoh:**

```html
<p id="paragraf-1" class="text-paragraf">Ini contoh paragraf</p>
```

```css
.text-paragraf {
    color: blue;
}
#paragraf-1 {
    color: red;
}
```

Hasil: teks **berwarna merah** karena ID lebih kuat.

Jika propertinya berbeda, maka keduanya akan digabung:

```css
.text-paragraf {
    font-size: 18px;
}
#paragraf-1 {
    color: red;
}
```

Hasil: teks **merah** dan **ukuran 18px**.


 
 Kesimpulan

CSS memiliki tiga cara penulisan: inline, internal, eksternal.

Selector digunakan untuk mengatur elemen secara spesifik (elemen, class, id).

Prioritas CSS: Inline > ID > Class > Elemen > Eksternal.

Dengan CSS, tampilan web menjadi lebih menarik, terstruktur, dan konsisten.
