# Değişiklikler

## 1.0.3 (14 Aralık 2026)
- Ayarlar → Gelişmiş → Yedekle ve geri yükle: panelin yerleşimini ve bu tabletin görünüm ayarlarını bir dosyaya indirebilir, sonra geri yükleyebilirsin. Dosya cihazında kalır, hiçbir yere gönderilmez; panel kilidi PIN'i yedeğe girmez. Dosyada odalarının ve cihazlarının adları bulunur; paylaşırken dikkat et.
- Kurulum sihirbazında odası olmayan cihazlara oda seçebilirsin; yalnız paneldeki yeri değişir, Home Assistant'taki ayar aynı kalır.
- Otomasyonlar'da yeni 'Telefona bildirim' hazır şablonları: mutfak zamanlayıcısında telefonda geri sayım, kapı zili çalınca kameralı bildirim, evden çıkınca açık kalanlar. Onayınla Home Assistant'a 'OtonomPanel' adlı bir otomasyon olarak kurulur; istediğin an kaldırabilirsin.
- Bildirimler Home Assistant mobil uygulamasının bildirim yoluyla gider; OtonomEv'e bir şey gitmez.
- Lisans ve koşullar 2026-12-10.1: hazır otomasyon şablonları maddesi eklendi.

## 1.0.2 (9 Aralık 2026)
- Düzenleme modunda sayfa başlığını değiştirebilir ya da gizleyebilirsin; menüdeki ad değişmez.
- Robot süpürge haritasının boyutunu düzenleme modunda seçebilirsin: Küçük, Orta, Büyük.
- Kalan süre kartında her sayacın adını ve türünü (çamaşır, bulaşık, kurutma makinesi, fırın…) ayarlayabilirsin; tür kendiliğinden tahmin edilir.
- Çalışan makine kartta canlı çizimle görünür; Performans modunda durur.
- Kalan süreyi dakika olarak bildiren makineler de Kalan süre kartında görünür.
- Enerji ve kişi kartları, Home Assistant'ta ayar eksikse ne yapacağını anlatır ve ilgili ayar sayfasını açar.
- Mutfak zamanlayıcısını ilk kez hazırlamak için gereken yönetici notu daha açık.
- Aynı cihazı birden fazla odaya ya da bölüme ekleyebilirsin; her kopyanın adı ve ayarı ayrıdır, silinen kopya asıl kartı etkilemez.
- Lisans ve koşullar 2026-12-08.2: sürüm haberi açıksa sunucunun yalnız günlük toplam istek sayısını tuttuğu yazıldı.

## 1.0.1 (8 Aralık 2026)
- Ayarlar → Gelişmiş: Performans modu. Açılınca bütün animasyonlar durur; yavaş tabletlerde panel daha akıcı çalışır.
- Ayarlar → Gelişmiş: Açılış sayfasına dön. Dokunulmayınca panel bu cihazın açılış sayfasına döner; süreyi seçebilir ya da kapatabilirsin (varsayılan 2 dk).
- Kapı zili ya da sensör penceresinin ekranda kalma süresini Lite'ta da seçebilirsin: 5 saniyeden kapatılana kadar.
- Hava durumu kurulu değilse kart, Home Assistant'ta nasıl kurulacağını anlatır ve kurulum sayfasını açar.
- Güvenlik sayfasındaki kartları silebilirsin; '+ Kart ekle' ile geri gelir.
- Ekran koruyucuda 'Hareketle uyan' seçimi Kaydet'ten sonra kaybolmuyor.
- Kart eklerken aradığın cihaz panelde zaten varsa ya da eklenemiyorsa nedeni yazılır.
- Robot süpürge sayfasında Bakım listesi kartın altında; harita büyükken boşluk kalmaz.
- Alçak yatay ekranlarda alt not ekrana tam sığar.
- Pro bekleme listesi kartı daha okunaklı: listedekilere özel lansman fiyatı.
- Lisans ve koşullar 2026-12-08.1: bir entegrasyonun cihaz görselini doğrudan internet adresiyle verdiği durumu açıklayan paragraf eklendi; panelin davranışı değişmedi.

## 1.0.0 (9 Aralık 2026)
- OtonomPanel betadan çıktı: Lite 1.0.0. Yeni özellik yok; ad ve sürüm değişti. Bu sürümden itibaren Lite'ta olan bir özellik sonradan ücretli yapılmaz ve Pro'ya taşınmaz.

## 0.9.11 (Beta, 5 Aralık 2026)
- Pro penceresi daha düzenli: özellik etiketleri her kartta aynı hizadan başlar, tüm özellikler listesinin başlıkları belirgin; bekleme listesindeysen bu açıkça görünür.

