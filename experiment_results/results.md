# Hasil Aktual Eksperimen RAG

PDF: `materi_pdina.pdf` · selesai: 2026-11-29T11:07:48

Ingest baseline (CHUNK_SIZE=100, CHUNK_OVERLAP=20): pages_read = 8, chunks_stored = 79


## Experiment 1 - Temperature


### temperature = 0.0

Konfigurasi: temperature=0.0, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=20

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output (run 1):**

Nilai‑nilai yang dipilih adalah  

* **Threshold τ = 0,5** – dipilih dari hasil log‑loss prediksi DINA pada data held‑out. Nilai terbaik mentah adalah τ = 0,65, tetapi seluruh rentang τ ∈ [0,45 ; 0,70] berada dalam satu standard error dari nilai terbaik; maka dipilih nilai netral 0,5 dengan aturan “one‑standard‑error” ke arah 0,5【materi_pdina.pdf | Page 4】.  

* **n_min = 5** – dipilih sebagai bukti minimum yang diperlukan. Pada prosedur split‑half (respons tiap siswa dibagi dua secara acak) konsistensi dihitung untuk tiap nilai n; nilai terkecil yang memberi konsistensi ≥ 0,85 adalah n = 5 (konsistensi = 0,857)【materi_pdina.pdf | Page 4】.  

Jadi, τ dipilih lewat analisis log‑loss dengan aturan satu standar error, sedangkan n_min dipilih lewat uji konsistensi split‑half, mengambil nilai terkecil yang memenuhi ambang konsistensi 0,85.


**Actual Output (run 2):**

Nilai‑nilai yang dipilih adalah  

- **Threshold τ = 0,5** – dipilih dari hasil log‑loss prediksi DINA pada data held‑out. Nilai mentah terbaik adalah τ = 0,65, tetapi semua nilai τ dalam rentang [0,45 – 0,70] berada dalam satu standar error dari nilai terbaik, sehingga dipilih nilai netral 0,5 dengan aturan *one‑standard‑error* ke arah 0,5【materi_pdina.pdf | Page 4】.  

- **n_min = 5** – dipilih sebagai bukti minimum yang diperlukan. Pada prosedur split‑half (respons tiap siswa dibagi dua secara acak) konsistensi dihitung untuk tiap nilai n; nilai terkecil yang memberikan konsistensi ≥ 0,85 adalah n = 5【materi_pdina.pdf | Page 4】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output (run 1):**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini diperkirakan dengan **variational EM**, yang menghasilkan **E‑step yang sangat kecil per siswa** dan membiarkan parameter tetap.  Hal ini membuat P‑DINA **lebih ringan, lebih transparan, dan lebih cocok untuk keputusan pendidikan**, sambil tetap memberikan kalibrasi yang jauh lebih baik (ECE 0,008 vs 0,036) dan parameter yang dapat ditafsirkan langsung (guess, slip, P(mastery))【Source: materi_pdina.pdf | Page 1】【Source: materi_pdina.pdf | Page 8】.


**Actual Output (run 2):**

P‑DINA tidak memakai algoritma EM DINA klasik karena ia diperkirakan dengan **variational EM**, yang menghasilkan proses E‑step yang sangat kecil per siswa (parameter tetap) sehingga model menjadi **lebih ringan, lebih transparan, dan lebih cepat** untuk dipakai dalam keputusan pendidikan.  Selain itu, kalibrasi P‑DINA dengan variational EM terbukti jauh lebih baik (ECE 0,008 vs 0,036) dan menghasilkan parameter (guess, slip, P(mastery)) yang langsung dapat diinterpretasikan, sedangkan model EM klasik cenderung lebih berat dan kurang memberikan estimasi yang ter‑kalibrasi dengan baik【Source: materi_pdina.pdf | Page 8】【Source: materi_pdina.pdf | Page 5】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380


### temperature = 0.2

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=20

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output (run 1):**

Nilai yang dipilih adalah  

- **Threshold τ = 0,5** – dipilih dari hasil log‑loss prediksi DINA pada data held‑out. Nilai mentah terbaik adalah τ = 0,65, tetapi semua nilai τ dalam rentang [0,45 – 0,70] berada dalam satu standar error dari nilai terbaik, sehingga dipilih nilai netral 0,5 (aturan one‑standard‑error ke arah 0,5)【Source: materi_pdina.pdf | Page: 4】.  

