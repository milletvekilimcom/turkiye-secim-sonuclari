# Türkiye milletvekili genel seçimleri • İl bazında sonuçlar

**Turkish parliamentary election results by province (2002–2023)**  
This dataset covers seven parliamentary elections across all 81 provinces of Türkiye.  
Compare party vote totals, turnout and seats using the [combined CSV](tum-iller.csv) or [individual province files](iller/).  
[Milletvekilim.com](https://milletvekilim.com/acik-veri) compiled the data from [Supreme Election Council (YSK) records](kaynaklar.csv) and shares it under [CC BY 4.0](LICENSE).

Kaynak: milletvekilim.com

[Milletvekilim](https://milletvekilim.com) seçim arşivindeki Yüksek Seçim Kurulu (YSK) tablolarından derlenmiştir. 81 il, 7 seçim ve 567 il–seçim kaydı içerir.

## Dosyalar

- [İl dosyaları](iller/) — Her ilin yedi seçimdeki parti sonuçları tek dosyada. Örnek olarak [Ankara](iller/06-ankara.csv) ve [İstanbul](iller/34-istanbul.csv).
- [Tüm iller](tum-iller.csv) — Aynı sonuçların tek dosyada birleştirilmiş hâli. Her satır bir seçim, il ve partiye karşılık gelir. Bağımsızlar toplu gösterilir.
- [İl özetleri](il-ozetleri.csv) — Seçmen, kullanılan oy, geçerli ve geçersiz oy, katılım oranı ve toplam sandalye sayısı.
- [Kaynaklar](kaynaklar.csv) — Her seçim çevresinin kaynak bağlantısı ve arşiv notları.

## Kapsam

3 Kasım 2002, 22 Temmuz 2007, 12 Haziran 2011, 7 Haziran 2015, 1 Kasım 2015, 24 Haziran 2018 ve 14 Mayıs 2023 milletvekili genel seçimlerini kapsar. Haziran ve Kasım 2015 ayrı seçimlerdir.

**Siirt 2002** satırları iptal edilen 3 Kasım oylamasına aittir. 2003 yenileme seçimini yansıtmaz. Diğer özel durumlar için `notlar` alanını inceleyin.

## Veriyi kullanma

CSV dosyaları virgülle ayrılmıştır. Kodlama UTF-8 BOM, ondalık ayracı noktadır. Tarihler YYYY-AA-GG biçimindedir. Plaka kodlarındaki baştaki sıfırları korumak için `il_kodu` alanını metin olarak içe aktarın. Dosyaları `secim_tarihi` ve `il_kodu` ile eşleştirebilirsiniz.

| Alan | Açıklama |
|---|---|
| donem | TBMM yasama dönemi |
| parti_kodu, parti | Arşivdeki parti anahtarı ve görünen adı |
| il_oyu | İlde alınan oyların seçim çevreleri üzerinden toplamı |
| il_oy_orani_yuzde | İl oyu / ilin geçerli oyu × 100 |
| dagitim_dahil_oy | İlgili seçimdeki gümrük veya yurt dışı oy dağıtımı sonrasındaki toplam. İl oyuna tekrar eklenmez. |
| milletvekili | Parti dosyalarında kazanılan sandalye sayısı, il özetinde toplam kontenjan |
| katilim_yuzde | Kullanılan oy / kayıtlı seçmen × 100 |
| gecersiz_oy | Kullanılan oy ile geçerli oy farkı |

Birden fazla seçim çevresi bulunan illerde sayılar toplanmış, oranlar il toplamlarından hesaplanıp dört ondalığa yuvarlanmıştır. İl içi oyların toplamı yurt dışı oylarını içeren Türkiye geneli sonucundan farklı olabilir.

## Lisans

Milletvekilim.com tarafından hazırlanan bu veri derlemesi [Creative Commons Atıf 4.0 Uluslararası (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.tr) lisansıyla paylaşılır. Yeniden kullanımda kaynak ve lisans bağlantısını belirtin, varsa değişikliklerinizi açıklayın. Bağlantı verilen üçüncü taraf belgeleri bu lisansa dahil değildir.

Önerilen atıf

> Kaynak: milletvekilim.com — Türkiye milletvekili genel seçimleri, il bazında sonuçlar (2002–2023). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
