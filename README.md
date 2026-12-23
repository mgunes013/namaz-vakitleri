# Namaz vakitleri

Bir mobil uygulamanın kullandığı, il başına bölünmüş yıllık namaz vakitleri (Türkiye ve KKTC).

- `version.json`: yıl başına dosya listesi ve sha256 özetleri
- `iller.json`: il ve ilçe listesi, ilin saat dilimi
- `<yıl>/<il>.json`: ilin tüm ilçeleri. `v[i]`, 1 Ocak + i. günün altı vaktidir (`SSDD` × 6: imsak, güneş, öğle, ikindi, akşam, yatsı). `hicri[i]` o günün hicri tarihidir. Saatler ilin yerel saatidir.

**Durum:** Deneme aşamasında. Bazı ilçelerde Diyanet'in güncel takviminden birkaç dakikaya kadar fark olabilir. İbadet için [Diyanet takvimini](https://namazvakitleri.diyanet.gov.tr) esas alın.

**Kaynak:** Vakitler Diyanet İşleri Başkanlığı'na aittir, 2027 verisi [ezanvakti-imsakiyem-api](https://github.com/karademirmustafa/ezanvakti-imsakiyem-api) açık veri setinden alınıp biçimi değiştirilmiştir. Bu depo Başkanlığın resmî deposu değildir.

Dosyalar yalnızca kendi uygulamamız içindir, adres ve biçim haber verilmeden değişebilir.