- **n_min = 5** – dipilih sebagai bukti minimum terkecil yang menghasilkan konsistensi ≥ 0,85 pada prosedur split‑half (diagnosis terpisah pada dua set respons acak). Dari tabel konsistensi, nilai terkecil yang memenuhi ambang tersebut adalah 5【Source: materi_pdina.pdf | Page: 4】.


**Actual Output (run 2):**

Nilai‑nilai yang dipilih adalah  

- **Threshold τ = 0,5** – dipilih dari pencarian nilai τ yang meminimalkan log‑loss pada prediksi DINA berlabel keras. Nilai mentah terbaik adalah τ = 0,65, tetapi semua nilai τ dalam rentang [0,45 – 0,70] berada dalam satu standar error dari nilai terbaik, sehingga dipilih nilai netral 0,5 dengan aturan *one‑standard‑error* ke arah 0,5【materi_pdina.pdf | Page 4】.  

- **n_min = 5** – dipilih sebagai bukti minimum terkecil yang menghasilkan konsistensi diagnosis ≥ 0,85 pada prosedur split‑half (respons tiap siswa dibagi dua secara acak). Pada tabel konsistensi, nilai n = 5 memberikan konsistensi 0,857, yang pertama kali melewati ambang 0,85【materi_pdina.pdf | Page 4】.  

Jadi, τ dipilih lewat analisis log‑loss dengan pertimbangan satu standar error, sedangkan n_min dipilih berdasarkan konsistensi diagnostik pada data split‑half.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output (run 1):**

P‑DINA tidak memakai algoritma EM DINA klasik karena ia diperkirakan dengan **variational EM** yang menghasilkan proses E‑step yang sangat kecil per siswa dan menjaga parameter tetap.  Hal ini membuat model menjadi **lebih ringan, lebih transparan, dan lebih cepat** dibandingkan dengan EM klasik yang biasanya memerlukan iterasi yang lebih berat.  Selain itu, variational EM memberikan kalibrasi yang jauh lebih baik (ECE 0,008 vs 0,036) serta parameter yang dapat ditafsirkan langsung (guess, slip, P(mastery)) —‑ keunggulan yang tidak didapatkan dari EM klasik [Source: materi_pdina.pdf | Page 1; Page 8].


**Actual Output (run 2):**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini diperkirakan dengan **variational EM**, yang menghasilkan **E‑step yang sangat kecil per siswa** sehingga model menjadi **lebih ringan, lebih transparan, dan lebih cocok untuk keputusan pendidikan**.  Selain itu, variational EM memberikan **kalibrasi yang jauh lebih baik** (ECE 0,008 vs 0,036) dan parameter yang langsung dapat diinterpretasikan (guess, slip, P(mastery) per konsep), sedangkan model EM klasik tidak memberikan keunggulan tersebut【Source: materi_pdina.pdf | Page: 1】【Source: materi_pdina.pdf | Page: 8】【Source: materi_pdina.pdf | Page: 5】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380


### temperature = 0.8

Konfigurasi: temperature=0.8, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=20

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output (run 1):**

**Jawaban**

- **Nilai threshold τ yang dipilih:** τ = 0,5.  
  *Cara memilih:* Nilai τ terbaik secara mentah adalah 0,65, namun semua nilai τ di antara 0,45 – 0,70 berada dalam satu standard error dari nilai terbaik. Karena itu dipilih nilai netral 0,5 dengan aturan “one‑standard‑error” ke arah 0,5. (Sumber: *materi_pdina.pdf*, hal 4)

- **Nilai n_min yang dipilih:** n_min = 5.  
  *Cara memilih:* Setiap respons siswa dibagi menjadi dua bagian secara acak, diagnosis dibuat terpisah untuk tiap bagian, lalu dihitung konsistensinya. n_min dipilih sebagai nilai terkecil yang menghasilkan konsistensi ≥ 0,85; pada tabel konsistensi, nilai 5 memberikan konsistensi 0,857 (≥ 0,85). (Sumber: *materi_pdina.pdf*, hal 4)


**Actual Output (run 2):**

**Nilai yang dipilih**

- **Threshold τ = 0,5**  
- **n_min = 5**