## 0.9.10 (Beta, 4 Aralık 2026)
- Düzeltme: mutfak zamanlayıcısı bitince uyarı penceresi ve ses bazen çıkmıyordu (Home Assistant zamanlayıcıyı bitişte hemen kapattığında).
- Pro'yu keşfet: önizlemeler daha net ve dokununca ekranın ortasında büyük oynar; yeni başlık "3D ev" (geliştirmede).

## 0.9.9 (Beta, 4 Aralık 2026)
- Pro'yu keşfet: Pro penceresi yenilendi. Üç başlık (Evdeki bütün ekranlar, İletişim, Evinin kendisi), örnek evden kısa sessiz önizlemeler; tam liste "Lite ve Pro'yu karşılaştır" bölümünde.
- Pro henüz satışta değil; Pro özellikleri satış başlayınca açılır.
- Pro: Mutfak zamanlayıcısı bitince panelin açık olduğu cihazın hoparlöründen uyarı sesi çalar; uyarı kapatılınca susar.

## 0.9.8 (Beta, 4 Aralık 2026)
- Oda penceresinde ışığın kartını yana sürükleyerek parlaklığını ayarlarsın; en sola çekmek ışığı kapatır.
- Oda penceresinde Düzenle ve Kapat simgeye döndü; sıcaklık ve nem daha büyük ve simgeli.
- "Oynatıcıları düzenle" penceresinde oynatıcılara ad verebilirsin; boş bırakırsan Home Assistant'taki ad kullanılır.
- Alarm bileşeninde gösterilecek alarm panelini seçebilirsin. Panele ulaşılamıyorsa evdeki başka bir alarm paneli önerilir.
- Robot süpürge: bakım isteyen parçaların uyarısı Lite'ta da görünür. Bütün parçaların kalan ömrü Pro'daki ayrıntılı bakım panelindedir.
- Pro henüz satışta değil; Pro özellikleri satış başlayınca açılır.
- Pro: Mutfak zamanlayıcısı boştayken 5, 10, 15 dk ve adlı zamanlayıcı düğmeleri daha büyük ve düzenli.

## 0.9.7 (Beta, 4 Aralık 2026)
- Yazılar duvar tabletinde uzaktan daha rahat okunur: sıcaklık, nem ve cihaz durumu yazıları koyulaştı.
- "Cihaz/kart ekle": cihazların yanında özel kartlar da eklenir.
- Kalan süre kartı: sayaçlar ve çamaşır, bulaşık makinesinin bitişi; çalışan sayaçlar ekran koruyucuda da görünür.
- Kapı zili ya da seçtiğin sensör tetiklenince kamera ekranın ortasında açılır.
- Güvenlik sayfasında güvenlikle ilgisi olmayan sensörler (ör. makine kapısı) listelenmez; düzenlemede geri eklenebilir.
- Kamera bağlantısı koparsa son görüntü saatiyle kalır; doğru alarm kodundan sonra eski hata yazısı kalkar.
- Pro henüz satışta değil; aşağıdaki Pro özellikleri geliştirildi ve panelde çalışıyor, satış başlayınca açılır.
- Pro: Mutfak zamanlayıcısı. Süre Home Assistant'ta tutulur, bütün tabletlerde aynı görünür; bitince ekranda uyarı çıkar.
- Pro: Robot süpürge Bakım paneli (fırça, filtre, sensör ömrü); kapı zili penceresinde kilit düğmesi ve kapanma süresi.
- Hazır Medya sayfası, 7 gün ve daha uzun grafik, birden çok özel sayfa ya da 8'den çok kart Pro'dadır. Hiçbir ayar silinmez. Lite yayımlandıktan sonra Lite'ta olan bir özellik Pro'ya taşınmaz.
- Uzun oda adları sığmazsa küçülüp üç satıra sarılır; Esc ile kapanan pencereden sonra odak açan düğmeye döner; gece ekran koruyucusundaki ipucu daha okunur.

## 0.9.6 (Beta, 2 Aralık 2026)
- Robot süpürge haritası alana sığar: resmin boş kenarları kırpılır, harita büyük görünür. Köşedeki ↻ düğmesiyle
  döndürülür (90°, 180°, 270° ya da otomatik: dikey harita yatay alanda kendiliğinden döner).
- Uzun oda adları iki satıra sarılır, kesilmez.
- Düzeltme: harita resmi başka bir adresten geliyorsa kırpma yapılmaz, harita eskisi gibi gösterilir.

## 0.9.5 (Beta, 29 Kasım 2026)
- Oda kartları yenilendi (tablet ve bilgisayar): simge, oda adı ve ışık düğmesi yan yana; kartlar kısaldı, daha çok
  oda sığar.
