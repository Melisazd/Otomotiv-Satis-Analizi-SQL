# Otomotiv Satış, Müşteri Tercihleri ve Talep Planlama Analizi

## Projenin Amacı ve İş Problemi

Bu projede, otomotiv sektöründeki satış verileri kullanılarak marka ve model bazında satış performansının, müşteri tercihlerinin ve yıllara göre pazar eğilimlerinin analiz edilmesi amaçlanmıştır.

Çalışma kapsamında eksik veriler kontrol edilmiş; marka, model, kasa tipi, renk, yakıt türü, fiyat ve donanım özellikleri satış adetleri ve müşteri değerlendirme puanları açısından incelenmiştir. Elde edilen sonuçlarla satış performansının farklı boyutlarda değerlendirilmesi ve talep planlama süreçlerine veri odaklı içgörüler sunulması hedeflenmiştir.

## Kullanılan Araçlar ve Yöntemler

- **Veritabanı:** Microsoft SQL Server
- **Sorgulama Aracı:** SQL Server Management Studio (SSMS)
- **Uygulanan SQL Teknikleri:**
  - Eksik verilerin tespiti ve veri kalitesi kontrolleri
  - `DELETE` ile eksik kayıtların silinmesi (uygulandığında)
  - `GROUP BY` ve `ORDER BY` ile gruplama ve sıralama
  - `SUM`, `AVG` ve `ROUND` ile toplulaştırma ve hesaplamalar
  - `TRY_CAST` ile veri tipi dönüşümü
  - `LEFT` ile metin alanlarından veri çıkarımı
  - `TOP` ile ilk sıralardaki sonuçların belirlenmesi

## Analiz Başlıkları ve Kapsam

1. **Veri Hazırlığı ve Kalite Kontrolü:** Eksik değer içeren kayıtların tespit edilmesi ve analiz öncesi veri kalitesinin incelenmesi.
2. **Satış Performansı Analizi:** Marka ve model bazında satış tutarlarının ve satış adetlerinin karşılaştırılması.
3. **Müşteri Tercihleri:** Kasa tipi ve renk seçeneklerine göre satış adetlerinin incelenmesi.
4. **Yakıt Tüketimi ve Satış Analizi:** Yakıt türü ve MPG değerlerine göre satış tutarlarının ve satış adetlerinin karşılaştırılması.
5. **Fiyat ve Müşteri Memnuniyeti Analizi:** Model bazında ortalama araç fiyatı, toplam satış tutarı ve müşteri değerlendirme puanlarının incelenmesi.
6. **Güvenlik ve Donanım Özellikleri:** Güvenlik ve eğlence donanımlarına göre satış tutarlarının ve müşteri değerlendirme puanlarının karşılaştırılması.
7. **Piyasa Eğilimi (Trend) Analizi:** Yıllara göre marka, model, kasa tipi ve yakıt türü bazında satış adetlerinin incelenmesi.

## Öne Çıkan Analiz Bulguları

- **Satış Performansı:** Model bazında satış tutarı sıralamasında Chevrolet Corvette ilk sırada yer alırken Genesis GV80 ve Ford Explorer üst sıralarda bulunmaktadır.
- **Müşteri Değerlendirmeleri:** İncelenen modellerin ortalama müşteri değerlendirme puanları 4,60–4,90 aralığında yoğunlaşmaktadır.
- **Model Karşılaştırması:** Mercedes S-Class ve Tesla Model 3 gibi modellerin müşteri değerlendirme puanları ile satış adetleri birlikte incelenerek farklı modellerin performansları karşılaştırılmıştır.

## Gelecek Adımlar

SQL sorgularıyla gerçekleştirilen analizlerin Microsoft Power BI ortamına aktarılması ve sonuçların etkileşimli bir yönetici raporu (dashboard) üzerinden görselleştirilmesi planlanmaktadır.