**Cara pemilihannya**

1. **Pemilihan τ**  
   - Nilai log‑loss terbaik pada prediksi DINA berlabel keras untuk data held‑out adalah τ = 0,65.  
   - Namun semua nilai τ dalam rentang **[0,45 – 0,70]** berada dalam satu standar error dari nilai terbaik.  
   - Menggunakan *one‑standard‑error rule* dan mengarah ke nilai netral, dipilih **τ = 0,5**.  
   *(Sumber: materi_pdina.pdf, halaman 4)*

2. **Pemilihan n_min**  
   - Data respons tiap siswa dibagi dua secara acak; diagnosis dibuat terpisah untuk tiap bagian dan kesepakatannya diukur.  
   - n_min ditetapkan sebagai nilai terkecil yang memberikan konsistensi **≥ 0,85**.  
   - Pada tabel konsistensi, n = 5 menghasilkan konsistensi 0,857 (≥ 0,85), sehingga **n_min = 5** dipilih.  
   *(Sumber: materi_pdina.pdf, halaman 4)*


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output (run 1):**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini menggunakan **variational EM** untuk meng‑estimate parameter dengan **prior higher‑order**.  Pendekatan variational memberi‑nya:

* **Kalibrasi yang jauh lebih baik** (ECE 0,008 vs 0,036) dibandingkan model lain yang memakai EM klasik 【Source: materi_pdina.pdf | Page: 5】  
* **Parameter yang langsung dapat ditafsirkan** (guess, slip, P(mastery) per konsep) 【Source: materi_pdina.pdf | Page: 5】  
* **E‑step yang kecil per siswa** sehingga model menjadi ringan, transparan, dan cocok untuk keputusan pendidikan 【Source: materi_pdina.pdf | Page: 8】

Dengan demikian, P‑DINA dipilih karena variational EM lebih efisien dan menghasilkan estimasi yang lebih akurat serta interpretabel dibandingkan EM DINA klasik.


**Actual Output (run 2):**

P‑DINA tidak memakai algoritma EM DINA klasik karena ia diestimasi dengan **variational EM**, yang menghasilkan **E‑step yang sangat kecil per siswa** dan menjaga parameter tetap.  Akibatnya model menjadi **lebih ringan, lebih transparan, dan lebih cepat** untuk dipakai dalam keputusan pendidikan, sambil memberikan **kalibrasi yang jauh lebih baik** (ECE 0,008 vs 0,036) serta parameter yang dapat ditafsirkan langsung (guess, slip, P(mastery))【Source: materi_pdina.pdf | Page 8】【Source: materi_pdina.pdf | Page 5】.  EM klasik cenderung lebih berat secara komputasi dan kurang memberikan keunggulan‑keunggulan tersebut.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380


## Experiment 2 - TOP_K


### TOP_K = 1

Konfigurasi: temperature=0.2, TOP_K=1, CHUNK_SIZE=100, CHUNK_OVERLAP=20

Jumlah chunk yang dikirim ke LLM sebagai context: 1 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

Nilai threshold yang dipilih adalah **τ = 0,5**.  Nilai ini dipilih dengan cara mengambil nilai terbaik mentah (τ = 0,65) dari log‑loss prediksi DINA pada respons held‑out, kemudian menerapkan *one‑standard‑error rule* ke arah nilai netral 0,5 karena seluruh rentang τ ∈ [0,45 ; 0,70] berada dalam satu standar error dari nilai terbaik.

Nilai **n_min** yang dipilih adalah **5**, yang ditetapkan sebagai bukti minimum.  

*Source: materi_pdina.pdf, halaman 4.*


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

Jawaban tidak ditemukan dalam dokumen yang diunggah.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838


### TOP_K = 4

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=20

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

**Nilai yang dipilih**

- **Threshold τ = 0,5**  
- **n_min = 5**  

**Cara pemilihannya**

- **τ** dipilih dari pencarian nilai yang meminimalkan log‑loss pada prediksi DINA dengan label keras pada data respons yang ditahan. Nilai mentah terbaik adalah τ = 0,65, tetapi semua nilai τ dalam rentang **[0,45 – 0,70]** berada dalam satu standar error dari nilai terbaik. Karena itu dipilih nilai netral **τ = 0,5** dengan menggunakan aturan *one‑standard‑error* yang mengarah ke 0,5【Source: materi_pdina.pdf | Page: 4】.

