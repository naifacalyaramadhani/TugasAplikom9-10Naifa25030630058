* EMT untuk menyelesaikan masalah Kalkulus
  Nama : Naifa Calya Ramadhani
  NIM  : 25030630058

* BAB 1. Fungsi: Definisi, Kurva, dan Sifat-sifatnya
  // Secara matematis, fungsi f : A -> B adalah relasi yang memetakan setiap anggota himpunan domain A
  // ke tepat satu anggota kodomain B. Dalam EMT, fungsi dapat didefinisikan menggunakan operator ':='
  // (evaluasi langsung/numerik) atau '&=' (ekspresi simbolik Maxima).
  // - Fungsi Aljabar: Meliputi fungsi polinom, rasional, dan bentuk akar.
  // - Fungsi Trigonometri: Fungsi periodik seperti sin(x), cos(x), dan tan(x) dalam radian.
  // - Fungsi Eksponensial & Logaritma: Berbentuk f(x) = e^x (exp(x)) dan inversnya g(x) = ln(x) (log(x)).
  // - Komposisi Fungsi: Penggabungan dua fungsi yang didefinisikan sebagai (f o g)(x) = f(g(x)).

> function f(x) := x^2 - 2*x - 3; // Fungsi Aljabar (Kuadrat)
> function g(x) := sin(x); // Fungsi Trigonometri
> function h(x) := exp(-0.5*x); // Fungsi Eksponensial
> function k(x) := log(x); // Fungsi Logaritma Natural (ln x)
>
> // Komposisi Fungsi (f o g)(x) = f(g(x))
> function fog(x) := f(g(x));
> fog(pi/2)
>
> // Visualisasi kurva fungsi aljabar dan komposisi
> plot2d("f(x)", -2, 4, color=blue, thickness=2, title="Kurva f(x) dan f(sin(x))");
> plot2d("fog(x)", -2, 4, color=red, add=true);
> label("f(x)", 3, f(3), color=blue);
> label("f(sin(x))", 2, fog(2), color=red):

* BAB 2. Limit Fungsi
  // Limit fungsi f(x) untuk x mendekati c ditulis lim (x -> c) f(x) = L.
  // Nilai limit ada jika dan hanya jika limit kiri (x -> c-) sama dengan limit kanan (x -> c+).
  // Pada EMT, perhitungan limit simbolik menggunakan perintah Maxima limit(...) yang diawali tanda '&'.

> // 1. Limit Aljabar (Bentuk Tak Tentu 0/0)
> &limit((x^2 - 4)/(x - 2), x, 2)
>
> // 2. Limit Trigonometri
> &limit(sin(3*x)/x, x, 0)
>
> // 3. Limit Eksponensial dan Logaritma
> &limit((exp(x) - 1)/x, x, 0)
> &limit(x*log(x), x, 0, plus) // Limit kanan x -> 0+
>
> // 4. Pemeriksaan Limit Kiri dan Limit Kanan pada Fungsi Nilai Mutlak
> // Misal f(x) = |x|/x di x = 0
> &limit(abs(x)/x, x, 0, minus) // Limit Kiri
> &limit(abs(x)/x, x, 0, plus)  // Limit Kanan
>
> // Visualisasi perilaku fungsi di sekitar x = 2 untuk (x^2-4)/(x-2)
> plot2d("(x^2 - 4)/(x - 2)", 0, 4, title="Visualisasi Limit di x=2");
> plot2d(2, 4, points=true, style="o", color=red, add=true):

* BAB 3. Turunan Fungsi
  // Turunan pertama fungsi f(x) didefinisikan sebagai f'(x) = lim (h -> 0) [ f(x + h) - f(x) ] / h.
  // Secara geometris, f'(c) merepresentasikan gradien garis singgung kurva di titik (c, f(c)).
  // Di EMT, perintah diff(f(x), x) digunakan untuk menghitung turunan simbolik.

> // Turunan simbolik berbagai jenis fungsi
> &diff(x^4 - 4*x^3 + 10, x)
> &diff(exp(2*x) * cos(x), x) // Aturan perkalian & rantai
> &diff(log(x^2 + 1), x)
>
> // Visualisasi f(x) = x^3 - 3x dan turunannya f'(x)
> f &= x^3 - 3*x;
> df &= diff(f, x);
> plot2d(f, -2.5, 2.5, color=blue, thickness=2, title="Fungsi f(x) dan Turunannya f'(x)");
> plot2d(df, -2.5, 2.5, color=red, style="--", add=true);
>
> // Aplikasi: Mencari titik stasioner (f'(x) = 0)
> &solve(df = 0, x)

* BAB 4. Integral Tak Tentu
  // Integral tak tentu merupakan operasi kebalikan dari turunan (antiderivatif):
  // integral f(x) dx = F(x) + C.
  // Dalam EMT, perintah simbolik yang digunakan adalah integrate(f(x), x).

> // Rumus-rumus dasar integral tak tentu di EMT
> &integrate(3*x^2 + 4*x - 5, x)
> &integrate(sin(2*x) + cos(x), x)
> &integrate(x * exp(x), x) // Integral parsial otomatis
> &integrate(1/x, x)
>
> // Visualisasi Keluarga Kurva Antiderivatif dari f(x) = 2x (yaitu F(x) = x^2 + C)
> x = -3:0.05:3;
> C = [-2, 0, 2, 4]'; // Vektor kolom untuk konstanta C
> plot2d(x, x^2 + C, title="Keluarga Kurva Antiderivatif F(x) = x^2 + C"):