- Medya: parçası bittiği hâlde "çalıyor" görünen oynatıcılar (ör. Alexa) artık boşta gösterilir.
- Medya: oynatıcı listesine (Düzenle) ana ekranda kartı olmayan bir oynatıcı eklenip çıkarılabilir.
- Medya: ana ekran medya kartında oynatıcı seçici tek satıra sığar.
- Robot süpürge haritası düzenleme modunda 90° adımlarla döndürülebilir.
- iPad'de ana ekrana eklenmiş panelde üst çubuk durum çubuğunun altında başlar.
- Ekran koruyucu: iki sütunlu düzende yazdığın metin ortalanır.
- Düzeltme: açma-kapama düğmelerinin topu bazı listelerde düğmenin dışına taşıyordu.

## 0.9.4 (Beta, 28 Kasım 2026)
- Telefon görünümü: panel telefonda tek sütun açılır, aşağı kaydırarak kullanılır; pencereler ekranı kaplar.
- Başka bir cihazda aç: Ayarlar'daki QR kodu telefonla okut, panel orada açılsın. QR, Home Assistant'ın evdeki IP
  adresini gösterir (".local" adını bulamayan cihazlar için).
- Sayfalar arasında ekranı sağa sola kaydırarak geçebilirsin.
- Görünüm ölçeği: Ayarlar → Görünüm'den yazıları ve kartları büyüt ya da küçült.
- Kurulum kolaylaştı: Home Assistant adresi kendiliğinden gelir, "Paneli kur" düğmesi hep görünür, ilk açılışta üç
  kısa ipucu çıkar.
- Dokunma alanları büyüdü; Geri tuşu ve Esc açık pencereyi kapatır; bağlantı koparsa üstte açık bir uyarı çıkar.
- Güncellemeden sonra Ayarlar'ın en üstünde "Bu sürümde yenilikler" listesi çıkar.
- Ayarlar sadeleşti: "Yeni sürümleri haber ver" Ayarlar → Gelişmiş'e taşındı (davranışı aynı).
- Düzeltme: oda penceresinde kartların alt kısmı kesilmiyor.
- Kullanım koşulları 2026-11-28.1 sürümüne güncellendi.

## 0.9.3 (Beta, 21 Kasım 2026)
- Canlı hava arka planı yenilendi: yağmur, sağanak, şimşek, kar, karla karışık yağmur, dolu, sis, rüzgâr, bulut ve
  yıldızlı gece artık gerçekçi ve derinlikli. Efekt kartların arkasında kalır, kartları örtmez.

## 0.9.2 (Beta, 21 Kasım 2026)
- Kurulum sihirbazının son adımı panelin tablette ya da başka bir tarayıcıda açılacağı adresi gösterir.

## 0.9.1 (Beta, 21 Kasım 2026)
- Düzeltme: panel kenar çubuğundan açıldığında "Home Assistant ile giriş yap" artık "Invalid redirect URI" vermiyor.
  Giriş sayfası tam pencerede açılır, girişten sonra kenar çubuğundaki panele geri dönülür.

## 0.9.0 (Beta, 21 Kasım 2026)
İlk yayın (beta). Hataları Ayarlar → Destek ve sorun bildir'den iletebilirsin.
- Kendiliğinden kurulan tablet paneli: kurulum yardımcısı evi tarar, cihazları odalara yerleştirir, yeni cihaz
  gelince paneli günceller.
- Ana ekran (odalar, özet, medya, hava, alarm), şablon sayfalar (Robot Süpürge, Medya, Güvenlik), özel sayfalar,
  düzenleme modu ve kart ayarları; bütün cihaz türleri için ayrıntı pencereleri.
- Home Assistant'ın kendi girişi: tablet ayrı kullanıcıyla bir kez giriş yapar; uygulama giriş isteklerini yerel
  ağda dar bir iletici üzerinden taşır.
- Lite ücretsiz ve süresiz. Pro yakında: satış başlayınca lisansla açılacak (ev başına, internetsiz doğrulama);
  o gün Lite kullanan herkes Pro'yu 14 gün ücretsiz deneyebilecek.
- Destek ve sorun bildir: mesaj ve kişisel veri içermeyen tanı bilgisi yalnız sen "Gönder"e basınca gider.
- İsteğe bağlı "Yeni sürümleri haber ver" (kapalı gelir).
- Panel internetten hiçbir şey yüklemez; ayarlar Home Assistant'ta saklanır, bütün tabletler eşitlenir.
- Tablet günlükleri uygulamanın Günlük sekmesinde.