- **n_min** ditentukan dengan membagi respons tiap siswa menjadi dua bagian secara acak, membuat diagnosis terpisah untuk tiap bagian, lalu mengukur konsistensi di antara keduanya. Nilai n_min dipilih sebagai nilai terkecil yang menghasilkan konsistensi **≥ 0,85**. Dari tabel konsistensi per nilai n_min, nilai terkecil yang memenuhi kriteria tersebut adalah **n_min = 5**【Source: materi_pdina.pdf | Page: 4】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini diperkirakan dengan **variational EM**, bukan EM standar.  Variational EM memberikan **E‑step yang kecil per siswa** (parameter tetap) sehingga prosesnya lebih ringan, lebih transparan, dan lebih cocok untuk keputusan pendidikan.  Dengan pendekatan ini P‑DINA tetap “ringan” dan menghasilkan kalibrasi yang jauh lebih baik (ECE 0,008 vs 0,036) serta parameter yang langsung dapat ditafsirkan (guess, slip, P(mastery))【Source: materi_pdina.pdf | Page: 1】【Source: materi_pdina.pdf | Page: 8】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380


### TOP_K = 8

Konfigurasi: temperature=0.2, TOP_K=8, CHUNK_SIZE=100, CHUNK_OVERLAP=20

Jumlah chunk yang dikirim ke LLM sebagai context: 8 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

**Nilai yang dipilih**

- **Threshold τ = 0,5**  
- **n_min = 5**

**Cara pemilihannya (halaman 4, materi_pdina.pdf)**  

1. **τ**: Nilai log‑loss terbaik pada data held‑out adalah τ = 0,65, tetapi seluruh rentang τ ∈ [0,45 – 0,70] berada dalam satu standar error dari nilai terbaik. Dengan menerapkan aturan *one‑standard‑error* ke arah nilai netral, dipilih τ = 0,5.  

2. **n_min**: Ditentukan sebagai nilai terkecil yang menghasilkan konsistensi diagnosis ≥ 0,85 pada prosedur split‑half (respons tiap siswa dibagi dua secara acak). Pada tabel konsistensi, n = 5 memberikan konsistensi 0,857, sehingga dipilih n_min = 5.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920
- materi_pdina.pdf | halaman 2 | score 0.5686
- materi_pdina.pdf | halaman 8 | score 0.5503


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena dipilih **variational EM** yang memberikan beberapa keunggulan praktis:

* **Komputasi jauh lebih ringan** – hanya memerlukan “E‑step kecil per siswa” dengan parameter tetap, sehingga satu fitting selesai dalam ~30 detik di CPU (bandingkan dengan GPU‑intensive, jam‑hari pada model deep‑learning)【Source: materi_pdina.pdf | Page 8】.  
* **Update tertutup** dan hanya memerlukan sekitar 44 iterasi, sehingga prosesnya lebih stabil dan dapat diprediksi【Source: materi_pdina.pdf | Page 7】.  
* **Kalibrasi lebih baik** (ECE 0,008 vs 0,036) dan menghasilkan parameter yang langsung bermakna (guess, slip, P(mastery) per konsep) dibandingkan model kompensatori lain【Source: materi_pdina.pdf | Page 5】.  
* Karena menggunakan prior higher‑order dan variational EM, model tetap **ringan, transparan, dan cocok untuk keputusan pendidikan**, sementara kualitasnya tetap bergantung pada Q‑matrix dan asumsi DINA【Source: materi_pdina.pdf | Page 8】.

Dengan demikian, P‑DINA menghindari EM klasik karena variational EM lebih efisien, memberikan estimasi yang lebih terkalibrasi, dan menghasilkan parameter yang mudah diinterpretasikan untuk aplikasi pendidikan.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380
- materi_pdina.pdf | halaman 7 | score 0.5353


## Experiment 3 - Chunk Size


### CHUNK_SIZE = 50

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=50, CHUNK_OVERLAP=20

**Chunks Stored:** 172 (pages_read = 8)

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

Nilai‑nilai yang dipilih adalah  