* BAB 5. Integral Tentu
  // Integral tentu dari f(x) pada selang [a, b] dievaluasi menggunakan Teorema Dasar Kalkulus:
  // integral_a^b f(x) dx = F(b) - F(a).
  // EMT menyediakan perintah integrate(f(x), x, a, b) untuk perhitungan analitik.

> // 1. Integral Tentu Analitik
> &integrate(sin(x), x, 0, pi)
> &integrate(exp(-x), x, 0, inf) // Integral tak wajar
>
> // 2. Aplikasi: Luas Daerah di Antara Dua Kurva
> // Hitung luas daerah yang dibatasi oleh y = 4 - x^2 dan y = x + 2
> f1 &= 4 - x^2;
> f2 &= x + 2;
> &solve(f1 = f2, x) // Mencari titik potong
> Luas &= integrate(f1 - f2, x, -2, 1);
> Luas()
>
> // Visualisasi arsiran luas daerah di antara dua kurva
> x = -2:0.05:1;
> plot2d(x, [4 - x^2, x + 2], filled=true, fillcolor=lightblue, title="Luas di Antara Kurva");
> plot2d("4 - x^2", -2.5, 2, color=blue, add=true);
> plot2d("x + 2", -2.5, 2, color=red, add=true):
>
> // 3. Aplikasi: Volume Benda Putar (Metode Cakram mengelilingi sumbu-x)
> // Kurva y = sqrt(x) dari x = 0 sampai x = 4 diputar 360 derajat
> Vol &= pi * integrate((sqrt(x))^2, x, 0, 4);
> Vol()

* BAB 6. Barisan dan Deret
  // - Barisan: Konvergen ke L jika lim (n -> inf) a_n = L.
  // - Deret Tak Hingga: Penjumlahan suku-suku barisan.
  // - Deret Geometri Tak Hingga: Memenuhi rumus sum a*r^n = a / (1 - r) untuk |r| < 1.
  // - Deret Taylor/Maclaurin: Representasi fungsi sebagai deret pangkat tak hingga di sekitar titik pusat.

> // 1. Limit Barisan dan Visualisasinya
> // Misal barisan a_n = (2*n + 1)/(n + 3)
> &limit((2*n + 1)/(n + 3), n, inf)
> n = 1:30;
> an = (2*n + 1)/(n + 3);
> plot2d(n, an, points=true, style="o", title="Kekonvergenan Barisan a_n menuju 2");
> plot2d("2", 1, 30, color=red, style="--", add=true):
>
> // 2. Deret Berhingga dan Tak Hingga (Menggunakan perintah sum)
> // Jumlah deret berhingga 1^2 + 2^2 + ... + 10^2
> &sum(k^2, k, 1, 10)
>
> // Jumlah deret geometri tak hingga: sum (1/2)^n dari n = 0 sampai inf
> &sum((1/2)^n, n, 0, inf), simpsum
>
> // 3. Aplikasi: Deret Taylor untuk sin(x) di sekitar x = 0 hingga orde-5
> &taylor(sin(x), x, 0, 5)

* BAB 7. Fungsi Multivariabel
  // Fungsi dua variabel z = f(x, y) memetakan pasangan terurut (x, y) in D subset R^2 ke bilangan real z.
  // - Grafik: Permukaan dalam ruang 3 dimensi atau kurva ketinggian (contour plot).
  // - Turunan Parsial: Turunan terhadap satu variabel dengan menganggap variabel lainnya konstan.
  // - Integral Lipat Dua: Menghitung volume di bawah permukaan atau massa lamina.

> // 1. Grafik 3D dan Plot Kontur
> // Misal f(x,y) = x^2 - y^2 (Permukaan Pelana / Saddle Point)
> plot3d("x^2 - y^2", -2, 2, -2, 2, title="Grafik 3D: z = x^2 - y^2");
>
> // Plot Kontur (Kurva Ketinggian)
> plot2d("x^2 - y^2", -2, 2, -2, 2, contour=true, level=-3:0.5:3, title="Plot Kontur"):
>
> // 2. Turunan Parsial
> fxy &= x^3*y + exp(x*y);
> &diff(fxy, x) // Turunan parsial terhadap x
> &diff(fxy, y) // Turunan parsial terhadap y
>
> // 3. Aplikasi Turunan Parsial: Optimasi (Mencari titik kritis)
> // Misal g(x,y) = x^2 + y^2 - 4x - 6y + 13
> gxy &= x^2 + y^2 - 4*x - 6*y + 13;
> &solve([diff(gxy, x) = 0, diff(gxy, y) = 0], [x, y])
>
> // 4. Integral Lipat Dua dan Aplikasinya (Volume di bawah permukaan)
> // Menghitung volume di bawah z = 4 - x - y di atas persegi panjang [0,1] x [0,2]
> Vol_3D &= integrate(integrate(4 - x - y, x, 0, 1), y, 0, 2);
> Vol_3D()