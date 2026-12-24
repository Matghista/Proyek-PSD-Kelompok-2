# Proyek-PSD-Kelompok-2
# Analisis Perbandingan Spectral Subtraction dan Wiener Filter Berbasis STFT untuk Reduksi Noise Suara Kendaraan pada Sinyal Vokal

Proyek Akhir **Pengolahan Sinyal Digital 2026**, Prodi Sains Data, FMIPA, Universitas Negeri Surabaya.

## Anggota Kelompok

| NIM | Nama |
| --- | --- |
| 25031554013 | Diah Retno Ayu Salsabila |
| 25031554036 | Ammalya Khoirun Nizak |
| 25031554141 | Kane Matthew Prastersen |

## Deskripsi

Proyek ini merancang, mengimplementasikan, dan membandingkan dua metode reduksi noise berbasis *Short-Time Fourier Transform* (STFT) untuk meredam suara kendaraan pada rekaman vokal:

- **Spectral Subtraction** (dengan faktor *over-subtraction* α dan *spectral floor* β)
- **Wiener Filter** (versi dasar dan versi *Decision-Directed*)
- **High-Pass Filter 500 Hz** sebagai metode pembanding

Energi noise kendaraan (20–500 Hz) tumpang tindih dengan frekuensi dasar suara manusia (85–255 Hz), sehingga filter statis ikut merusak vokal. Pendekatan STFT meredam noise secara selektif pada tiap frekuensi dan tiap waktu.

## Data

Seluruh audio dibuat di dalam notebook, jadi tidak ada berkas data yang perlu diunduh.

| Data | Cara pembuatan |
| --- | --- |
| Vokal | Google Text-to-Speech (`gTTS`, bahasa Indonesia), diubah menjadi mono 16 kHz |
| Noise mesin | Harmonik frekuensi pembakaran (45 Hz) dan gemuruh *low-pass* |
| Noise klakson | Dua nada (420 Hz dan 510 Hz) beserta harmonik, bunyi putus-putus |
| Noise kereta | Gemuruh, hentakan roda periodik, dan desis |
| Noise gabungan | Mesin + 0,7 × klakson + 0,8 × kereta |

Vokal dan noise dicampur secara digital pada SNR masukan −5, 0, 5, dan 10 dB, sehingga sinyal vokal bersih selalu diketahui dan dapat dipakai sebagai acuan evaluasi. Noise memakai *seed* tetap agar hasilnya dapat diulang.

## Cara Menjalankan

1. Buka `projek_akhir_PSD.ipynb` di Google Colab (tombol di atas, atau *File → Upload notebook*).
2. Pastikan Colab terhubung ke internet, karena `gTTS` memerlukan akses internet.
3. Pilih **Runtime → Run all**.
4. Hasil (audio, gambar, tabel) tersimpan di folder `hasil_psd/` pada ruang kerja Colab.

Pustaka yang dipakai: `numpy`, `scipy`, `pandas`, `matplotlib` (sudah tersedia di Colab), serta `gTTS` dan `soundfile` (dipasang otomatis oleh sel pertama notebook).

Untuk menjalankan di komputer lokal:

```bash
pip install numpy scipy pandas matplotlib gTTS soundfile jupyter
jupyter notebook projek_akhir_PSD.ipynb
```

## Struktur Notebook

| Bagian | Isi |
| --- | --- |
| Pendahuluan | Permasalahan, data, dan metode |
| Tahap 1 | Persiapan dan dataset: pembuatan vokal (gTTS), pembuatan noise, pencampuran, analisis spektrum awal |
| Tahap 2 | STFT/ISTFT, estimasi noise, Spectral Subtraction, Wiener Filter, HPF, uji rekonstruksi, metrik evaluasi |
| Tahap 3 | Pemilihan parameter (α, β, *a*, G_min) pada data validasi |
| Tahap 4 | 4 noise × 4 SNR × 4 metode, tabel hasil, waveform, spektrogram, uji dengar, uji keterbatasan estimasi noise |
| Kesimpulan | Ringkasan temuan |

## Pengaturan Utama

| Parameter | Nilai | Keterangan |
| --- | --- | --- |
| `FS` | 16000 | Sampling rate (Hz) |
| `N_FFT` | 1024 | Panjang *frame* STFT |
| `HOP` | `N_FFT // 4` | Tumpang tindih 75%, jendela Hann |
| `LEAD_IN` | 1.5 | Detik awal yang hanya berisi noise, dipakai untuk estimasi noise |
| `HPF_PRE` | 70 | High-pass lembut (Hz) saat *pre-processing* |
| `TEKS_VOKAL` | teks Indonesia | Kalimat yang diucapkan oleh gTTS |

## Metrik Evaluasi

SNR, ΔSNR, dan MSE (metrik utama), serta SegSNR, *log-spectral distance* (LSD), dan redaman energi di bawah 500 Hz (metrik pendukung). Evaluasi visual memakai waveform dan spektrogram.

## Ringkasan Hasil

Rata-rata seluruh 16 skenario pada eksekusi notebook kelompok:

| Metode | ΔSNR (dB) | MSE | SegSNR (dB) | LSD (dB) |
| --- | --- | --- | --- | --- |
| Spectral Subtraction | 6,38 | 0,0015 | 8,71 | 3,16 |
| Wiener (dasar) | 3,92 | 0,0028 | 7,52 | 4,09 |
| Wiener (Decision-Directed) | 6,98 | 0,0013 | 9,65 | 3,23 |
| HPF 500 Hz | −5,03 | 0,0195 | −2,09 | 5,50 |

Wiener *Decision-Directed* memberikan peningkatan SNR terbaik dan HPF 500 Hz memperburuk sinyal karena ikut membuang vokal. Angka dapat sedikit berbeda pada eksekusi ulang karena suara gTTS bergantung pada layanan Google.

## Keterbatasan

- Profil noise diestimasi sekali dari 1,5 detik pertama. Noise yang baru muncul setelah segmen itu (misalnya klakson) hampir tidak teredam.
- Audio bersifat sintetis (vokal gTTS dan noise model matematis), sehingga belum mewakili rekaman nyata di jalan raya.
- Fasa sinyal ber-noise dipakai apa adanya pada rekonstruksi.

## Referensi

1. Berouti, M., Schwartz, R., & Makhoul, J. (1979). Enhancement of speech corrupted by acoustic noise. *Proc. IEEE ICASSP*, 208–211. https://doi.org/10.1109/ICASSP.1979.1170788
2. Boll, S. F. (1979). Suppression of acoustic noise in speech using spectral subtraction. *IEEE Transactions on Acoustics, Speech, and Signal Processing, 27*(2), 113–120. https://doi.org/10.1109/TASSP.1979.1163209
3. Chen, J., Benesty, J., Huang, Y., & Doclo, S. (2006). New insights into the noise reduction Wiener filter. *IEEE Transactions on Audio, Speech, and Language Processing, 14*(4), 1218–1234. https://doi.org/10.1109/TSA.2005.860851
4. Ephraim, Y., & Malah, D. (1984). Speech enhancement using a minimum mean-square error short-time spectral amplitude estimator. *IEEE Transactions on Acoustics, Speech, and Signal Processing, 32*(6), 1109–1121. https://doi.org/10.1109/TASSP.1984.1164453
5. Lim, J. S., & Oppenheim, A. V. (1979). Enhancement and bandwidth compression of noisy speech. *Proceedings of the IEEE, 67*(12), 1586–1604. https://doi.org/10.1109/PROC.1979.11540