- **Threshold τ = 0,5**.  Nilai ini dipilih karena seluruh nilai τ dalam rentang [0,45 – 0,70] berada dalam satu standard error dari nilai terbaik; dengan menggunakan “aturan one‑standard‑error” dipilih nilai netral 0,5 (​materi_pdina.pdf, hal 4).  

- **n_min = 5**.  Nilai ini merupakan nilai terkecil yang menghasilkan konsistensi ≥ 0,85; pada tabel konsistensi terlihat bahwa pada n = 5 konsistensinya 0,857 (≥ 0,85), sehingga dipilih sebagai bukti minimum (​materi_pdina.pdf, hal 4).


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6682
- materi_pdina.pdf | halaman 7 | score 0.6581


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena dirancang agar **ringan, transparan, dan dapat di‑optimasi dengan teknik‑teknik pembelajaran mesin modern**.  
- Pada tahap estimasi, P‑DINA menggunakan **gradient‑descent + back‑propagation dengan banyak epoch** serta **Variational EM dengan update tertutup** (lihat materi_pdina.pdf, hal 7).  
- Pendekatan ini menggantikan EM klasik yang biasanya lebih berat secara komputasi, sehingga cocok untuk aplikasi keputusan pendidikan yang memerlukan model yang cepat dan mudah dipahami (materi_pdina.pdf, hal 8).  

Jadi, P‑DINA memilih metode optimasi tersebut demi efisiensi, keterbukaan, dan kesesuaian dengan kebutuhan praktis, bukan menggunakan EM DINA klasik.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 7 | score 0.6069
- materi_pdina.pdf | halaman 8 | score 0.6056
- materi_pdina.pdf | halaman 1 | score 0.5838


### CHUNK_SIZE = 100

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=20

**Chunks Stored:** 79 (pages_read = 8)

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

Nilai‑nilai yang dipilih adalah  

* **Threshold τ = 0,5** – dipilih dari pencarian nilai τ yang meminimalkan log‑loss pada prediksi DINA berlabel keras. Nilai mentah terbaik adalah τ = 0,65, tetapi semua nilai τ dalam rentang [0,45 – 0,70] berada dalam satu standar error dari nilai terbaik; maka dipilih nilai netral 0,5 menurut aturan *one‑standard‑error* ke arah 0,5. 【materi_pdina.pdf | hal 4】

* **n_min = 5** – dipilih sebagai bukti minimum terkecil yang menghasilkan konsistensi diagnosis ≥ 0,85 pada prosedur split‑half (respons tiap siswa dibagi dua secara acak). Dari tabel konsistensi, nilai konsistensi mencapai 0,857 pada n = 5, sehingga dipilih n_min = 5. 【materi_pdina.pdf | hal 4】


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini diperkirakan dengan **variational EM**, bukan EM standar.  Variational EM memberikan **E‑step yang sangat kecil per siswa** (parameter tetap), sehingga model menjadi **lebih ringan, lebih transparan, dan lebih cocok untuk keputusan pendidikan**.  Selain itu, kalibrasi P‑DINA dengan variational EM terbukti jauh lebih baik (ECE 0,008 vs 0,036) dan menghasilkan parameter yang langsung dapat ditafsirkan (guess, slip, P(mastery) per konsep) dibandingkan pendekatan klasik atau model kompensatori lain【Source: materi_pdina.pdf | Page 1】, 【Source: materi_pdina.pdf | Page 8】, 【Source: materi_pdina.pdf | Page 5】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380


### CHUNK_SIZE = 120

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=120, CHUNK_OVERLAP=20

**Chunks Stored:** 63 (pages_read = 8)

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

**Nilai yang dipilih**

- **Threshold τ = 0,5**  
- **n_min = 5**  

**Cara pemilihannya**

- **τ** dipilih dengan menguji log‑loss pada prediksi DINA berlabel keras menggunakan data held‑out. Nilai mentah terbaik adalah 0,65, tetapi seluruh nilai τ dalam rentang **[0,45 – 0,70]** berada dalam satu standar error dari nilai terbaik. Dengan menerapkan *one‑standard‑error rule* ke arah nilai netral, dipilih τ = 0,5【Source: materi_pdina.pdf | Page: 4】.

