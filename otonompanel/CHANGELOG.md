# Değişiklikler / Changelog

## 1.0.15 (25 Aralık 2026)
### Düzeltme
- **"← Ayarlar" düğmesi.** Ayarlar'dan açılan pencerede birkaç saniyeden uzun kalınca bu düğme ve tabletin Geri tuşu çalışmıyordu. Düzeldi.
- **Bağlantı yokken eklenen cihaz.** Tablet uykudayken ya da Home Assistant yeniden başlarken eklenen cihaz, sayfa yenilenmeden panele gelmiyordu. Düzeldi.
- **Kaybolan basışlar.** Düğmeye bastığın anda evden yeni bilgi gelirse basışın kaybolabiliyordu; artık kaybolmaz. Klima penceresinde art arda "−" ve "+"ya basınca hepsi sayılır. Medya sayfasında ses sürgüsü sürüklerken elinden kaçmaz, medya kartında açtığın kaynak listesi kendiliğinden kapanmaz.
- **Harfli alarm kodu.** Kodunu yazarken alarmın durumu değişirse yazdıkların silinmez.
- **Bilgisayarda sahneler.** Oda penceresinde odanın bütün sahneleri görünür; fareyle sağda kalanlara ulaşılamıyordu.
- **Ekran tasarımı (Pro).** Kendi tasarımını gösteren cihazda ev notu, dil ve panel otomasyonları, aynı anda başka cihazda değiştirilirse eski hâline dönebiliyordu. Düzeldi. "Kurulumu yeniden başlat" artık yalnız o cihazın tasarımını değiştirir; yedek penceresi hangi tasarımın yedeklendiğini söyler.
- **Sesli duyuru (Pro).** Duyuru okunurken bu cihazda çalan müzik kısılır, bitince eski hâline döner.
- **Müzik seç (Pro).** Hoparlörler tam adıyla görünür. Music Assistant'ta çalacak yeri değiştirince araman yerinde kalır. Aynı adlı iki tablet birbirine karışmaz.
- **Bu cihaz hoparlör olsun (Pro).** Ekran kapanıp açılınca, tarayıcı izin veriyorsa ses dokunmadan sürer.
- **Hata kodları.** Bir sorunda kodun yanındaki "Ayrıntı", o kodun sitemizdeki anlatımını açar. Sayfa yalnız sen dokununca açılır.

*English:*

### Fixed
- **"← Settings" button.** After a few seconds in a window opened from Settings, this button and the tablet's Back button stopped working. Fixed.
- **Devices added while disconnected.** A device added while the tablet was asleep or Home Assistant was restarting didn't appear until the page was reloaded. Fixed.
- **Lost presses.** If new information arrived from your home just as you pressed a button, the press could get lost. That no longer happens. Pressing "−" and "+" repeatedly in the climate window counts every press. On the Media page the volume slider no longer slips away while you drag it, and the source list you open on a media card no longer closes by itself.
- **Alarm codes with letters.** If the alarm's state changes while you type your code, what you typed is no longer cleared.
- **Scenes on a computer.** The room window shows all of the room's scenes. With a mouse, the ones on the right could not be reached.
- **Screen design (Pro).** On a device showing its own design, the home note, language and panel automations could revert if another device changed them at the same time. Fixed. "Restart setup" now changes only that device's design, and the backup window tells you which design it covers.
- **Voice announcements (Pro).** Music playing on this device gets quieter while an announcement is read, then returns to its volume.
- **Choose music (Pro).** Speakers appear with their full name. In Music Assistant, your search stays in place when you change where to play. Two tablets with the same name are no longer mixed up.
- **Use this device as a speaker (Pro).** After the screen turns off and on, sound continues without a tap if the browser allows it.
- **Error codes.** When something goes wrong, "Details" next to the code opens its explanation on our website. The page opens only when you tap it.

*Deutsch:*

### Behoben
- **Taste „← Zurück“.** Nach einigen Sekunden in einem aus den Einstellungen geöffneten Fenster reagierten diese Taste und die Zurück-Taste des Tablets nicht mehr. Behoben.
- **Geräte, die ohne Verbindung hinzukamen.** Ein Gerät, das hinzugefügt wurde, während das Tablet schlief oder Home Assistant neu startete, erschien erst nach dem Neuladen der Seite. Behoben.
- **Verlorene Tastendrücke.** Kam genau beim Drücken einer Schaltfläche eine neue Meldung aus deinem Zuhause, konnte der Druck verloren gehen. Das passiert nicht mehr. Mehrfaches Drücken von „−“ und „+“ im Klimafenster zählt jedes Mal. Auf der Medienseite springt der Lautstärkeregler beim Ziehen nicht mehr weg, und die geöffnete Quellenliste einer Medienkarte schließt sich nicht mehr von selbst.
- **Alarmcode mit Buchstaben.** Ändert sich der Alarmzustand, während du deinen Code eingibst, bleibt die Eingabe erhalten.
- **Szenen am Computer.** Das Raumfenster zeigt alle Szenen des Raums. Mit der Maus waren die rechts außen nicht erreichbar.
- **Bildschirm-Design (Pro).** Auf einem Gerät mit eigenem Design konnten Hausnotiz, Sprache und Panel-Automationen zurückspringen, wenn ein anderes Gerät sie gleichzeitig änderte. Behoben. „Einrichtung neu starten“ ändert jetzt nur das Design dieses Geräts, und das Backup-Fenster zeigt, für welches Design es gilt.
- **Sprachdurchsagen (Pro).** Musik auf diesem Gerät wird leiser, während eine Durchsage vorgelesen wird, und danach wieder lauter.
- **Musik wählen (Pro).** Lautsprecher erscheinen mit vollem Namen. In Music Assistant bleibt deine Suche erhalten, wenn du den Wiedergabeort wechselst. Zwei Tablets mit demselben Namen werden nicht mehr verwechselt.
- **Dieses Gerät als Lautsprecher (Pro).** Nach dem Aus- und Einschalten des Bildschirms läuft der Ton ohne Antippen weiter, wenn der Browser es erlaubt.
- **Fehlercodes.** Bei einem Problem öffnet „Details“ neben dem Code die Erklärung auf unserer Website. Die Seite öffnet sich nur, wenn du sie antippst.

## 1.0.14 (23 Aralık 2026)
### Yeni
- Pro özellikleri bugün yalnız Pro lisansı olan evlerde çalışır; Pro henüz satışta değil.
- **Erişim profilleri (Pro).** Misafirin ya da yardımcın QR kodu okutur, yalnız seçtiğin cihazları görür. Gün, saat, bitiş tarihi ve PIN koyabilirsin. Yalnız ev ağında çalışır.
- **Bu cihaz hoparlör olsun (Pro).** Panelin açık olduğu tablet, telefon ya da bilgisayar, evindeki Music Assistant'ın hoparlörü olur. Kablolu ya da Bluetooth hoparlör bağlıysa ses ondan çıkar.
- **Sesli duyuru (Pro).** Bir ekrandan yazdığın ya da seçtiğin cümle, evdeki, panelin açık olduğu öbür ekranlarda görünür ve okunur.
- **Ekran tasarımı (Pro).** Her cihaz ayrı bir ekran gösterebilir: tablette başka, masaüstünde başka ana sayfa. Ayarlar → Ev ve odalar → "Ekran tasarımı"ndan yeni tasarım açılır ya da hazır olan seçilir. Seçim yapmayan cihazlar ortak tasarımda kalır.
- **Müzik seç (Pro).** Radyo, çalma listesi, albüm ve şarkıyı panelde ara, uyumlu bir hoparlörde ya da bu cihazda çal. Music Assistant, Spotify, Sonos gibi Home Assistant'a eklediğin sistemlerle çalışır; arama, sistemin desteklediği yerde vardır. "Müzik" kartı kurulumu adım adım gösterir.
- **3D ev (Pro)** artık "geliştirmede" değil.
- **Kullanım koşulları yenilendi** (sürüm 2026-12-24.2): Ayarlar → Sürüm ve destek → Kullanım koşulları ve lisans.

