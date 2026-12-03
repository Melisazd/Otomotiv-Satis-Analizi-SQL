Otomotiv Satış, Müşteri Tercihleri ve Talep Planlama Analizi

Projenin Amacı ve İş Problemi
Bu projede, otomotiv sektöründeki satış performansını, müşteri tercihlerini ve yıllar içindeki pazar eğilimlerini analiz ederek stok ve talep planlama süreçlerine veri odaklı içgörüler sunmak amaçlanmıştır. 

Çalışma kapsamında ham satış verileri temizlenmiş; marka, model, kasa tipi, yakıt verimliliği, fiyat duyarlılığı ve donanım özelliklerinin satış adetleri üzerindeki etkileri sorgulanmıştır.

 Kullanılan Araçlar ve Yöntemler
Veri Tabanı ve Sorgulama: Microsoft SQL Server
Uygulanan Teknikler: Veri temizleme (eksik veri filtreleme ve silme), veri tipi dönüşümleri (`TRY_CAST`), metin parçalama (`LEFT`), gruplama (`GROUP BY`) ve çok boyutlu sıralama analizleri.

 Analiz Başlıkları ve Kapsam
1. Veri Hazırlığı ve Temizliği: Analiz sonuçlarını saptırabilecek eksik değer içeren kayıtların tespiti ve veritabanından temizlenmesi.
2. Satış Performansı Analizi: Ciro ve satış adedi bazında pazar lideri olan marka, model ve üretim yıllarının belirlenmesi.
3. Müşteri Tercihleri: Kasa tipi ve renk seçeneklerinin satış hacmine etkisinin incelenerek bayi stok dağılımı için temel oluşturulması.
4. Yakıt Verimliliği Analizi: Yakıt türü ve menzil verimliliğinin tüketici satın alma kararları üzerindeki etkisinin ölçülmesi.
5. Fiyat Duyarlılığı ve Memnuniyet: Araç fiyatları ile müşteri değerlendirme puanları arasındaki ilişkinin incelenmesi.
6. Donanım ve Güvenlik Etkisi: Güvenlik ve multimedya özelliklerinin satış rakamları ve müşteri memnuniyetine katkısının değerlendirilmesi.
7. Piyasa Eğilimi (Trend) Analizi: Yıllar içinde değişen kasa tipi ve yakıt türü taleplerinin takip edilerek gelecek dönem planlamasına ışık tutulması.

 Öne Çıkan Analiz Bulguları
* Ciro Liderliği: Model bazlı ciro sıralamasında **Chevrolet Corvette** en yüksek toplam satış hacmine ulaşırken, **Genesis GV80** ve **Ford Explorer** onu takip etmektedir.
* Müşteri Memnuniyeti: İncelenen tüm modellerde ortalama müşteri puanları **4.60 ile 4.90** aralığında yoğunlaşmaktadır. Yüksek ciro getiren modeller aynı zamanda en yüksek müşteri memnuniyeti puanlarına sahiptir.
Niş Segment Fırsatları: Mercedes S-Class ve Tesla Model 3 gibi modeller toplam satış adedinde orta sıralarda yer almasına rağmen **4.85 ve üzeri** memnuniyet puanlarıyla yüksek marka sadakati göstermektedir.

Gelecek Adımlar
 SQL sorgularından elde edilen temizlenmiş veri seti **Microsoft Power BI** ortamına aktarılarak yönetici özeti niteliğinde etkileşimli bir gösterge paneli (dashboard) eklenecektir.