- **n_min** ditentukan sebagai ukuran respons terkecil yang menghasilkan konsistensi ≥ 0,85. Dari tabel konsistensi per “paruh” (n = 1, 2, 3, 4, 5, 6, 8) konsistensi mencapai 0,857 pada n = 5, sehingga n_min dipilih sebesar 5【Source: materi_pdina.pdf | Page: 4】.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6947
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena ia diperkirakan dengan **variational EM** yang lebih ringan dan dapat dioptimasi lewat gradient‑descent/back‑propagation.  Variational EM memberikan perkiraan posterior yang efisien (E‑step kecil per siswa) sehingga model tetap “ringan, transparan, dan cocok untuk keputusan pendidikan”, sedangkan EM klasik biasanya memerlukan perhitungan eksak yang jauh lebih mahal dan kurang skalabel untuk data besar.  

**Sumber:** materi_pdina.pdf, hal 1 – menyebutkan penggunaan variational EM; hal 7 – menjelaskan algoritma gradient descent + variational EM.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5713
- materi_pdina.pdf | halaman 7 | score 0.5683
- materi_pdina.pdf | halaman 8 | score 0.5383


## Experiment 4 - Chunk Overlap


### CHUNK_OVERLAP = 0

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=0

**Chunks Stored:** 72 (pages_read = 8)

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

**Nilai yang dipilih**

- **Threshold τ = 0,5**  
- **n_min = 5**

**Cara pemilihannya**

- **τ** dipilih dari hasil pencarian nilai yang meminimalkan log‑loss pada prediksi DINA dengan label keras untuk data respons yang ditahan (held‑out). Nilai mentah terbaik adalah 0,65, namun semua nilai τ di antara 0,45‑0,70 berada dalam satu standar error dari nilai terbaik. Dengan menerapkan “one‑standard‑error rule” ke arah nilai netral, dipilih τ = 0,5. (sumber: *materi_pdina.pdf*, hal 4)

- **n_min** ditentukan sebagai bukti minimum yang diperlukan agar diagnosis tetap konsisten. Respons tiap siswa dibagi dua secara acak, diagnosis dibuat terpisah, lalu diukur konsistensinya. Nilai n_min dipilih sebagai nilai terkecil yang menghasilkan konsistensi ≥ 0,85; pada tabel konsistensi, n = 5 memberikan konsistensi 0,857, sehingga n_min = 5. (sumber: *materi_pdina.pdf*, hal 4)


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini diperkirakan dengan **variational EM** yang memberikan beberapa keunggulan penting:

* **Kalibrasi yang jauh lebih baik** – P‑DINA menghasilkan nilai ECE = 0,008 dibandingkan 0,036 pada pendekatan klasik, sehingga probabilitas mastery lebih dapat diandalkan【Source: materi_pdina.pdf | Page: 5】.  
* **Update tertutup dan lebih efisien** – variational EM memungkinkan pembaruan parameter secara tertutup dalam sekitar 44 iterasi, sementara EM klasik biasanya memerlukan banyak epoch dan gradient descent yang lebih lambat【Source: materi_pdina.pdf | Page: 7】.  
* **Mendukung prior higher‑order** – variational EM memudahkan penyertaan prior yang lebih kompleks pada tingkat konsep, sesuatu yang tidak mudah diakomodasi oleh EM DINA standar【Source: materi_pdina.pdf | Page: 1】.  

Dengan demikian, P‑DINA memilih variational EM karena memberikan estimasi yang lebih akurat, lebih cepat, dan dapat menangani prior yang lebih kaya dibandingkan EM DINA klasik.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5708
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 7 | score 0.5388
- materi_pdina.pdf | halaman 5 | score 0.5380


### CHUNK_OVERLAP = 20

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=20

**Chunks Stored:** 79 (pages_read = 8)

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

Nilai‑nilai yang dipilih adalah  

* **Threshold τ = 0,5** – dipilih dari hasil pencarian nilai τ yang meminimalkan log‑loss pada prediksi DINA berlabel keras untuk data held‑out. Nilai mentah terbaik adalah τ = 0,65, tetapi semua nilai τ dalam rentang **[0,45 – 0,70]** berada dalam satu standard error dari nilai terbaik. Karena itu dipilih nilai netral **0,5** dengan aturan “one‑standard‑error” ke arah nilai tengah. 【materi_pdina.pdf | Page 4】