### Düzeltme
- **Donmuş kamera görüntüsü.** Kameradan yeni kare gelmiyorsa kartta artık "Son görüntü" ve saati yazar; eski kare güncel sanılmaz.
- **iPad ve iPhone'da kamera.** Kamera penceresini gün içinde defalarca açıp kapatmak paneli yavaşlatmaz.
- **Kapak resmi.** Home Assistant'ın getiremediği kapak resminin yerinde yırtık resim değil simge durur.
- **iPad'den destek.** Panelde hata kaydı olan iPad'den de destek isteği tanı bilgisiyle gönderilebilir.
- **Garaj kapısı.** Home Assistant'ta sınıfı "panjur" görünen garaj kapısı ve bahçe kapısı da adından tanınır: açmak ikinci dokunuş ister, "Perdeleri aç"a kendiliğinden girmez.
- **Mutfak zamanlayıcısı (Pro).** Bir ekranda "Tamam" deyince uyarı öbür ekranlarda da kapanır.
- **Ayarlar'a geri dönüş.** Ayarlar'dan açılan pencerelerde "← Ayarlar" düğmesi var; kaldığın bölüme döner.

*English:*

### New
- Pro features currently work only in homes with a Pro license; Pro is not on sale yet.
- **Access profiles (Pro).** Your guest or helper scans a QR code and sees only the devices you chose. You can set days, times, an end date and a PIN. Works only on your home network.
- **Use this device as a speaker (Pro).** The tablet, phone or computer showing the panel becomes a speaker of the Music Assistant in your home. If a wired or Bluetooth speaker is connected, the sound comes from it.
- **Voice announcements (Pro).** A sentence you type or choose on one screen appears and is read aloud on the other screens where the panel is open.
- **Screen design (Pro).** Each device can show its own screen: one home page on the tablet, another on the desktop. Create a new design or choose an existing one in Settings → Home and rooms → "Screen design". Devices without a choice keep the shared design.
- **Choose music (Pro).** Search radio, playlists, albums and songs in the panel and play them on a compatible speaker or on this device. Works with systems you add to Home Assistant, such as Music Assistant, Spotify and Sonos; search is available where the system supports it. The "Music" card guides you through setup.
- **3D home (Pro)** is no longer marked "in development".
- **Terms of use updated** (version 2026-12-24.2): Settings → Version and support → Terms of use and license.

### Fixed
- **Frozen camera picture.** If no new frame arrives from the camera, the card now shows "Last image" with its time, so an old frame isn't mistaken for a current one.
- **Cameras on iPad and iPhone.** Opening and closing the camera window many times a day no longer slows down the panel.
- **Cover art.** When Home Assistant can't fetch the cover art, an icon is shown instead of a broken picture.
- **Support from an iPad.** An iPad with error entries can now send a support request with diagnostics too.
- **Garage door.** A garage door or gate that Home Assistant lists as a "shutter" is now recognized by its name: opening it asks for a second tap, and "Open covers" leaves it out by default.
- **Kitchen timer (Pro).** Pressing "OK" on one screen also closes the alert on the others.
- **Back to Settings.** Windows opened from Settings now have a "← Settings" button that returns to the section you were in.

*Deutsch:*

### Neu
- Pro-Funktionen laufen derzeit nur in Haushalten mit Pro-Lizenz; Pro ist noch nicht erhältlich.
- **Zugangsprofile (Pro).** Dein Gast oder deine Hilfe scannt einen QR-Code und sieht nur die Geräte, die du ausgewählt hast. Du kannst Tage, Uhrzeiten, ein Enddatum und eine PIN festlegen. Funktioniert nur im Heimnetz.
- **Dieses Gerät als Lautsprecher (Pro).** Das Tablet, Telefon oder der Computer mit dem Panel wird zum Lautsprecher von Music Assistant in deinem Zuhause. Ist ein Kabel- oder Bluetooth-Lautsprecher verbunden, kommt der Ton von dort.
- **Sprachdurchsagen (Pro).** Ein Satz, den du auf einem Bildschirm schreibst oder auswählst, erscheint auf den anderen Bildschirmen, auf denen das Panel geöffnet ist, und wird vorgelesen.
- **Bildschirm-Design (Pro).** Jedes Gerät kann einen eigenen Bildschirm zeigen: eine Startseite auf dem Tablet, eine andere am Desktop. Unter Einstellungen → Zuhause und Räume → „Bildschirm-Design“ legst du ein neues Design an oder wählst ein vorhandenes. Geräte ohne eigene Wahl behalten das gemeinsame Design.
- **Musik wählen (Pro).** Suche Radio, Playlists, Alben und Titel im Panel und spiele sie auf einem kompatiblen Lautsprecher oder diesem Gerät ab. Funktioniert mit Systemen, die du zu Home Assistant hinzufügst, etwa Music Assistant, Spotify und Sonos; die Suche gibt es, wo das System sie unterstützt. Die Karte „Musik“ führt durch die Einrichtung.
- **3D-Zuhause (Pro)** ist nicht mehr als „in Entwicklung“ gekennzeichnet.
- **Nutzungsbedingungen aktualisiert** (Version 2026-12-24.2): Einstellungen → Version und Support → Nutzungsbedingungen und Lizenz.

### Behoben
- **Eingefrorenes Kamerabild.** Kommt kein neues Bild von der Kamera, zeigt die Karte jetzt „Letztes Bild“ mit der Uhrzeit; ein altes Bild wird nicht mehr für ein aktuelles gehalten.
- **Kameras auf iPad und iPhone.** Das Kamerafenster lässt sich am Tag beliebig oft öffnen und schließen, ohne dass das Panel langsamer wird.
- **Coverbild.** Kann Home Assistant das Coverbild nicht laden, steht dort ein Symbol statt eines kaputten Bildes.
- **Support vom iPad.** Auch ein iPad mit Fehlereinträgen kann jetzt eine Supportanfrage mit Diagnosedaten senden.
- **Garagentor.** Ein Garagen- oder Hoftor, das Home Assistant als „Rollladen“ führt, wird jetzt am Namen erkannt: Öffnen braucht ein zweites Tippen, und „Rollos öffnen“ lässt es standardmäßig aus.
- **Küchentimer (Pro).** Tippst du auf einem Bildschirm auf „OK“, schließt sich der Hinweis auch auf den anderen.
- **Zurück zu den Einstellungen.** Fenster aus den Einstellungen haben jetzt eine „← Zurück“-Taste, die zum vorherigen Bereich führt.

