🏠 Çeyiz Rehberi — Veri Odaklı Beyaz Eşya & Elektronik Karar Destek Platformu
Çeyiz Rehberi, ev kurma sürecindeki çiftlerin mağaza ziyaretleri öncesinde beyaz eşya ve tüketici elektroniği kategorilerindeki teknik terimleri anlaması, "Bu özellik benim için gerçekten gerekli mi?" sorusuna net yanıt bulması ve bütçesini doğru yönetmesi amacıyla geliştirilmiş, bağımsız ve mobil öncelikli bir rehber uygulamasıdır.

🎯 Projenin Amacı ve Çözülen Problem
Perakende satış noktalarındaki teknik jargon (ör. Zeolit kurutma, Full No Frost, Dual Cooling, VRR, eARC, pirolitik temizlik) ve gerçek hayatta nadiren kullanılan ek özellikler, alıcıların bütçelerini verimsiz kullanmasına neden olmaktadır. Bu proje; marka bağımsız, bilgi paneli (dashboard) estetiğinde, veriye dayalı bir filtreleme ve öğrenme deneyimi sunar.

✨ Öne Çıkan Özellikler
📚 Kapsamlı Kategori Rehberleri
Her kategori sayfası; önem dağılım grafikleri, fiyat etkisi rozetleri, teknik detay akordeonları, yan yana karşılaştırma tabloları ve pazarlama tuzakları analizleriyle standart bir bilgi mimarisine sahiptir:

Bulaşık Makinesi: Program verimliliği, kapasite (kişilik), dB ses analizleri, üçüncü çekmece ve kurutma teknolojileri.

Buzdolabı: Statik / Low Frost / No Frost / Full No Frost mimarileri, net hacim seçimi, iklim sınıfları ve kompresör teknolojileri.

Ankastre Set (Fırın, Ocak, Davlumbaz): İndüksiyon vs. Gazlı ocak altyapı gereksinimleri, pirolitik/katalitik temizlik ve standart niş ölçüleri.

Kurutma Makinesi: Yoğuşmalı vs. Isı pompalı sistemler, kWh tüketim farkları ve yerleşim/kule montajı kuralları.

Televizyon: Panel teknolojileri (LED, QLED, Mini LED, OLED), gerçek yenileme hızı (Hz), HDMI 2.1 standartları ve oturma mesafesi oranları.

🛠️ İnteraktif Karar ve Hesaplama Araçları (Sunucusuz / Client-Side)
Bana Hangisi Uygun? Sihirbazı: Kullanım alışkanlıklarına göre marka önermeden ideal teknik özellik setini belirler.

TV İzleme Mesafesi Hesaplayıcı: Oturma mesafesine göre önerilen ekran boyutunu (inç) ve ekran alanı farklarını hesaplar.

Yan Yana Karşılaştırma Aracı: Seçilen iki teknolojinin maliyet, tüketim ve pratik fayda farklarını tablo halinde sunar.

Isı Pompası Amortisman (Geri Ödeme) Hesaplayıcı: Güncel elektrik birim fiyatı ve haftalık kullanım sıklığına göre enerji tasarrufunun maliyet farkını kaç yılda kapattığını hesaplar.

Ankastre Niş Ölçü Kontrol Aracı: Mutfak dolabı boşluk ölçülerinin standart cihazlarla uyumluluğunu denetler.

Çeyiz Bütçe Planlayıcı: Kategori bazlı harcama dağılımını ve toplam bütçe oranlarını tarayıcı belleğinde (localStorage) takip eder.

Yazdırılabilir Çeyiz Kontrol Listesi: İlerleme çubuğu destekli, mağaza öncesi ve teslimat anı kontrol maddeleri içeren interaktif liste.

A–Z Teknik Terimler Sözlüğü: Anlık arama destekli, günlük hayattan benzetmelerle zenginleştirilmiş kavram sözlüğü.

🏗️ Teknik Mimari ve Tasarım Yaklaşımı
Zero-Dependency & Single-File Architecture: Harici bir framework veya build adımı gerektirmez; tüm HTML, CSS ve Vanilla JavaScript tek bir dosya içinde modüler olarak yapılandırılmıştır.

SPA (Single Page Application) Deneyimi: Hash tabanlı yönlendirme (#ana-sayfa, #buzdolabi, #araclar vb.) ile sayfa yenilenmeden hızlı geçişler sağlar; dinamik olarak document.title, meta description ve FAQPage JSON-LD şemalarını günceller.

Mobil Öncelikli ve Erişilebilir (A11y): Sabit mobil alt navigasyon çubuğu, yatay kaydırılabilir veri tabloları, klavye ile gezilebilir akordeonlar, ARIA etiketleri ve WCAG kontrast standartlarına uygun Açık / Koyu Tema desteği bulunur.

Yazdırma Optimizasyonu (@media print): Kontrol listesi ve bütçe özetlerinin temiz bir A4 çıktısı olarak alınabilmesi için özel yazdırma stilleri içerir.

🚀 Kurulum ve Çalıştırma
Proje tamamen istemci taraflı (client-side) çalıştığı için herhangi bir sunucu kurulumuna ihtiyaç duymaz:

Depoyu bilgisayarınıza klonlayın:

Bash
git clone https://github.com/kullanici-adiniz/ceyiz-rehberi.git
Proje dizinine gidin ve index.html dosyasını herhangi bir modern web tarayıcısında açın.

📄 Yasal Uyarı ve Veri Güncelliği
Bu platform bağımsız bir bilgilendirme rehberidir; herhangi bir beyaz eşya markası, distribütör veya perakende zinciriyle ticari bağı bulunmamaktadır.

Teknik standartlar, enerji sınıfı ölçekleri (AB/Türkiye A–G) ve piyasa koşulları Aralık 2026 itibarıyla derlenmiştir.

🤝 Katkıda Bulunma
Yeni ürün kategorileri (çamaşır makinesi, klima, dikey süpürge vb.) eklemek, hesaplama araçlarını geliştirmek veya teknik içeriklerdeki güncellemeleri paylaşmak için Pull Request gönderebilir ya da Issue açabilirsiniz.