* **n_min = 5** – dipilih sebagai bukti minimum yang diperlukan agar diagnosis konsisten. Pada prosedur split‑half (respons tiap siswa dibagi dua secara acak) konsistensi dihitung untuk berbagai nilai n_min; nilai terkecil yang memberikan konsistensi **≥ 0,85** adalah **n_min = 5** (konsistensi = 0,857). 【materi_pdina.pdf | Page 4】

Jadi, τ dipilih lewat evaluasi log‑loss dengan pertimbangan satu standard error, sedangkan n_min dipilih lewat analisis konsistensi pada data split‑half, mengambil nilai terkecil yang memenuhi ambang konsistensi 0,85.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena model ini diperkirakan dengan **variational EM**, yang menghasilkan estimasi yang lebih ringan dan lebih transparan.  Dengan variational EM – E‑step yang kecil per siswa dan parameter yang tetap – P‑DINA menjadi “ringan, transparan, dan cocok untuk keputusan pendidikan” (materi_pdina.pdf, hal 8).  Selain itu, kalibrasi P‑DINA jauh lebih baik (ECE 0,008 vs 0,036) dan parameternya (guess, slip, P(mastery)) memiliki makna langsung, sehingga lebih dipertahankan dibandingkan EM klasik (materi_pdina.pdf, hal 5).


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 1 | score 0.5838
- materi_pdina.pdf | halaman 8 | score 0.5443
- materi_pdina.pdf | halaman 5 | score 0.5380


### CHUNK_OVERLAP = 40

Konfigurasi: temperature=0.2, TOP_K=4, CHUNK_SIZE=100, CHUNK_OVERLAP=40

**Chunks Stored:** 85 (pages_read = 8)

Jumlah chunk yang dikirim ke LLM sebagai context: 4 (daftar sources di bawah sudah dideduplikasi per halaman oleh aplikasi)


**Pertanyaan:** Berapa nilai threshold τ dan n_min yang dipilih, dan bagaimana cara memilihnya?


**Actual Output:**

**Nilai yang dipilih**

- **Threshold τ = 0,5**  
- **n_min = 5**  

**Cara pemilihannya (berdasarkan materi_pdina.pdf, hal 4)**  

1. **Pemilihan τ** – τ dipilih dari nilai yang meminimalkan log‑loss pada prediksi DINA dengan label keras untuk respons held‑out. Nilai mentah terbaik adalah τ = 0,65, namun semua nilai τ dalam rentang **[0,45 – 0,70]** berada dalam satu standar error dari nilai terbaik. Dengan menerapkan *one‑standard‑error rule* ke arah nilai netral, dipilih τ = 0,5.  

2. **Pemilihan n_min** – n_min ditentukan sebagai bukti minimum yang diperlukan agar diagnosis konsisten. Pada prosedur split‑half (respons tiap siswa dibagi dua secara acak), konsistensi dihitung untuk berbagai nilai n. Nilai terkecil yang menghasilkan konsistensi **≥ 0,85** adalah **n = 5** (konsistensi = 0,857). Jadi n_min dipilih sebagai 5.


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 4 | score 0.6594
- materi_pdina.pdf | halaman 5 | score 0.5920


**Pertanyaan:** Kenapa P-DINA tidak memakai algoritma EM DINA klasik?


**Actual Output:**

P‑DINA tidak memakai algoritma EM DINA klasik karena ia dirancang agar **ringan, transparan, dan cepat** untuk keputusan pendidikan.  
Alih‑alih menggunakan EM standar yang memerlukan iterasi E‑step yang besar untuk semua siswa dan parameter, P‑DINA memperkirakan model dengan **variational EM** sehingga E‑step hanya kecil per siswa sementara parameter tetap (lihat materi_pdina.pdf, hal 1). Pendekatan ini memungkinkan penggunaan prior higher‑order dan mengurangi beban komputasi, sehingga kualitas estimasi tetap bergantung pada Q‑matrix dan asumsi DINA tanpa memerlukan proses EM klasik yang lebih berat.  

*Source: materi_pdina.pdf, halaman 1 & 8.*


**Sources / Similarity Score:**

- materi_pdina.pdf | halaman 8 | score 0.6056
- materi_pdina.pdf | halaman 1 | score 0.5838