## 1.0.13 (23 Aralık 2026)
### Güvenlik
- **Duman, gaz, karbonmonoksit ve su kaçağı uyarısı Lite'ta.** Bu sensörlerden biri tetiklenince ekranda büyük bir uyarı kendiliğinden açılır; ekran koruyucu açıksa ekran da uyanır. Panelin uyarısı, dedektörün kendi alarmının yerini tutmaz.
- **"Tüm prizleri kapat" artık önce listeyi gösterir.** Buzdolabı, modem ve tıbbi cihaz gibi prizler kendiliğinden seçilmez. Bu düğmeyi daha önce eklediysen düzenleyip listesine bir bak.
- **Yanlış dokunuş koruması.** Garajı, kapıyı, bahçe kapısını ve vanayı açmak, kapı zili penceresinden kapıyı açmak (Pro) ve kod istemeyen alarmı kapatmak ikinci bir dokunuş ister. Garajı, kapıyı ve vanayı kapatmak ya da durdurmak tek dokunuş kalır.
- **Uyarılar.** Duman, gaz, su ve çalan alarm oda kartında en önde yazılır; Güvenlik kartı Home Assistant'ın bildirdiği açık kilitleri, uyarıları ve yanıt vermeyen sensörleri evin tamamı için gösterir.
- **Alarm ve kapı zili.** Alarm kodu, seçtiğin işle birlikte bir kez sorulur; yanlış kod panelde yazar. Kapı zili penceresinde kamera canlı görünür ve tam ekran açılır.
- **Ekran koruyucu.** Alarm kuruluyken eve girince ekran uyanır, kod tuşları açık gelir.
- **Panel kilidi.** PIN, düzenlemeye açılan her yolda sorulur; 5 yanlış denemeden sonra bekletir.

### Yeni
- **Ana sayfayı istediğin gibi diz.** Odalar dahil her bölümü sola, sağa, üste ya da alta taşıyabilirsin. Düzenle'ye (kalem), sonra Yerleşim'e bas: hazır yerleşimlerden birini seç ya da bölümü tutup istediğin yere sürükle. Küçük tablet, geniş ekran ve telefon için ayrı yerleşim kurabilirsin.
- **Odanın sahneleri oda penceresinde.** Home Assistant'ta bir odaya bağlı sahneler o odanın penceresinde, kartların üstünde tek satırda durur: dokununca çalışır, sığmayanlar yana kayar. Oda adı yinelenmez: "Salon Okuma" orada "Okuma" yazar. İstemediğin odada oda ayarlarından kapatırsın.
- **Çamaşır ve bulaşık makinen panelde.** Home Assistant'ın durumunu bildirdiği çamaşır, bulaşık, kurutma makinesi ve fırın artık kendiliğinden tek kart alır: ne yaptığını ve ne kadar kaldığını yazar; işi bitince odanın karosunda da görünür. Karta dokununca programı, kapıyı ve varsa uyarıları (ör. tuz azaldı) okursun. Panel makineyi başlatmaz ve durdurmaz, yalnız gösterir. Kurulu ekrana "Yeni" etiketiyle gelir; istemezsen kaldırırsın.
- **Kapı en son ne zaman açıldı?** Kapı, pencere ya da duman sensörünün kartına dokun: son olayları saatiyle yazar; hareket sensöründe son hareketin saati yazar. Kilit ve garajda "…" düğmesindedir; Home Assistant biliyorsa kimin yaptığını da söyler.
- **Tableti şifre yazmadan bağla.** Yeni tablette QR kodu okut, panelinde “Bağla”ya dokun: panel tablette şifre sormadan açılır. Tablet için Home Assistant'ta ayrı bir kullanıcı açılır; yönetici değildir ve yalnız ev ağından girer. Kamerası olmayan tablette kod yerine ekranda çıkan sayıyı yazarsın.
- **Yeni cihazı QR ile bağlarken iki ekranda aynı sayı yazar.** “Bağla”ya basmadan önce karşılaştır: önündeki cihazı bağladığından emin olursun.
- **Bağlı cihazlar.** Ayarlar → Erişim ve kilit → Cihazlar: paneli açan telefon, tablet ve bilgisayarları gör, adını değiştir, yenile ya da oturumunu kapat (telefonda bir sonraki açılışta uygulanır). Duvar ekranı olarak işaretlediğin tabletin bağlı olup olmadığı da görünür. Her cihaz ilk açılışta listede göründüğünü söyler.
- **Almanca arayüz.** Home Assistant'ın dili Almancaysa panel Almanca açılır; Ayarlar → Genel → Dil'den de seçilir.
- **Takvim ve yapılacaklar kartı.** Önümüzdeki 7 günün etkinlikleri ve açık maddeler ana ekranda; madde karttan tamamlanır. Kart ekle'den eklenir.
- **Ayarlar yeniden düzenlendi.** Altı bölüm ve üstte arama var: "kasıyor", "şifre", "büyüt" yazman yeter. "Kaydet" yalnız bir şeyi değiştirince çıkar; salt okunur mod tek dokunuşla kapanır.
- **Kamera.** Kamera ayrıntısı ve kapı zili penceresi canlı video gösterir, sesi bir dokunuşla açılır. Kameraya dokununca pencere hemen büyük açılır: canlı görüntü gelene kadar son görüntü durur.
- **Önceki düzenler.** Panel, düzenini değiştirmeden önce eski hâlini kendiliğinden saklar; kartların kaybolursa Ayarlar → Genel → Yedekle ve geri yükle'den iki dokunuşla dönersin.
- **Panel nedenini söyler.** Bir şey çalışmayınca panel çoğu zaman nedenini ve ne yapacağını yazar: Destek penceresinde kendini denetler, bağlantı kopunca "Neden?" düğmesi çıkar; Home Assistant kapalıysa giriş ekranı bunu yazar ve açılınca devam eder. Dokunduğun ışık ya da priz yanıt vermezse adını yazar.

### Kartlar ve düzenleme
- **Düzenleme.** Ayarlardan kaydetmeden çıkarken panel sorar; sayfa, oda ve kural silmek ikinci bir dokunuş ister. Tabletteki hesap yönetici değilse düzenleme açılmaz: kaleme basınca çıkan QR kodla telefonunda düzenlersin, tablet kendiliğinden güncellenir.
- **Kart ekleme.** Pencere açık kalır, cihazları arka arkaya eklersin; yeni oda açınca da kendiliğinden gelir.
- **Vazgeç ve onay.** Düzenlemedeki "Vazgeç", yaptığın değişiklikleri tek seferde geri alır. Kart ayarındaki "Dokununca onay iste" ile dondurucunun prizi gibi cihazlar ancak ikinci dokunuşta açılıp kapanır.
- **Kartlar cihazını izler.** Home Assistant'ta bir cihazın kimliği değişse de bozulan cihazı yenisiyle değiştirsen de kart yerini, adını ve ayarlarını korur (kart ayarlarında yeni: "Cihazı değiştir").
- **Oda ışıkları.** Oda karosundaki ampulle kapattığın ışıklar, bir dakika içinde yeniden dokununca olduğu gibi geri gelir: az önce yananlar yanar.
- **Makineler.** Kalan süre kartındaki bulaşık makinesi, çamaşır makinesi, kurutma makinesi ve fırın yeniden çizildi; süre bir saati aşınca çizim yazının üstüne binmez.
- **Yeni kartlar çıkabilir.** Panelin bugüne kadar gizlediği bazı cihazlar (projektörlü kameralar, çok parçalı cihazların duman, gaz, karbonmonoksit ve su kaçağı sensörleri, hoparlörünün adı odanın adıyla aynı olan odalardaki cihazlar) güncellemeden sonra "yeni" etiketiyle eklenir; istemediğini kaldırırsın.

