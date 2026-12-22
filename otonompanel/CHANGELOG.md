# Değişiklikler / Changelog

## 1.0.12 (22 Aralık 2026)
- Önemli düzeltme: Home Assistant'ı 2026.8 (Ağustos 2026) ya da daha yeni bir sürümle sıfırdan kurduysan panel giriş yapamıyordu ("Connection refused"). Yeni kurulan Home Assistant 8123 yerine 80 portunu kullanıyor; panel artık doğru portu kendisi buluyor. Eski kurulumlarda değişen bir şey yok.
- Önemli düzeltme: elektrik kesintisinden ya da Home Assistant yeniden başladıktan sonra panel, Home Assistant daha açılırken yüklenirse kayıtlı kartları kaldırabiliyordu. Artık açılmasını bekler, kartlara dokunmaz.
- Portu Home Assistant'ta sonradan değiştirirsen kurulu cihazlar yeni porta kendiliğinden geçer; yeniden kurulum gerekmez.
- Home Assistant kapalıyken ya da yeni açılırken giriş denenirse panel bunu açıkça yazar.

*English:*
- Important fix: if you installed Home Assistant from scratch with version 2026.8 (August 2026) or later, the panel couldn't sign in ("Connection refused"). New installations use port 80 instead of 8123; the panel now finds the right port by itself. Nothing changes for older installations.
- Important fix: after a power cut or a Home Assistant restart, a panel that loaded while Home Assistant was still starting could remove your saved cards. It now waits and leaves your cards alone.
- If you change the port in Home Assistant later, devices that are already set up move to the new port on their own; there is no need to set them up again.
- If you try to sign in while Home Assistant is off or still starting, the panel now says so.

