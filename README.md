# Namaz vakitleri

Bir mobil uygulamanın kullandığı, il başına bölünmüş yıllık namaz vakitleri (Türkiye ve KKTC).

- `version.json`: yıl başına dosya listesi ve sha256 özetleri
- `iller.json`: il ve ilçe listesi, ilin saat dilimi
- `<yıl>/<il>.json`: ilin tüm ilçeleri. `v[i]`, 1 Ocak + i. günün altı vaktidir (`SSDD` × 6: imsak, güneş, öğle, ikindi, akşam, yatsı). `hicri[i]` o günün hicri tarihidir. Saatler ilin yerel saatidir.

**Kaynak:** Vakitler Diyanet İşleri Başkanlığı'na aittir. 2027 verisi 25-29 Aralık 2026'da [Diyanet'in vakit sitesindeki](https://namazvakitleri.diyanet.gov.tr) yıllık tablolardan alınıp biçimi değiştirilmiştir. Bu depo Başkanlığın resmî deposu değildir.

Diyanet'te ayrı vakti olmayan 134 ilçe, bağlı olduğu il merkezinin vaktini kullanır. Diyanet tabloyu sonradan değiştirebilir; ibadet için Diyanet takvimini esas alın.

İl ve ilçe listesi [ezanvakti-imsakiyem-api](https://github.com/karademirmustafa/ezanvakti-imsakiyem-api) açık veri setinden düzenlenmiştir.

Dosyalar yalnızca kendi uygulamamız içindir, adres ve biçim haber verilmeden değişebilir.