### Cihazlar ve kameralar
- **Daha çok kamerada canlı video.** WebRTC ile açılmayan kameralarda (ör. H.265) panel artık Home Assistant'ın kendi yayınını gösterir (tarayıcın o biçimi oynatabiliyorsa): görüntü akıcıdır, sesi de bir dokunuşla açılır. Bu yayın birkaç saniye geriden gelir; başlaması yaklaşık 20 saniye sürebilir, o ana kadar resim görünür.
- **Kamera oda penceresinde daha büyük.** Kamera kartı artık iki sütun kaplar. Eski boyutu için kart ayarlarında Kart boyutu'nu Küçük yap.
- **Adı verilmemiş cihazlar okunur adla.** Yeni kurulan Home Assistant'ta bir cihazın adı "0x00158d0001a2b3c4" gibi bir kimlik olabilir. Panel artık onun yerine ne olduğunu yazar: "Kapı sensörü", "Hareket sensörü"; Shelly gibi cihazlarda model adını. Home Assistant'ta ya da panelde ad verdiğinde o görünür.
- **Işık ve klima penceresi daha açık.** Işık penceresinde yalnız lambanın o an kullandığı ayar seçili görünür (renk ya da beyazın sıcaklığı), düğme "Işığı kapat" der. Klima penceresindeki küçük grafik en düşük ve en yüksek dereceyi de yazar.
- **Seçenekler ve durumlar kendi dilinde.** Süpürgenin paspas ayarı, klimanın profili, makinenin aşaması gibi seçenekler bazen İngilizce kodla ("wind_free") görünüyordu. Panel artık Home Assistant'ın kendi çevirisini yazar; çevirisi olmayan kodu da okunur hâle getirir.
- **Kalan süre kartında makinenin adı.** Kart "Bulaşık makinesi Program bitiş zamanı" yerine "Bulaşık makinesi" yazar. Başlama zamanı artık bitiş gibi geri saymaz; hem bitiş saati hem kalan süresi olan makine bir kez görünür.
- **Telefonda büyük yazı.** Telefonunun yazı boyutu büyükse pencerelerdeki düğmeler ekranın dışına taşmaz. Güvenlik sayfasının durumları satır satır sığar, hiçbiri yana kaydırılınca görünmez.
- **Buzdolabı prizi ve kapı anahtarında ikinci dokunuş.** Adından buzdolabı, modem ya da sunucu beslediği anlaşılan priz ile kapı açtığı anlaşılan anahtar ("Apartman kapısı", "Garaj kapısı"), kartında ancak ikinci dokunuşta çalışır; kapıyı açan hızlı işlem de sorar. Otomasyonlar yine çalıştırabilir. İstemezsen kart ayarında "Dokununca onay iste"yi kapat.
- **Aynı kamera bir kez.** İki yayını olan kamera (HD ve SD) tek kart olur; iki mercekli kamerada ve kayıt cihazında her görüntünün kendi kartı vardır. Robot süpürgenin haritası Güvenlik sayfasında kamera diye çıkmaz.

### Hız, uyum ve kurulum
- **Hız ve bağlantı.** Panel ikinci açılıştan sonra çok daha çabuk gelir (ölçümümüzde yaklaşık üç kat). Sessizce kopan bağlantı fark edilir ve yeniden kurulur; bağlantı yokken yaptığın düzenleme bağlantı gelince kaydedilir.
- **Home Assistant 2026 ile uyum.** Çok kanallı anahtar ve prizler kendi odasında ve cihazının adıyla görünür; cam kırılma sensörleri desteklenir. Betik yetki yüzünden çalışmazsa panel nedenini söyler. Yalnız ev ağından girebilen hesap eve dönünce kendiliğinden bağlanır.
- **Kurulum.** Yanlış adres ve yönetici olmayan hesap artık anlatılıyor; giriş hataları panelin dilinde. Tableti tabletin kendisinden kuruyorsan panelin adresi dokunulur bağlantıdır; ekranı kendiliğinden kapanan tablet için ne yapacağın Ayarlar → Ekran ve ses'te yazar.
- **Telefon ve dikey tablet.** Düzenleme çubuğu, oda penceresi, kart ekleme listesi ve kurulum ekranı küçük ekrana göre düzenlendi. Aynı adlı sensörler listede odasıyla yazılır.
- **Küçük duvar ekranı.** 7-9 inç tablet ve Raspberry Pi'nin 7 inç ekranı yatay dururken artık telefon sayılmaz: ekran koruyucu ve tam ekran düğmesi orada da var. Alçak ekranda alarm kodu ve PIN tuşlarının hepsi kaydırmadan görünür.
- **Klavye, kumanda ve ekran okuyucu.** Kartlar ve pencereler tuşlarla kullanılır, ekran okuyucu adlarını okur; yazılar bütün temalarda daha okunaklı.
- **Dokunuşlar.** Dokunduğun kart hemen karşılık verir, yeni durum Home Assistant bildirince yazılır; klimada art arda dokunuşların hepsi sayılır; sayfayı kaydırırken sürgüler değişmez. Listede tamamladığın madde yerinde durur; karttan yanlışlıkla tamamladığını geri alırsın.

### Düzeltilenler
- **Hava grafiği günlerle hizalı.** Geniş hava kartında 5 günlük grafik ortada küçük kalıyor, noktaları günlerin altına gelmiyordu. Artık kartın bütün genişliğini kullanır; dereceleri de daha büyük yazar.
- **Home Assistant girişleri engellediyse panel söyler.** Home Assistant'ta başarısız giriş sınırı koyduysan (login_attempts_threshold) ve sınır dolarsa bütün tabletlerin girişi durur. Panel artık bunun nedenini ve çözümünü yazar (OP-112, OP-113).
- **Oda sıcaklığı doğru ölçüden.** Birden çok sıcaklık bildiren cihazda (hava istasyonu, hava kalitesi ölçer, radyatör vanası) panel bazen çiy noktasını ya da hedef sıcaklığı yazıyordu; artık ortamın sıcaklığını yazar. Buzdolabının derecesi de mutfağın sıcaklığı sayılmaz. Kurulu ekranda kart yerinde kalır, ölçüsü düzelir.
- **Yeniden başlatmada yanlış kilit uyarısı.** Home Assistant yeniden başlayınca zaten açık olan kilit "yeni açıldı" sayılmaz; gece kendiliğinden kamera açılmaz.
- **Işıklı vantilatör.** Lambası olan vantilatörün fanı da artık kendi kartıyla görünür; önceden yalnız lambası görünüyordu.
- **Robot süpürge.** Paspas kurutma sayacı artık "bakım zamanı" uyarısı vermez.
- **Destek.** Mesajındaki "Kopyala" düğmesi artık evdeki http adresinde de çalışır; bir talebi silmek ikinci dokunuş ister.
- **Önceki düzenin saklanır.** Home Assistant'ı sıfırdan kurduysan tabletin bildiği son düzen, Yedekle ve geri yükle'deki "Önceki düzenler"de durur.