## 1.0.11 (22 Aralık 2026)
- Düzeltme: panelin iPadOS / iOS 16.4'ten eski iPad ve iPhone'larda (ör. iPadOS 15'te kalan iPad Air 2 ve iPad mini 4) açılmasını engelleyen hata giderildi. Hata 1.0.4 ile gelmişti.
- Düzeltme: kameranın büyük görüntüsü kapatılınca canlı akış arkada açık kalmıyor. Birkaç kez açılıp kapatınca paneldeki resimler gelmeyebiliyordu.

*English:*
- Fix: the error that stopped the panel from opening on iPads and iPhones older than iPadOS / iOS 16.4 (for example iPad Air 2 and iPad mini 4, which stay on iPadOS 15) is fixed. It came with 1.0.4.
- Fix: closing a camera's large view no longer leaves the live stream running in the background. After opening and closing it a few times, pictures in the panel could stop loading.

## 1.0.10 (21 Aralık 2026)
- Destek: cevaplanmış talebe Ayarlar → Destek'ten ek mesaj yazılabilir (talep başına en çok 5); talep yeniden açılır. Cevaplar ve ek mesajlar zaman sırasıyla görünür. Ek mesaja tanı bilgisi eklenmez.
- Destek: bağlantı koparken gönderilen talep aynı metinle yeniden gönderilince sunucuda ikinci talep açılmaz.
- 3D ev (Pro, geliştirmede): görünüm düğmeleri tek menüde; özel günlerde ev kendiliğinden süslenir (yılbaşı, ulusal bayramlar, Sevgililer, Anneler, Babalar Günü, doğum günü); dış kapı her zaman görünür ve düzenleyicide seçilir; sıcaklık/nem haritası; kamera görüş alanları (açı ve mesafe ayarlanır); garaj, akıllı bahçe ve çevre düzenlemesi eşyaları.

*English:*
- Support: you can add a follow-up message to a request that has a reply (Settings → Support; at most 5 per request); the request opens again. Replies and follow-ups are shown in time order. No diagnostic information is added to a follow-up.
- Support: a request sent while the connection drops is not created a second time on the server when you send the same text again.
- 3D home (Pro, in development): view buttons in one menu; on special days the home decorates itself (New Year, national holidays, Valentine's, Mother's and Father's Day, birthdays); the front door always shows and can be chosen in the editor; temperature/humidity map; camera fields of view (angle and range adjustable); garage, smart garden and landscaping items.

## 1.0.9 (16 Aralık 2026)
- Destek penceresinde, "Bu sürümde yenilikler"de ve kullanım kılavuzunda OtonomEv Forum'daki OtonomPanel bölümüne bağlantı. Yalnız tıklayınca açılır; panelden hiçbir bilgi gitmez.
- Kamera: karta dokununca açılan pencerede görüntü artık canlı akıştır (Home Assistant'ın kamera akışı); tam ekran düğmesi ya da görüntüye dokunma kamerayı bütün ekranda açar (Esc, Geri ya da dokunma kapatır). Akış açılamazsa eskisi gibi 10 saniyede bir yenilenen son kare gösterilir.

*English:*
- A link to the OtonomPanel section of the OtonomEv Forum in the Support window, in "What's new" and in the user guide. It opens only when you tap it; nothing is sent from the panel.
- Camera: the window that opens when you tap a camera card now shows the live stream (Home Assistant's camera stream); the full-screen button or tapping the image opens the camera on the whole screen (Esc, Back or a tap closes it). If the stream can't be opened, the last image refreshed every 10 seconds is shown as before.

## 1.0.8 (14 Aralık 2026)
- Önemli düzeltme: aynı cihazın ikinci kartı (ör. gösterge ya da grafik görünümlü kopya) eklenince panel bir sonraki açılışta "Panel kurulamadı: … is an invalid entity ID" diyerek açılmıyordu. Düzeltildi; böyle kaydedilmiş paneller de açılır.
- Ana ekrandaki oda kartlarında hızlı düğmeler: Işıklar, Medya, Perde ve Kapat. Ayarlar → Gelişmiş'ten kapatılabilir.
- Güvenlik sayfası: üstte durum özeti (kilitler, kapı ve pencereler, duman/su, son hareket) ve alarmın altında son 24 saatin olayları (Home Assistant kayıt defterinden; kim yaptığı HA verirse yazılır).
- Düzeltme: ana ekrandan eklenen gösterge, çubuk, grafik ve atık toplama kartı artık ana ekranın sağ sütununda görünür (önceden yalnız oda penceresine giriyordu). Salt okunur uyarısı modu kapatma yolunu söyler.
- Saat ve tarih: Ayarlar → Gelişmiş'ten ya da düzenleme modunda saate dokunarak 24 / 12 saat, saniye ve tarih biçimi seçilir; ekran koruyucu da aynı biçimi kullanır.
- Grafik kartına sensör eklerken sayısal değerli bütün sensörler aramayla seçilebilir; başka birimdeki sensör kendi ölçeğinde çizilir.
- Tasarım düzeltmeleri: telefonda oda karosundaki hızlı düğmeler yalnız simgeyle (yazı kesilmez); Güvenlik sayfasında olaylar cihaz adını tekrar etmez, odayı yazar; su, kapı ve garaj sensörleri kendi simgesiyle; telefonda özet tek satırda kayar, sensör kartları iki sütun.
- 3D ev (Pro, geliştirmede): İngilizce arayüz, ekran kararıp dönünce sahne kendini yeniden kurar, iki tablette aynı anda düzenlemede öbür hal Yedekler'e alınır.

*English:*
- Important fix: after adding a second card for the same device (e.g. a gauge or graph copy), the panel failed to open on the next start with "… is an invalid entity ID". Fixed; panels already saved this way open again.
- Quick buttons on the home screen's room cards: Lights, Media, Blinds and Off. You can turn them off in Settings → Advanced.
- Security page: a status summary at the top (locks, doors and windows, smoke/water, last motion) and the last 24 hours of events under the alarm (from the Home Assistant logbook; who did it is shown when HA provides it).
- Fix: gauge, bar, graph and waste collection cards added from the home screen now appear in the home screen's right column (they used to go only into the room window). The read-only warning tells you how to turn the mode off.
- Clock and date: choose 24- or 12-hour time, seconds and the date format in Settings → Advanced or by tapping the clock in edit mode; the screensaver uses the same format.
- When adding sensors to a graph card, every sensor with a numeric value can be picked with search; a sensor with a different unit is drawn on its own scale.
- Design fixes: on phones the room tile quick buttons show icons only (labels no longer cut off); on the Security page events no longer repeat the device name and show the room; water, door and garage sensors get their own icons; on phones the summary scrolls in one line and sensor cards use two columns.
- 3D home (Pro, in development): English interface, the scene rebuilds itself after the display context is lost, and when two tablets edit at once the other version is kept in Backups.

## 1.0.7 (14 Aralık 2026)
- Sayı gösteren sensörler gösterge, ilerleme çubuğu ya da grafik kartı olabilir; değere göre renk aralıkları (en çok 3) standart kartı da boyar. Ondalık basamak, birim ve 1 saatlik grafik de seçilebilir. Kart ayarları → Görünüm ya da Özel kartlar.
- Grafik kartına aynı birimdeki 4 sensör daha eklenebilir; hepsi tek grafikte ayrı renkle.
- Atık toplama kartı: takvimdeki sıradaki çöp ve geri dönüşüm günü, türüne göre renkli (Özel kartlar).
- Pro: ekran koruyucuda güneşin yeri, gün doğumu ve gün batımı gösterilebilir.
- Pro: sensör penceresindeki grafikte yakınlaştırma ve zamanda ileri geri kaydırma.
- Pro bekleme listesindeysen kodun Ayarlar'da Sürüm satırının altında görünür ve kopyalanabilir.
- Pro: Robot Süpürge bakım listesinde kaç parçanın görüneceğini seçebilirsin (düzenleme modunda); bakımı en yakın parça en üstte.
- İngilizce panelde mutfak zamanlayıcısının hazır süre düğmelerinde 'dk' yerine 'min' yazar.
- Pro: Ekran koruyucu kişiselleştirmede saatin yanındaki yazıların (tarih, hava, not, sayaçlar) boyutu seçilebilir.

*English:*
- Sensors with numeric values can be shown as a gauge, progress bar or graph card; colour ranges by value (up to 3) also tint the standard card. You can also choose decimal places, the unit and a 1-hour graph. Card settings → Appearance, or Special cards.
- You can add up to 4 more sensors with the same unit to a graph card; all are drawn on one graph in separate colours.
- Waste collection card: the next rubbish and recycling day from your calendar, coloured by type (Special cards).
- Pro: the screensaver can show the sun's position, sunrise and sunset.
- Pro: zoom into the graph in the sensor window and move back and forward in time.
- If you're on the Pro waiting list, your code now appears under the Edition row in Settings and can be copied.
- Pro: choose how many parts the Robot Vacuum maintenance list shows (in edit mode); the part due soonest is at the top.
- In the English panel the kitchen timer's quick buttons now say 'min' instead of 'dk'.
- Pro: in screensaver customization you can choose the size of the text next to the clock (date, weather, note, timers).

## 1.0.6 (14 Aralık 2026)
- Düzenleme modunda ana ekrandaki odalar alanına eklenen bir cihaz × ile kaldırılamıyordu; düzeltildi.

*English:*
- In edit mode, a device added to the rooms area on the home screen couldn't be removed with ×; this is fixed.

## 1.0.5 (13 Aralık 2026)
- Ayarlar → Gelişmiş → Destek ve geri bildirim: istersen "Geri bildirim ver" ile üç kısa soruyu cevaplayıp kısa bir not ekleyebilirsin. Tamamen isteğe bağlıdır; yalnız seçtiğin cevaplar, notun, panelin sürümü ve dili OtonomEv'e gider.
- İngilizce arayüzde Türkçe kalan birkaç yazı düzeltildi (otomasyon uyarı mesajı, düzenleme bildirimleri, zamanlayıcı ve robot bakım süreleri).
- Kullanım koşulları güncellendi (2026-12-12.1): sorumluluk bölümüne ürün sorumluluğu ve can/beden zararının saklı olduğu eklendi.

*English:*
- Settings → Advanced → Support and feedback: if you like, tap "Give feedback" to answer three short questions and add a short note. It's entirely optional; only the answers you chose, your note, and the panel's version and language are sent to OtonomEv.
- Fixed a few texts that still appeared in Turkish in the English interface (automation alert message, edit notifications, timer and robot maintenance durations).
- Terms of use updated (2026-12-12.1): the liability section now states that product liability and liability for death or personal injury are not limited.

## 1.0.4 (11 Aralık 2026)
- Panel artık İngilizce de kullanılabilir. Dil Home Assistant'ın dilinden kendiliğinden seçilir: Home Assistant Türkçeyse panel Türkçe, başka bir dildeyse İngilizce açılır. Ayarlar → Gelişmiş → Dil'den Otomatik, Türkçe ya da English seçebilirsin; seçim evdeki bütün tabletlerde geçerli olur.
- Dil seçimin yalnız kendi Home Assistant'ında saklanır, hiçbir yere gönderilmez.
- Hazır otomasyon şablonları panelin diliyle kurulur. Daha önce kurduğun otomasyonlar dil değişince değişmez.
- Panel İngilizceyse kullanım koşulları ve lisans İngilizce çevirisiyle açılır. İki metin farklıysa Türkçe metin esastır; tüketici olarak sahip olduğun haklar saklıdır. Koşulların içeriği değişmedi (2026-12-10.1).

*English:*
- The panel is now available in English. The language follows your Home Assistant language automatically: if Home Assistant is in Turkish, the panel opens in Turkish; for any other language, it opens in English. You can choose Automatic, Türkçe or English in Settings → Advanced → Language; the choice applies to every tablet in the home.
- Your language choice is stored only in your own Home Assistant and isn't sent anywhere.
- Ready-made automation templates are set up in the panel's language. Automations you've already set up don't change when you switch languages.
- When the panel is in English, the terms of use and licence open in English. If the two versions differ, the Turkish text prevails; your mandatory consumer rights are not affected. The content of the terms hasn't changed (2026-12-10.1).

## 1.0.3 (14 Aralık 2026)
- Ayarlar → Gelişmiş → Yedekle ve geri yükle: panelin yerleşimini ve bu tabletin görünüm ayarlarını bir dosyaya indirebilir, sonra geri yükleyebilirsin. Dosya cihazında kalır, hiçbir yere gönderilmez; panel kilidi PIN'i yedeğe girmez. Dosyada odalarının ve cihazlarının adları bulunur; paylaşırken dikkat et.
- Kurulum sihirbazında odası olmayan cihazlara oda seçebilirsin; yalnız paneldeki yeri değişir, Home Assistant'taki ayar aynı kalır.
- Otomasyonlar'da yeni 'Telefona bildirim' hazır şablonları: mutfak zamanlayıcısında telefonda geri sayım, kapı zili çalınca kameralı bildirim, evden çıkınca açık kalanlar. Onayınla Home Assistant'a 'OtonomPanel' adlı bir otomasyon olarak kurulur; istediğin an kaldırabilirsin.
- Bildirimler Home Assistant mobil uygulamasının bildirim yoluyla gider; OtonomEv'e bir şey gitmez.
- Lisans ve koşullar 2026-12-10.1: hazır otomasyon şablonları maddesi eklendi.

*English:*
- Settings → Advanced → Back up and restore: download the panel layout and this tablet's appearance settings to a file, then restore them later. The file stays on your device and is never sent anywhere. The panel lock PIN isn't included in the backup. The file contains the names of your rooms and devices, so be careful when sharing it.
- In the setup wizard, you can pick a room for devices without one; this only changes where they appear on the panel, and your Home Assistant settings stay the same.
- New 'Phone notifications' templates in Automations: kitchen timer countdown on your phone, doorbell notification with camera, things left on when you leave. With your approval, each is set up in Home Assistant as an automation named 'OtonomPanel'; you can remove it anytime.
- Notifications are sent through the Home Assistant mobile app's notify service. Nothing is sent to OtonomEv.
- License and terms 2026-12-10.1: added a section on built-in automation templates.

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

*English:*
- In edit mode, you can change or hide the page title; the name in the menu stays the same.
- Choose the robot vacuum map size in edit mode: Small, Medium, Large.
- In the Time left card, you can set each timer's name and type (washing machine, dishwasher, dryer, oven…); the type is guessed automatically.
- A running appliance shows a live animation on its card. The animation stops in Performance mode.
- Appliances that report time left in minutes now show in the Time left card too.
- Energy and person cards explain what to do when a Home Assistant setting is missing and open the relevant settings page.
- The administrator note for setting up the kitchen timer for the first time is clearer.
- You can add the same device to more than one room or section. Each copy has its own name and settings, and deleting a copy doesn't affect the original card.
- License and terms 2026-12-08.2: added that when release news is on, the server stores only the total daily request count.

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

*English:*
- Settings → Advanced: Performance mode. When it's on, all animations stop and the panel runs more smoothly on slow tablets.
- Settings → Advanced: Return to start page. When the panel isn't touched, it returns to this device's start page. You can choose the delay or turn it off (default 2 min).
- You can now choose how long the doorbell or sensor window stays on screen in Lite too: from 5 seconds to until closed.
- If weather isn't set up, the card explains how to set it up in Home Assistant and opens the setup page.
- You can delete cards on the Security page; bring them back with '+ Add card'.
- The screensaver's 'Wake on motion' setting no longer resets after you tap Save.
- When you add a card, if the device you're searching for is already on the panel or can't be added, the app tells you why.
- On the robot vacuum page, the Maintenance list sits below the card; no empty space when the map is large.
- On short landscape screens, the footer note now fits fully on screen.
- The Pro waiting list card is easier to read: special launch price for people on the list.
- License and terms 2026-12-08.1: added a paragraph about integrations that provide a device image as a direct web address; panel behavior is unchanged.

## 1.0.0 (9 Aralık 2026)
- OtonomPanel betadan çıktı: Lite 1.0.0. Yeni özellik yok; ad ve sürüm değişti. Bu sürümden itibaren Lite'ta olan bir özellik sonradan ücretli yapılmaz ve Pro'ya taşınmaz.

*English:*
- OtonomPanel is out of beta: Lite 1.0.0. No new features; the name and version changed. From this version on, no Lite feature will later become paid or move to Pro.

## 0.9.11 (Beta, 5 Aralık 2026)
- Pro penceresi daha düzenli: özellik etiketleri her kartta aynı hizadan başlar, tüm özellikler listesinin başlıkları belirgin; bekleme listesindeysen bu açıkça görünür.

*English:*
- Pro window is tidier: feature tags start at the same spot on every card, headings in the full feature list stand out, and you can clearly see if you're on the waiting list.

## 0.9.10 (Beta, 4 Aralık 2026)
- Düzeltme: mutfak zamanlayıcısı bitince uyarı penceresi ve ses bazen çıkmıyordu (Home Assistant zamanlayıcıyı bitişte hemen kapattığında).
- Pro'yu keşfet: önizlemeler daha net ve dokununca ekranın ortasında büyük oynar; yeni başlık "3D ev" (geliştirmede).

*English:*
- Fix: when a kitchen timer finished, the alert window and sound sometimes didn't appear (when Home Assistant turned the timer off right as it finished).
- Explore Pro: previews are sharper and play large in the center of the screen when tapped; new section "3D home" (in development).

## 0.9.9 (Beta, 4 Aralık 2026)
- Pro'yu keşfet: Pro penceresi yenilendi. Üç başlık (Evdeki bütün ekranlar, İletişim, Evinin kendisi), örnek evden kısa sessiz önizlemeler; tam liste "Lite ve Pro'yu karşılaştır" bölümünde.
- Pro henüz satışta değil; Pro özellikleri satış başlayınca açılır.
- Pro: Mutfak zamanlayıcısı bitince panelin açık olduğu cihazın hoparlöründen uyarı sesi çalar; uyarı kapatılınca susar.

*English:*
- Explore Pro: the Pro window has been redesigned. Three sections (Every screen in your home, Communication, Your home itself), short silent previews from a sample home; the full list is under "Compare Lite and Pro".
- Pro isn't on sale yet; Pro features unlock when sales start.
- Pro: when the kitchen timer ends, an alert sound plays from the speaker of the device showing the panel; it stops when you dismiss the alert.

## 0.9.8 (Beta, 4 Aralık 2026)
- Oda penceresinde ışığın kartını yana sürükleyerek parlaklığını ayarlarsın; en sola çekmek ışığı kapatır.
- Oda penceresinde Düzenle ve Kapat simgeye döndü; sıcaklık ve nem daha büyük ve simgeli.
- "Oynatıcıları düzenle" penceresinde oynatıcılara ad verebilirsin; boş bırakırsan Home Assistant'taki ad kullanılır.
- Alarm bileşeninde gösterilecek alarm panelini seçebilirsin. Panele ulaşılamıyorsa evdeki başka bir alarm paneli önerilir.
- Robot süpürge: bakım isteyen parçaların uyarısı Lite'ta da görünür. Bütün parçaların kalan ömrü Pro'daki ayrıntılı bakım panelindedir.
- Pro henüz satışta değil; Pro özellikleri satış başlayınca açılır.
- Pro: Mutfak zamanlayıcısı boştayken 5, 10, 15 dk ve adlı zamanlayıcı düğmeleri daha büyük ve düzenli.

*English:*
- In the room window, drag a light's card sideways to set its brightness; dragging all the way left turns the light off.
- In the room window, Edit and Close are now icons; temperature and humidity are larger and have icons.
- You can name players in the "Edit players" window; leave it blank to use the name from Home Assistant.
- You can choose which alarm panel the alarm widget shows. If the panel can't be reached, another alarm panel in your home is suggested.
- Robot vacuum: alerts for parts that need maintenance now show in Lite too. The remaining life of every part is in the detailed maintenance panel in Pro.
- Pro isn't on sale yet; Pro features unlock when sales start.
- Pro: when the kitchen timer is idle, the 5, 10, 15 min and named timer buttons are larger and better organized.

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

*English:*
- Text is easier to read from a distance on wall tablets: temperature, humidity and device state text is now darker.
- "Add device/card": add custom cards alongside your devices.
- Time left card: timers and when the washing machine or dishwasher will finish; running timers also show on the screensaver.
- When the doorbell or a sensor you choose is triggered, the camera opens in the center of the screen.
- The Security page no longer lists sensors unrelated to security (e.g. an appliance door); you can add them back in edit mode.
- If a camera disconnects, its last image stays with its timestamp; after you enter the correct alarm code, the old error message goes away.
- Pro isn't on sale yet; the Pro features below are built and working in the panel, and unlock when sales start.
- Pro: Kitchen timer. The time is kept in Home Assistant and looks the same on every tablet; when it ends, an alert appears on screen.
- Pro: Robot vacuum maintenance panel (brush, filter, sensor life); lock button and auto-close time in the doorbell window.
- The built-in Media page, charts of 7 days or longer, multiple custom pages, and more than 8 cards are in Pro. No settings are deleted. Once Lite is released, no Lite feature will move to Pro.
- Long room names shrink and wrap to three lines when they don't fit; after closing a window with Esc, focus returns to the button that opened it; the tip on the night screensaver is easier to read.

## 0.9.6 (Beta, 2 Aralık 2026)
- Robot süpürge haritası alana sığar: resmin boş kenarları kırpılır, harita büyük görünür. Köşedeki ↻ düğmesiyle
  döndürülür (90°, 180°, 270° ya da otomatik: dikey harita yatay alanda kendiliğinden döner).
- Uzun oda adları iki satıra sarılır, kesilmez.
- Düzeltme: harita resmi başka bir adresten geliyorsa kırpma yapılmaz, harita eskisi gibi gösterilir.

*English:*
- The robot vacuum map fits its area: empty edges of the image are cropped so the map appears larger. Rotate it with the ↻ button in the corner (90°, 180°, 270°, or automatic: a portrait map rotates itself in a landscape area).
- Long room names wrap to two lines instead of being cut off.
- Fix: if the map image comes from a different address, it isn't cropped and is shown as before.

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

*English:*
- Room cards redesigned (tablet and desktop): icon, room name and light button sit side by side; cards are shorter, so more rooms fit.
- Media: players that still showed "playing" after their track ended (e.g. Alexa) now show as idle.
- Media: in the player list (Edit), you can add or remove a player that has no card on the home screen.
- Media: the player picker on the home screen media card fits on one line.
- The robot vacuum map can be rotated in 90° steps in edit mode.
- On iPad, when the panel is added to the home screen, the top bar starts below the status bar.
- Screensaver: in the two-column layout, your custom text is centered.
- Fix: toggle switch knobs overflowed the switch in some lists.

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

*English:*
- Phone view: on phones the panel opens in a single column that you scroll down; windows fill the screen.
- Open on another device: scan the QR code in Settings with your phone to open the panel there. The QR code uses Home Assistant's local IP address (for devices that can't resolve ".local" names).
- Swipe left or right to switch between pages.
- Display scale: make text and cards bigger or smaller in Settings → Appearance.
- Easier setup: your Home Assistant address fills in automatically, the "Set up panel" button is always visible, and three quick tips appear the first time you open the app.
- Tap targets are bigger; Back and Esc close the open window; if the connection drops, a clear warning appears at the top.
- After an update, a "What's new in this version" list appears at the top of Settings.
- Settings simplified: "Tell me about new versions" moved to Settings → Advanced (works the same).
- Fix: the bottom of cards in the room window is no longer cut off.
- Terms of use updated to version 2026-11-28.1.

## 0.9.3 (Beta, 21 Kasım 2026)
- Canlı hava arka planı yenilendi: yağmur, sağanak, şimşek, kar, karla karışık yağmur, dolu, sis, rüzgâr, bulut ve
  yıldızlı gece artık gerçekçi ve derinlikli. Efekt kartların arkasında kalır, kartları örtmez.

*English:*
- Live weather background redesigned: rain, downpour, lightning, snow, sleet, hail, fog, wind, clouds and starry night now look realistic and have depth. The effect stays behind the cards and never covers them.

## 0.9.2 (Beta, 21 Kasım 2026)
- Kurulum sihirbazının son adımı panelin tablette ya da başka bir tarayıcıda açılacağı adresi gösterir.

*English:*
- The last step of the setup wizard shows the address for opening the panel on a tablet or in another browser.

## 0.9.1 (Beta, 21 Kasım 2026)
- Düzeltme: panel kenar çubuğundan açıldığında "Home Assistant ile giriş yap" artık "Invalid redirect URI" vermiyor.
  Giriş sayfası tam pencerede açılır, girişten sonra kenar çubuğundaki panele geri dönülür.

*English:*
- Fix: opening the panel from the sidebar no longer causes "Invalid redirect URI" on "Sign in with Home Assistant". The sign-in page opens in a full window, and you return to the sidebar panel after signing in.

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

*English:*
- Self-configuring tablet panel: the setup assistant scans your home, places devices in rooms and updates the panel when new devices appear.
- Home screen (rooms, summary, media, weather, alarm), template pages (Robot Vacuum, Media, Security), custom pages, edit mode and card settings; details windows for every device type.
- Home Assistant's own sign-in: the tablet signs in once with a separate user; the app carries sign-in requests through a narrow relay on the local network.
- Lite is free with no time limit. Pro is coming soon: once sales start, it will be unlocked with a license (per home, verified offline); on that day, everyone using Lite can try Pro free for 14 days.
- Support and report a problem: your message and diagnostic info with no personal data are sent only when you tap "Send".
- Optional "Tell me about new versions" (off by default).
- The panel loads nothing from the internet; settings are stored in Home Assistant and all tablets stay in sync.
- Tablet logs are in the app's Log tab.
