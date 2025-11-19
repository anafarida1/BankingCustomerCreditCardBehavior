Data Science: Bank Campaign Effect on Customer Credit Card Behavior :

Dataset “cust_seg.csv” memberikan gambaran menarik tentang bagaimana pengaruh campaign bank terhadap penggunaan kartu kredit nasabah.

Berdasarkan correlation heatmap, ditemukan korelasi yang cukup kuat antara: pre_usage: penggunaan kartu kredit sebelum campaign, post_usage_1month: 1 bulan setelah campaign,
latest_mon_usage: 1 bulan terakhir, post_usage_2ndmonth: 2 bulan setelah campaign.

Sementara itu, variabel sex hanya menunjukkan korelasi yang relatif rendah (0.26) terhadap penggunaan kartu kredit setelah campaign.

Dilakukan uji paired t-test dengan tingkat signifikansi α = 0.05. Ketika membandingkan penggunaan sebelum kampanye dengan satu bulan setelahnya, 
hasil statistik menunjukkan t-statistic -0.86731 dan p-value 0.38682. Angka ini jauh lebih besar dari batas signifikansi, 
sehingga tidak terlihat adanya perubahan penggunaan pada bulan pertama.

Namun, situasinya berubah ketika melihat data dua bulan setelah campaign. Dengan t-statistic -8.86683 dan p-value 0.00000, perbedaannya kuat secara statistik.
Ini menunjukkan bahwa terdapat perubahan signifikan pada penggunaan kartu kredit dua bulan setelah campaign.

Dilakukan pengujian terhadap penggunaan kartu kredit setelah campaign berdasarkan gender. Hasil independent t-test menunjukkan adanya perbedaan yang konsisten dalam pola penggunaan kartu kredit antara nasabah laki-laki dan perempuan, 
baik pada bulan pertama maupun bulan kedua setelah campaign.