### Pro
- **Pro: Mutfak zamanlayıcısı**, panel açıkken kurduğun ekranda sen kapatana kadar, en çok bir dakika çalar.
- Pro: oda sıcaklık ve nem geçmişi 30 gün ve 1 yılı da gösterir. 3D ev (geliştirmede): plan kaydı ve yedekler sağlamlaştı, robot süpürge haritasından oda çıkarma koyu ve döndürülmüş haritalarda da çalışır.

### Koşullar
- **Kullanım koşulları yenilendi** (sürüm 2026-12-23.2): Ayarlar → Sürüm ve destek → Kullanım koşulları ve lisans.

*English:*

### Safety
- **Smoke, gas, carbon monoxide, and water leak alerts in Lite.** When one of these sensors triggers, a large alert opens by itself, and the screen wakes up if the screensaver is on. The panel's alert does not replace the detector's own alarm.
- **"Turn off all plugs" now shows the list first.** Plugs such as the fridge, the modem, and medical devices are not selected by default. If you added this button before, edit it and check its list.
- **Protection against accidental taps.** Opening a garage, door, gate or valve, unlocking the door from the doorbell window (Pro) and disarming an alarm that needs no code now ask for a second tap. Closing and stopping still take one tap.
- **Alerts.** Smoke, gas, water and a ringing alarm come first on the room card; the Security card shows open locks, warnings and sensors that don't respond, as reported by Home Assistant for the whole home.
- **Alarm and doorbell.** The alarm code is asked once, together with the action you chose, and the panel tells you if it was wrong. The doorbell window shows the camera live and in full screen.
- **Screensaver.** When you come home while the alarm is armed, the screen wakes up with the keypad ready.
- **Panel lock.** Every way into editing asks for the PIN; after 5 wrong tries you have to wait.

### New
- **Arrange the home page your way.** Move any section, rooms included, to the left, right, top or bottom. Tap Edit (the pencil), then Layout: pick a ready-made layout, or hold a section and drag it where you want. You can set up a separate layout for small tablets, wide screens and phones.
- **A room's scenes in the room window.** Scenes assigned to a room in Home Assistant appear in one row above the cards in that room's window: tap one to run it, swipe sideways to see the rest. The room name isn't repeated: "Living Room Reading" is shown as "Reading". You can turn the row off for a room in its room settings.
- **Your washer and dishwasher on the panel.** Washing machines, dishwashers, dryers and ovens whose status Home Assistant reports now get one card automatically: it shows what the appliance is doing and how much time is left, and the room tile tells you when it's done. Tap the card to see the program, the door and any alerts (such as low salt). The panel doesn't start or stop appliances, it only shows them. On screens you've already set up, the card arrives marked "New"; remove it if you don't want it.
- **When was the door last opened?** Tap the card of a door, window or smoke sensor to see its recent events with the time; a motion sensor shows when it last detected motion. For locks and garage doors, use the "…" button; it also says who did it, if Home Assistant knows.
- **Connect a tablet without a password.** Scan the QR code with the new tablet and tap “Connect” on your panel: the panel opens on the tablet without asking for a password. A separate Home Assistant user is created for the tablet; it is not an administrator and can only sign in from your home network. If the tablet has no camera, you enter the number it shows instead.
- **When you connect a new device with the QR code, both screens show the same number.** Compare them before you tap “Connect”, so you know you're connecting the device in front of you.
- **Connected devices.** Settings → Access and lock → Devices: see the phones, tablets and computers that open the panel, rename them, reload them or sign them out (on phones this happens the next time they open the panel). For tablets marked as wall screens you also see whether they are connected. Each device says on first open that it appears in the list.
- **German interface.** The panel opens in German if Home Assistant is set to German; you can also choose it under Settings → General → Language.
- **Calendar and to-do card.** The next 7 days' events and open items on the home screen; tick items off on the card. Add it from Add card.
- **Settings reorganized.** Six sections and a search box: just type "slow", "password" or "bigger". "Save" appears only when you change something; read-only mode turns off with one tap.
- **Camera.** The camera view and the doorbell window show live video, and you turn on the sound with a tap. Tap a camera and the window opens large right away: the last picture stays until the live view arrives.
- **Previous layouts.** The panel saves your layout by itself before changing it; if cards go missing, go back with two taps under Settings → General → Back up and restore.
- **The panel tells you why.** When something doesn't work, the panel usually says why and what to do: it checks itself in the Support window and shows a "Why?" button when the connection drops; if Home Assistant is off, the sign-in screen says so and continues once it's back. If a light or plug you tap doesn't respond, the panel tells you which one.

### Cards and editing
- **Editing.** The panel asks before you leave settings without saving; deleting a page, room or rule takes a second tap. If the tablet's account isn't an administrator, editing doesn't open there: tap the pencil, scan the QR code and edit on your phone; the tablet updates by itself.
- **Adding cards.** The window stays open, so you can add devices one after another; it also opens by itself when you create a room.
- **Cancel and confirm.** "Cancel" in editing undoes your changes in one go. With the new card setting "Ask for confirmation", devices like the freezer's plug switch only on the second tap.
- **Cards follow their device.** A card keeps its place, name and settings when a device's ID changes in Home Assistant or when you swap a broken device for a new one (new in card settings: "Replace device").
- **Room lights.** If you switch off a room with the bulb on its tile and tap it again within a minute, only the lights that were on come back on.
- **Appliances.** The dishwasher, washing machine, dryer and oven on the time-left card have been redrawn; when more than an hour is left, the drawing no longer covers the time.
- **New cards may appear.** Some devices the panel used to hide (cameras with a floodlight, smoke, gas, carbon monoxide, and water leak sensors in devices with several parts, and devices in rooms where the speaker has the same name as the room) are added with a "new" label after the update; remove the ones you don't want.

### Devices and cameras
- **Live video on more cameras.** For cameras that can't use WebRTC (such as H.265), the panel now shows Home Assistant's own stream, if your browser can play that format: the video is smooth and you can turn on the sound with a tap. This stream runs a few seconds behind; it can take about 20 seconds to start, and you see the picture until then.
- **Larger camera in the room window.** The camera card now spans two columns. For the previous size, set Card size to Small in the card settings.
- **Readable names for unnamed devices.** In a new Home Assistant, a device may be called something like "0x00158d0001a2b3c4". The panel now shows what it is instead: "Door sensor", "Motion sensor", or the model name for devices like Shelly. Once you name it in Home Assistant or in the panel, that name is shown.
- **Clearer light and climate windows.** The light window highlights only the setting the lamp is using right now (color or white temperature). The small chart in the climate window also shows the lowest and highest temperature.
- **Options and states in your language.** Options such as a vacuum's mop setting, an air conditioner's preset or an appliance's phase sometimes appeared as codes ("wind_free"). The panel now uses Home Assistant's own translation, and makes codes without a translation readable.
- **The appliance's name on the Time left card.** The card shows "Dishwasher" instead of "Dishwasher Program finish time". A start time no longer counts down as if it were the finish, and an appliance with both a finish time and a remaining time appears only once.
- **Large text on phones.** If your phone uses a large text size, buttons in windows no longer run off the screen. On the Security page all statuses are visible without swiping.
- **A second tap for fridge plugs and door switches.** A plug whose name says it powers a fridge, router or server, and a switch whose name says it opens a door ("Front gate", "Garage door"), works from its card only on the second tap; a quick action that opens the door asks too. Automations can still use it. If you don't want this, turn off "Ask for confirmation" in the card settings.
- **Each camera once.** A camera with two streams (HD and SD) gets one card; on dual-lens cameras and recorders, every view has its own card. A robot vacuum's map no longer shows up as a camera on the Security page.

### Speed, compatibility and setup
- **Speed and connection.** From the second time on, the panel opens much faster (about three times in our measurement). A silently dropped connection is noticed and restored; edits made while offline are saved once the connection is back.
- **Home Assistant 2026 compatibility.** Multi-channel switches and outlets stay in their room and show their device name; glass break sensors are supported. If a script can't run because of permissions, the panel tells you why. Accounts limited to local access reconnect by themselves when you're back home.
- **Setup.** The panel now explains what to do if the address is wrong or the account isn't an administrator; sign-in errors appear in the panel's language. If you set up the tablet on the tablet itself, the panel address is a link you can tap; what to do about a tablet screen that turns off by itself is under Settings → Screen and sound.
- **Phone and portrait tablet.** The edit bar, room window, add-card list and setup screens were rearranged for small screens. Sensors with the same name are listed with their room.
- **Small wall screens.** 7-9 inch tablets and the Raspberry Pi 7-inch display in landscape no longer count as phones: the screensaver and the full-screen button are there too. On low screens, all alarm code and PIN keys are visible without scrolling.
- **Keyboard, remote and screen reader.** Cards and windows work with keys and have names for screen readers; text is easier to read in every theme.
- **Taps.** The card you tap responds right away and shows the new state when Home Assistant reports it; every tap counts when you tap a thermostat or AC several times; sliders don't change while you scroll. A completed item stays where it is, and you can undo one you ticked off on the card by mistake.

### Fixed
- **The weather chart lines up with the days.** On a wide weather card, the 5-day chart stayed small in the middle and its points weren't under the days. It now uses the full width of the card, with larger temperatures.
- **The panel tells you when Home Assistant blocks sign-ins.** If you set a limit for failed sign-ins in Home Assistant (login_attempts_threshold) and it is reached, no tablet can sign in. The panel now explains why and how to fix it (OP-112, OP-113).
- **Room temperature from the right sensor.** On devices that report several temperatures (weather stations, air quality monitors, radiator valves), the panel sometimes showed the dew point or the target temperature; it now shows the room's temperature. The fridge's temperature no longer counts as the kitchen's. On screens you've already set up, the card stays where it is and shows the right value.
- **False lock alerts after a restart.** When Home Assistant restarts, a lock that was already open no longer counts as "just unlocked", so the camera doesn't open by itself at night.
- **Fans with a light.** The fan of a fan-and-light combination now has its own card; before, only the light was shown.
- **Robot vacuum.** The mop drying countdown no longer shows a "maintenance due" warning.
- **Support.** The Copy button for your message now also works on the http address at home; deleting a request asks for a second tap.
- **Your previous layout is kept.** If you set up Home Assistant from scratch, the last layout this tablet knew is kept under "Previous layouts" in Back up and restore.

### Pro
- **Pro: The kitchen timer** rings on the screen where you set it while the panel is open, until you stop it, for up to one minute.
- Pro: a room's temperature and humidity history also covers 30 days and 1 year. 3D home (in development): plan saving and backups are more robust; extracting rooms from a robot vacuum map also works with dark and rotated maps.

### Terms
- **Terms of use updated** (version 2026-12-23.2): Settings → Version and support → Terms of use and license.

*Deutsch:*

### Sicherheit
- **Warnung bei Rauch, Gas, Kohlenmonoxid und Wasserleck in Lite.** Löst einer dieser Sensoren aus, öffnet sich von selbst eine große Warnung, und der Bildschirm wacht auf, falls der Bildschirmschoner läuft. Die Warnung des Panels ersetzt nicht den Alarm des Melders selbst.
- **„Alle Steckdosen ausschalten“ zeigt jetzt zuerst die Liste.** Steckdosen wie die von Kühlschrank, Modem und medizinischen Geräten sind nicht vorausgewählt. Hast du die Taste schon früher angelegt, bearbeite sie und prüfe die Liste.
- **Schutz vor versehentlichem Tippen.** Zum Öffnen von Garage, Tür, Tor oder Ventil, zum Entriegeln der Tür im Klingelfenster (Pro) und zum Deaktivieren eines Alarms ohne Code tippst du jetzt ein zweites Mal. Schließen und Stoppen geht weiterhin mit einem Tippen.
- **Warnungen.** Rauch, Gas, Wasser und ein ausgelöster Alarm stehen auf der Raumkarte an erster Stelle; die Karte „Sicherheit“ zeigt für das ganze Zuhause offene Schlösser, Warnungen und Sensoren, die nicht antworten, so wie Home Assistant sie meldet.
- **Alarm und Türklingel.** Der Alarmcode wird einmal abgefragt, zusammen mit der gewählten Aktion; ein falscher Code wird im Panel angezeigt. Das Klingelfenster zeigt die Kamera live und im Vollbild.
- **Bildschirmschoner.** Kommst du bei scharfem Alarm nach Hause, wacht der Bildschirm auf und das Tastenfeld ist schon geöffnet.
- **Panelsperre.** Jeder Weg in die Bearbeitung fragt nach der PIN; nach 5 Fehlversuchen musst du warten.

### Neu
- **Ordne die Startseite, wie du willst.** Du kannst jeden Bereich, auch die Räume, nach links, rechts, oben oder unten verschieben. Tippe auf Bearbeiten (Stift), dann auf Anordnung: Wähle eine fertige Anordnung oder halte einen Bereich und zieh ihn an die gewünschte Stelle. Für kleine Tablets, breite Bildschirme und Telefone kannst du je eine eigene Anordnung einrichten.
- **Die Szenen eines Raums im Raumfenster.** Szenen, die in Home Assistant einem Bereich zugeordnet sind, stehen im Fenster dieses Raums in einer Reihe über den Karten: Antippen führt sie aus, seitliches Wischen zeigt die übrigen. Der Raumname wird nicht wiederholt: Aus „Wohnzimmer Lesen“ wird dort „Lesen“. In den Raumeinstellungen schaltest du die Reihe für einen Raum aus.
- **Waschmaschine und Geschirrspüler im Panel.** Waschmaschinen, Geschirrspüler, Trockner und Backöfen, deren Zustand Home Assistant meldet, bekommen jetzt automatisch eine Karte: Sie zeigt, was das Gerät gerade macht und wie lange es noch dauert; ist es fertig, steht das auch auf der Raumkachel. Tippe auf die Karte, um Programm, Tür und Hinweise (z. B. wenig Salz) zu sehen. Das Panel startet und stoppt keine Geräte, es zeigt sie nur an. Auf bereits eingerichteten Bildschirmen erscheint die Karte mit der Markierung „Neu“; wenn du sie nicht möchtest, entferne sie.
- **Wann wurde die Tür zuletzt geöffnet?** Tippe auf die Karte eines Tür-, Fenster- oder Rauchsensors: Sie zeigt die letzten Ereignisse mit Uhrzeit; ein Bewegungssensor zeigt, wann er zuletzt Bewegung erkannt hat. Bei Schlössern und Garagentoren findest du sie hinter der Taste „…“; dort steht auch, wer es war, falls Home Assistant die Person kennt.
- **Tablet ohne Passwort verbinden.** Scanne den QR-Code mit dem neuen Tablet und tippe in deinem Panel auf „Verbinden“: Das Panel öffnet sich auf dem Tablet ohne Passwort. Für das Tablet wird in Home Assistant ein eigener Benutzer angelegt; er ist kein Administrator und kann sich nur aus deinem Heimnetz anmelden. Hat das Tablet keine Kamera, gibst du stattdessen die Nummer ein, die es anzeigt.
- **Beim Verbinden per QR-Code zeigen beide Bildschirme dieselbe Zahl.** Vergleiche sie, bevor du auf „Verbinden“ tippst: So weißt du sicher, dass du das Gerät vor dir verbindest.
- **Verbundene Geräte.** Einstellungen → Zugang und Sperre → Geräte: Sieh, welche Telefone, Tablets und Computer das Panel öffnen, benenne sie um, lade sie neu oder melde sie ab (auf Telefonen beim nächsten Öffnen). Bei Tablets, die als Wandbildschirm markiert sind, siehst du auch, ob sie verbunden sind. Jedes Gerät weist beim ersten Öffnen darauf hin, dass es in der Liste erscheint.
- **Deutsche Oberfläche.** Das Panel öffnet sich auf Deutsch, wenn Home Assistant auf Deutsch eingestellt ist; du kannst die Sprache auch unter Einstellungen → Allgemein → Sprache wählen.
- **Karte „Kalender und To-do“.** Die Termine der nächsten 7 Tage und die offenen Einträge auf der Startseite; hake Einträge direkt auf der Karte ab. Die Karte findest du unter „Karte hinzufügen“.
- **Einstellungen neu geordnet.** Sechs Bereiche und eine Suche: Tippe einfach „langsam“, „Passwort“ oder „größer“. „Speichern“ erscheint nur nach einer Änderung; der Nur-Lese-Modus lässt sich mit einem Tippen ausschalten.
- **Kamera.** Kameraansicht und Türklingel-Fenster zeigen Live-Video, den Ton schaltest du mit einem Tippen ein. Tippst du auf eine Kamera, öffnet sich das Fenster sofort groß: Bis das Live-Bild kommt, bleibt das letzte Bild stehen.
- **Frühere Layouts.** Das Panel sichert dein Layout von selbst, bevor es sich ändert; fehlen Karten, kehrst du unter Einstellungen → Allgemein → Backup und Wiederherstellung mit zweimal Tippen zurück.
- **Das Panel sagt dir, warum.** Wenn etwas nicht funktioniert, nennt das Panel meist den Grund und was zu tun ist: Es prüft sich im Support-Fenster selbst und zeigt bei einer Unterbrechung die Taste „Warum?“; ist Home Assistant aus, sagt es der Anmeldebildschirm und macht weiter, sobald es wieder läuft. Antwortet eine angetippte Lampe oder Steckdose nicht, nennt das Panel ihren Namen.

### Karten und Bearbeitung
- **Bearbeiten.** Das Panel fragt nach, bevor du die Einstellungen ohne Speichern verlässt; eine Seite, einen Raum oder eine Regel zu löschen braucht ein zweites Tippen. Ist das Konto auf dem Tablet kein Administrator, lässt sich das Panel dort nicht bearbeiten: Tippe auf den Stift, scanne den QR-Code und bearbeite es auf deinem Handy; das Tablet aktualisiert sich von selbst.
- **Karten hinzufügen.** Das Fenster bleibt offen, du fügst Geräte nacheinander hinzu; nach dem Anlegen eines Raums öffnet es sich von selbst.
- **Abbrechen und bestätigen.** „Abbrechen“ nimmt beim Bearbeiten alle deine Änderungen auf einmal zurück. Mit der neuen Karteneinstellung „Bestätigung verlangen“ schaltet zum Beispiel die Steckdose der Gefriertruhe erst beim zweiten Tippen.
- **Karten folgen ihrem Gerät.** Eine Karte behält Platz, Namen und Einstellungen, wenn sich die ID eines Geräts in Home Assistant ändert oder du ein defektes Gerät ersetzt (neu in den Karteneinstellungen: „Gerät ersetzen“).
- **Raumlicht.** Schaltest du einen Raum über die Glühbirne auf seiner Kachel aus und tippst innerhalb einer Minute noch einmal, gehen nur die Lampen wieder an, die vorher an waren.
- **Haushaltsgeräte.** Geschirrspüler, Waschmaschine, Trockner und Backofen auf der Restzeit-Karte sind neu gezeichnet; bei mehr als einer Stunde Restzeit verdeckt die Zeichnung die Zeit nicht mehr.
- **Neue Karten können erscheinen.** Einige Geräte, die das Panel bisher ausgeblendet hat (Kameras mit Flutlicht, Rauch-, Gas-, Kohlenmonoxid- und Wasserlecksensoren in Geräten mit mehreren Teilen, Geräte in Räumen, deren Lautsprecher wie der Raum heißt), kommen nach dem Update mit dem Hinweis „neu“ dazu; entferne, was du nicht brauchst.

### Geräte und Kameras
- **Live-Video bei mehr Kameras.** Bei Kameras ohne WebRTC (z. B. H.265) zeigt das Panel jetzt den eigenen Stream von Home Assistant, sofern dein Browser das Format abspielen kann: Das Bild läuft flüssig, den Ton schaltest du mit einem Tippen ein. Dieser Stream läuft einige Sekunden hinterher; der Start kann rund 20 Sekunden dauern, bis dahin siehst du das Standbild.
- **Größere Kamera im Raumfenster.** Die Kamerakarte nimmt jetzt zwei Spalten ein. Für die bisherige Größe stelle in den Karteneinstellungen die Kartengröße auf Klein.
- **Lesbare Namen für unbenannte Geräte.** In einem neuen Home Assistant heißt ein Gerät oft wie „0x00158d0001a2b3c4“. Das Panel zeigt jetzt stattdessen, was es ist: „Türsensor“, „Bewegungsmelder“, bei Geräten wie Shelly den Modellnamen. Gibst du ihm in Home Assistant oder im Panel einen Namen, erscheint dieser.
- **Klareres Licht- und Klimafenster.** Im Lichtfenster ist nur die Einstellung hervorgehoben, die die Lampe gerade nutzt (Farbe oder Weißton). Das kleine Diagramm im Klimafenster zeigt auch die niedrigste und höchste Temperatur.
- **Optionen und Zustände in deiner Sprache.** Optionen wie die Wischeinstellung des Saugroboters, das Profil der Klimaanlage oder die Programmphase eines Geräts erschienen manchmal als Code („wind_free“). Das Panel zeigt jetzt die Übersetzung von Home Assistant; Codes ohne Übersetzung macht es lesbar.
- **Der Gerätename auf der Karte „Restzeit“.** Die Karte zeigt „Geschirrspüler“ statt „Geschirrspüler Programm-Endzeit“. Eine Startzeit zählt nicht mehr herunter, als wäre sie das Ende, und ein Gerät mit Endzeit und Restzeit erscheint nur einmal.
- **Große Schrift auf dem Telefon.** Nutzt dein Telefon eine große Schrift, ragen Tasten in Fenstern nicht mehr aus dem Bildschirm. Auf der Seite Sicherheit sind alle Zustände ohne Wischen sichtbar.
- **Zweites Tippen bei Kühlschrank-Steckdose und Türschalter.** Eine Steckdose, deren Name auf einen Kühlschrank, Router oder Server hinweist, und ein Schalter, dessen Name sagt, dass er eine Tür öffnet („Haustür“, „Garagentor“), reagieren auf ihrer Karte erst beim zweiten Tippen; auch eine Schnellaktion, die die Tür öffnet, fragt nach. Automationen können sie weiterhin schalten. Wenn du das nicht möchtest, schalte in den Karteneinstellungen „Bestätigung verlangen“ aus.
- **Jede Kamera nur einmal.** Eine Kamera mit zwei Streams (HD und SD) bekommt eine Karte; bei Kameras mit zwei Objektiven und bei Rekordern hat jedes Bild seine eigene Karte. Der Raumplan des Saugroboters erscheint nicht mehr als Kamera auf der Seite Sicherheit.

### Tempo, Kompatibilität und Einrichtung
- **Tempo und Verbindung.** Ab dem zweiten Öffnen ist das Panel deutlich schneller da (in unserer Messung etwa dreimal so schnell). Eine unbemerkt abgebrochene Verbindung wird erkannt und wiederhergestellt; was du ohne Verbindung bearbeitest, wird gespeichert, sobald die Verbindung wieder da ist.
- **Kompatibel mit Home Assistant 2026.** Mehrkanal-Schalter und -Steckdosen bleiben in ihrem Raum und zeigen den Gerätenamen; Glasbruchsensoren werden unterstützt. Fehlt einem Skript die Berechtigung, nennt das Panel den Grund. Konten mit nur lokalem Zugriff verbinden sich zu Hause von selbst wieder.
- **Einrichtung.** Eine falsche Adresse und ein Konto ohne Administratorrechte werden jetzt erklärt; Anmeldefehler erscheinen in der Sprache des Panels. Richtest du das Tablet am Tablet selbst ein, ist die Adresse des Panels ein antippbarer Link; was bei einem Bildschirm hilft, der von selbst ausgeht, steht unter Einstellungen → Bildschirm und Ton.
- **Telefon und Tablet im Hochformat.** Bearbeitungsleiste, Raumfenster, die Liste zum Hinzufügen von Karten und die Einrichtung sind für kleine Bildschirme neu angeordnet. Sensoren mit gleichem Namen stehen mit ihrem Raum in der Liste.
- **Kleine Wandbildschirme.** Tablets mit 7 bis 9 Zoll und das 7-Zoll-Display des Raspberry Pi gelten im Querformat nicht mehr als Telefon: Bildschirmschoner und Vollbildtaste gibt es dort jetzt auch. Auf niedrigen Bildschirmen sind alle Tasten für Alarmcode und PIN ohne Scrollen sichtbar.
- **Tastatur, Fernbedienung und Screenreader.** Karten und Fenster lassen sich mit Tasten bedienen und haben Namen für Screenreader; Text ist in allen Designs besser lesbar.
- **Tippen.** Die Karte reagiert sofort auf dein Tippen und zeigt den neuen Zustand, sobald Home Assistant ihn meldet; bei Thermostat und Klimaanlage zählt jedes Tippen; beim Scrollen verstellen sich keine Schieberegler. Erledigte Einträge bleiben an ihrem Platz, und versehentlich auf der Karte Erledigtes machst du rückgängig.

### Behoben
- **Das Wetterdiagramm passt zu den Tagen.** Auf einer breiten Wetterkarte blieb das 5-Tage-Diagramm klein in der Mitte, und seine Punkte standen nicht unter den Tagen. Es nutzt jetzt die ganze Breite der Karte und zeigt die Temperaturen größer.
- **Das Panel sagt dir, wenn Home Assistant Anmeldungen sperrt.** Hast du in Home Assistant eine Grenze für fehlgeschlagene Anmeldungen gesetzt (login_attempts_threshold) und ist sie erreicht, kann sich kein Tablet anmelden. Das Panel nennt jetzt den Grund und die Lösung (OP-112, OP-113).
- **Raumtemperatur vom richtigen Sensor.** Bei Geräten mit mehreren Temperaturwerten (Wetterstation, Luftqualitätsmesser, Heizkörperthermostat) zeigte das Panel manchmal den Taupunkt oder die Solltemperatur; jetzt zeigt es die Raumtemperatur. Auch der Wert des Kühlschranks zählt nicht mehr als Temperatur der Küche. Auf bereits eingerichteten Bildschirmen bleibt die Karte an ihrem Platz und zeigt den richtigen Wert.
- **Falsche Schloss-Warnung nach einem Neustart.** Startet Home Assistant neu, gilt ein bereits offenes Schloss nicht mehr als „gerade geöffnet“; nachts geht keine Kamera von selbst auf.
- **Ventilator mit Licht.** Bei einem Ventilator mit Lampe hat jetzt auch der Ventilator seine eigene Karte; bisher war nur das Licht zu sehen.
- **Saugroboter.** Der Countdown der Mopptrocknung löst keine Wartungswarnung mehr aus.
- **Support.** Die Taste „Kopieren“ für deine Nachricht funktioniert jetzt auch unter der http-Adresse zu Hause; eine Anfrage zu löschen braucht ein zweites Tippen.
- **Dein früheres Layout bleibt gespeichert.** Hast du Home Assistant neu eingerichtet, steht das letzte Layout, das dieses Tablet kannte, unter „Frühere Layouts“ in Backup und Wiederherstellung.

### Pro
- **Pro: Der Küchentimer** klingelt auf dem Gerät, auf dem du ihn gestellt hast, solange das Panel geöffnet ist, bis du ihn ausschaltest, höchstens eine Minute lang.
- Pro: Der Temperatur- und Feuchteverlauf eines Raums zeigt auch 30 Tage und 1 Jahr. 3D-Zuhause (in Entwicklung): Pläne werden zuverlässiger gespeichert und gesichert; Räume lassen sich auch aus dunklen und gedrehten Saugroboterkarten übernehmen.

### Bedingungen
- **Nutzungsbedingungen aktualisiert** (Version 2026-12-23.2): Einstellungen → Version und Support → Nutzungsbedingungen und Lizenz.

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

## 1.0.3 (10 Aralık 2026)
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

## 1.0.0 (5 Aralık 2026)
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
