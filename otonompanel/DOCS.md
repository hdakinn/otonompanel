# OtonomPanel

**English** · [Türkçe](#türkçe)

## English

OtonomPanel scans your Home Assistant home and sets up a ready-to-use tablet dashboard. The dashboard runs in the tablet's browser. This app
serves the panel's files and the guest page of the access profiles you create, and carries Home Assistant sign-in over to your tablets.

### Requirements
- Home Assistant **2025.12** or later (the dashboard stores its settings in Home Assistant's own storage).
- Tablet: Chrome 80 or later on Android, or iOS 14 or later on iPad / iPhone.

### Installation
1. Install the app (**Install**) and start it (**Start**). Leave **Show in sidebar** turned on.
2. Open **OtonomPanel** in the sidebar, or go to `http://HA-ADDRESS:8098` in a browser.
3. Tap **Sign in with Home Assistant** and sign in with your **administrator** user. The setup wizard scans your home,
   arranges your devices by room, and saves the dashboard to Home Assistant (this step requires an administrator).

To open the dashboard on a tablet or phone, scan the QR code shown in the last step of the wizard. You can find it later under
**Settings → Access and lock → Devices**.

### Updating
When a new version comes out, Home Assistant shows it under **Settings → System → Updates**. Click **Update**, or turn on
auto-update in this app's **Info** tab. Your settings are kept in Home Assistant and are not lost when you update.
Open tablets switch to the new version on their own within a minute.

### Tablet
1. Connect the tablet to your home Wi-Fi. On your phone or computer, open the dashboard with your administrator account and go to
   Settings → Access and lock → Devices (the setup wizard shows the same code in its last step). Scan the QR code with the tablet's camera.
2. The screen that shows the code tells you what kind of device wants to connect. If it is the tablet you expect, tap **Connect**. The
   dashboard opens on the tablet without asking for a password.
   No camera? On the tablet, open `http://HA-ADDRESS:8098`, tap **Start**, then **Connect without a password**, and enter the number it
   shows below the QR code. Android tablets often can't resolve the name `homeassistant.local`. Use Home Assistant's IP address instead
   (Settings → System → Network).
3. A separate Home Assistant user is created for the tablet, named like "Android tablet (OtonomPanel)". It is not an administrator and can
   only sign in from your home network. It can see and use every device in the home; do not connect a guest's phone this way.
4. Add the page to the home screen (Android Chrome: menu → Add to Home screen; iPad Safari: Share → Add to Home Screen).
   The dashboard opens full screen from there. On iPad and iPhone, you may have to connect once more the first time you open it from the icon.
5. If you lose the tablet, delete its user in Home Assistant (Settings → People → Users). The dashboard then closes on that tablet.

You can still sign in with a Home Assistant account of your own: open the address on the device and tap **Sign in with Home Assistant**.
On a tablet, use an account that is not an administrator.

All tablets in your home see the same dashboard. Any edit you make on the dashboard applies to all of them. Editing needs an
administrator account: edit on your phone or computer, and the tablets update on their own.

### Language
The dashboard follows Home Assistant's language: Turkish, German or English. For every other language it opens in English.
With an administrator account, you can change it for every tablet in your home under Settings → General → Language.

### Lite and Pro
The dashboard is free as **Lite**. Lite includes setup, all device cards and dialogs, the home screen, template pages
(Robot Vacuum, Security), 1 custom page, alarm, locks, cameras, the remaining-time card, backup and restore, ready-made
automation templates, dashboard lock, and screensaver.

**Pro** is not on sale yet. Once it launches, it will be unlocked with a license and include unlimited custom pages, a ready-made Media page, pages based on Home Assistant labels, energy flow, 7-day, 30-day and
1-year graphs, live graphs, playing in another room, group volume, media shortcuts, sources shown on cards, dashboard
automations, long press and double tap, conditional cards, extra themes, live weather backgrounds, screensaver
customization, per-device rooms and screen designs, 3D home, choosing music, using a device as a speaker, voice announcements, and access profiles.

- **Smoke, gas, carbon monoxide, and water leak alert (Lite):** when a detector in Home Assistant triggers, a large alert opens by itself.
  It appears only while the dashboard is open and makes no sound. No window opens for a condition that was already active when the
  dashboard was opened or the connection came back; the card and the red line on the home page show it. It does not replace the
  detector's own alarm.
- **Free trial:** once Pro launches, you can start a 14-day free trial from the dashboard (once per home). If you install Lite
  now, you'll be able to use the trial then, too.
- **License key:** Settings → Version and support → "I have a license key". The key is stored in Home Assistant. You only need to enter it once
  for all the tablets in your home. There's no limit on the number of tablets.
- The key is verified on the tablet. No server is contacted, and no internet connection is needed.
- If the license is removed or the trial ends, your Pro settings are **not deleted**, they're just not used. They come back
  exactly as they were when you enter a license.

### Options
- `ha_adresi` (Configuration tab): The internal address the app uses to reach Home Assistant. Default: `http://homeassistant:8123`.
  The app finds the port by itself: 8123, or 80 on systems installed from scratch since Home Assistant 2026.8.
  Only change this option if you set another port or address in Home Assistant.
- `gunluk_seviyesi`: `debug`, `info`, `warning`, or `error`. `debug` also writes the tablets' info lines to
  the app's **Log** tab (use it when troubleshooting).

### Privacy and security
- The dashboard doesn't need the internet to work and sends no usage data on its own. It only connects outside your home in these cases:
  - If you send a request yourself from Settings → Version and support → **Support and feedback**, your message and the
    diagnostic info shown on screen are sent to OtonomEv. Device, room, and person names, addresses, passwords, and keys are not sent.
    While a request is open, the dashboard asks the server at most every 6 hours whether a reply has arrived; you can turn this off
    in the same section.
  - If you tap **Give feedback** in the same section and then Send, only the answers you chose, your short note, and the
    panel's version and language are sent to OtonomEv. Your name, email and details about your home aren't sent, and your
    answer isn't linked to you.
  - If you turn on the Settings → Version and support → **Tell me about new versions** switch (off by default), the dashboard checks otonomev.com once a day
    and reads only the latest version number. It sends no information about your home or your installed version. If you
    installed it as an app, you don't need this: Home Assistant notifies you about updates itself.
  - **Pro waiting list:** only if an administrator taps "Join the waiting list"; no name or email is asked for.
  - **Device images:** if an integration provides a device image as an internet address, the tablet loads that image from that
    address (the integration's choice).
  Details: otonomev.com/en/privacy
- **Camera:** When a camera's live view opens (including the window that opens by itself when the doorbell rings), the
  Home Assistant in your home may ask a Home Assistant server (stun.home-assistant.io) for your home's internet address to
  set up the connection. Video and sound are not sent there. Home Assistant's own camera view works the same way.
- Terms of use and license: Settings → Version and support → **Terms of use and license** (`panel/LISANS.txt` in the package).
- Dashboard settings and the license are stored in Home Assistant's
  own storage.
- Don't expose port 8098 to the internet (don't set up port forwarding). The app only forwards sign-in requests from the local network.
- The app does not store your Home Assistant password or token. If you create an access profile, it keeps only a hash of the invitation code and the PIN in its own folder; these are also included in Home Assistant backups.
- **Access profiles (Pro):** For access profiles, the app needs permission to connect to Home Assistant. Technically this permission can reach your whole home; the app uses it only for access profiles: it checks that the person changing the settings is an administrator and that Pro is active, reads the state and the Home Assistant registry entry of the devices you chose (if an entry is not found, it checks the entity list once) and carries out the actions you allowed. If you create no profiles, it never connects. The guest page is not encrypted on your home network; a separate guest Wi-Fi must be able to reach Home Assistant. Do not expose port 8098 to the internet.
- **Using this device as a speaker (Pro):** The connection stays on your home network, but the identity of Music Assistant isn't verified separately; use this feature only on a network you trust.
- The tablet's session is kept in its browser and can be revoked from Home Assistant.
- The tablet's sign-in refreshes reach Home Assistant through the app, so the "last used" address in HA shows the app's
  internal address. If you use `login_attempts_threshold` (IP ban) in HA, the app stops forwarding for 15 minutes after
  5 failed attempts from the same tablet within 15 minutes.

### Troubleshooting
- **The tablet says "This browser cannot open OtonomPanel":** the browser is too old. On Android, update Chrome; if you use a kiosk
  app (such as Fully Kiosk) or the Home Assistant app, also update **Android System WebView** in the Play Store, because those apps
  don't use Chrome. On iPad and iPhone you need iOS 14 or later.
- **The tablet can't open the address:** try Home Assistant's IP address instead of `homeassistant.local`. Check that the app
  is running (Info tab) and that port 8098 is open.
- **"Home Assistant is running, but the OtonomPanel app can't reach it" (OP-111):** in the **Configuration** tab, set `ha_adresi` to
  `http://homeassistant:8123`, save, and restart the app. If you set a port other than 8123 or 80 in Home Assistant, use that
  number at the end.
- **"Home Assistant blocked the OtonomPanel app" (OP-112):** you set a limit for failed sign-ins in Home Assistant
  (`login_attempts_threshold`) and it was reached. Tablets sign in through this app, so they all share its address. In
  `ip_bans.yaml` in the configuration folder, delete the address starting with `172.30.33` along with the line below it, then
  restart Home Assistant. The full address is in the **Log** tab.
- **"Signed out" after signing in:** the tablet user has been disabled, or the session was revoked in Home Assistant.
  Sign in again.
- **The camera's live video starts slowly:** the window shows the picture first and the video a few seconds later. To start it right
  away, open the camera's settings in Home Assistant and turn on **Preload camera stream**. Home Assistant then keeps the stream
  open all the time, which uses more processing power.
- Tablet warnings and errors are written to this app's **Log** tab.
- **Help:** in the dashboard, go to Settings → Version and support → **Support and feedback**. Guide:
  [otonomev.com/en/otonompanel-guide](https://otonomev.com/en/otonompanel-guide/).

### Known limitations
- If Home Assistant runs directly over HTTPS (with its own certificate), the default internal address `http://homeassistant:8123`
  won't work. Correct the `ha_adresi` option.
- Home Assistant Container and Core installations are not supported (the app store is required).

### License
OtonomPanel terms of use and Pro license: [otonomev.com/en/otonompanel/terms](https://otonomev.com/en/otonompanel/terms/).

---

## Türkçe

Home Assistant evinizi tarar, tablet için hazır bir panel kurar. Panel tabletin tarayıcısında çalışır; bu uygulama
panel dosyalarını ve açtığın erişim profillerinin misafir sayfasını sunar, Home Assistant girişini tabletlere taşır.

### Gereksinimler
- Home Assistant **2025.12** ya da üstü (panel ayarlarını Home Assistant'ın kendi deposunda saklar).
- Tablet: Android'de Chrome 80 ya da üstü, iPad / iPhone'da iOS 14 ya da üstü.

### Kurulum
1. Uygulamayı kurun (**Kurulum**) ve başlatın (**Başlat**). **Kenar çubuğunda göster** açık kalsın.
2. Kenar çubuğundaki **OtonomPanel**'i açın ya da bir tarayıcıda `http://HA-ADRESİ:8098` adresine gidin.
3. **Home Assistant ile giriş yap**'a basın, **yönetici** kullanıcınızla girin. Kurulum yardımcısı evi tarar,
   cihazları odalara yerleştirir ve paneli Home Assistant'a kaydeder (bu adım için yönetici gerekir).

Paneli tablette ya da telefonda açmak için sihirbazın son adımındaki QR kodu okutun. Kodu sonradan
**Ayarlar → Erişim ve kilit → Cihazlar** altında bulursunuz.

### Güncelleme
Yeni sürüm çıkınca Home Assistant **Ayarlar → Sistem → Güncellemeler**'de gösterir; **Güncelle**'ye basın ya da bu
uygulamanın **Bilgi** sekmesinde otomatik güncellemeyi açın. Ayarlarınız Home Assistant'ta durur, güncellemede
kaybolmaz. Açık tabletler yeni sürüme bir dakika içinde kendiliğinden geçer.

### Tablet
1. Tableti evdeki Wi-Fi ağına bağlayın. Telefonunuzda ya da bilgisayarınızda paneli yönetici hesabınızla açın: Ayarlar → Erişim ve kilit
   → Cihazlar (aynı kod kurulumun son adımında da çıkar). QR kodu tabletin kamerasıyla okutun.
2. Kodu gösteren ekranda bağlanmak isteyen cihazın türü yazar. Beklediğiniz tabletse **Bağla**'ya dokunun; panel tablette şifre sormadan
   açılır.
   Kamera yoksa tablette `http://HA-ADRESİ:8098` adresini açın, **Başla**'ya, sonra **Şifre yazmadan bağla**'ya dokunun ve çıkan sayıyı QR
   kodun altına yazın. Android tabletler `homeassistant.local` adını çoğu zaman bulamaz: Home Assistant'ın IP adresini kullanın (Ayarlar →
   Sistem → Ağ).
3. Tablet için Home Assistant'ta "Android tablet (OtonomPanel)" gibi bir adla ayrı bir kullanıcı açılır. Yönetici değildir ve yalnız ev
   ağından girer. Evdeki bütün cihazları görür ve kullanır; misafirin telefonunu böyle bağlamayın.
4. Sayfayı ana ekrana ekleyin (Android Chrome: menü → Ana ekrana ekle; iPad Safari: Paylaş → Ana Ekrana Ekle). Panel oradan tam ekran
   açılır. iPad ve iPhone'da simgeden ilk açılışta bir kez daha bağlanmanız istenebilir.
5. Tablet kaybolursa Home Assistant'ta o kullanıcıyı silin (Ayarlar → Kişiler → Kullanıcılar); panel o tablette kapanır.

Kendi Home Assistant hesabıyla girmek isteyen, adresi o cihazda açıp **Home Assistant ile giriş yap**'a dokunur. Tablette yönetici olmayan
bir hesap kullanın.

Evdeki bütün tabletler aynı paneli görür; panelde yapılan düzenleme hepsine geçer. Düzenlemek için yönetici hesabı gerekir:
telefonunuzda ya da bilgisayarınızda düzenleyin, tabletler kendiliğinden güncellenir.

### Dil
Panel Home Assistant'ın dilini izler: Türkçe, Almanca ya da İngilizce. Diğer bütün dillerde İngilizce açılır.
Evdeki bütün tabletler için, yönetici hesabıyla açtığınız panelde Ayarlar → Genel → Dil'den değiştirebilirsiniz.

### Lite ve Pro
Panel **Lite** olarak ücretsizdir: kurulum, bütün cihaz kartları ve pencereleri, ana ekran, şablon sayfalar
(Robot Süpürge, Güvenlik), 1 özel sayfa, alarm, kilit, kamera, kalan süre kartı, yedekleme ve geri yükleme, hazır
otomasyon şablonları, panel kilidi, ekran koruyucu.

**Pro** henüz satışta değil; satışa çıktığında lisansla açılacak: sınırsız özel sayfa, hazır Medya sayfası, Home Assistant etiketiyle sayfa, enerji akışı, 7 gün, 30 gün ve
1 yıl grafik, canlı grafik, başka odada çalma, grubun sesi, medya kısayolları, kartta görünen kaynaklar, panel
otomasyonları, uzun basma ve çift dokunma, koşullu kart, ek temalar, canlı hava arka planı, ekran koruyucuyu
özelleştirme, cihaza özel odalar ve ekran tasarımı, 3D ev, müzik seçme, cihazı hoparlör yapma, sesli duyuru, erişim profilleri.

- **Duman, gaz, karbonmonoksit ve su kaçağı uyarısı (Lite):** Home Assistant'taki dedektör algılayınca ekranda büyük bir uyarı
  kendiliğinden açılır. Yalnız panel açıkken çıkar ve ses çalmaz. Panel açıldığında ya da bağlantı geri geldiğinde zaten süren bir
  durum için pencere açılmaz; kart ve ana sayfadaki kırmızı satır onu gösterir. Dedektörün kendi alarmının yerini tutmaz.
- **Ücretsiz deneme:** Pro satışa çıktığında panelde 14 günlük ücretsiz deneme açılacak (ev başına bir kez). Lite'ı
  şimdi kuranlar da o zaman kullanabilecek.
- **Lisans anahtarı:** Ayarlar → Sürüm ve destek → "Lisans anahtarım var". Anahtar Home Assistant'ta saklanır; bir kez girmek
  evdeki bütün tabletler için yeter. Tablet sayısı sınırsız.
- Anahtar tablette doğrulanır; hiçbir sunucuya sorulmaz, internet gerekmez.
- Lisans kaldırılırsa ya da deneme biterse Pro ayarları **silinmez**, yalnız kullanılmaz; lisans girilince aynen
  geri gelir.

### Seçenekler
- `ha_adresi` (Yapılandırma sekmesi): Uygulamanın Home Assistant'a ulaştığı iç adres. Varsayılan `http://homeassistant:8123`.
  Uygulama portu kendisi bulur: 8123 ya da Home Assistant 2026.8'den beri sıfırdan kurulan sistemlerde 80.
  Bu seçeneği yalnızca Home Assistant'ta başka bir port ya da adres ayarladıysanız değiştirin.
- `gunluk_seviyesi`: `debug`, `info`, `warning` ya da `error`. `debug` tabletlerin bilgi satırlarını da
  uygulamanın **Günlük** sekmesine yazar (sorun ararken kullanın).

### Gizlilik ve güvenlik
- Panel çalışmak için internete ihtiyaç duymaz ve kendiliğinden kullanım verisi göndermez. Dışarıya yalnız şu durumlarda bağlanır:
  - Ayarlar → Sürüm ve destek → **Destek ve geri bildirim** bölümünden kendiniz bir talep gönderirseniz yazdığınız mesaj ve ekranda
    gördüğünüz tanı bilgisi OtonomEv'e gider (cihaz, oda ve kişi adları, adresler, şifreler ve anahtarlar gitmez). Açık
    talebiniz varken panel, cevap gelip gelmediğini en çok 6 saatte bir sunucuya sorar; bunu aynı bölümden kapatabilirsiniz.
  - Aynı bölümde **Geri bildirim ver**'e basıp Gönder'e basarsanız yalnız seçtiğiniz cevaplar, yazdığınız kısa not,
    panelin sürümü ve dili OtonomEv'e gider. Adınız, e-postanız ve evinizle ilgili bilgi gitmez; cevap size bağlanmaz.
  - Ayarlar → Sürüm ve destek → **Yeni sürümleri haber ver** anahtarını açarsanız (kapalı gelir) panel günde bir kez otonomev.com'dan
    yalnız son sürüm numarasını okur; eviniz ya da kurulu sürümünüzle ilgili bilgi göndermez. Uygulama olarak
    kurduysanız buna gerek yoktur: güncellemeyi Home Assistant kendisi bildirir.
  - **Pro bekleme listesi:** yalnız yönetici "Bekleme listesine gir"e basarsa; ad ya da e-posta istenmez.
  - **Cihaz görselleri:** bir entegrasyon cihaz görselini internet adresiyle veriyorsa tablet o görseli o adresten açar (bu,
    entegrasyonun tercihidir).
  Ayrıntı: otonomev.com/gizlilik
- **Kamera:** Kameranın canlı görüntüsü açılınca (zil çalınca kendiliğinden açılan pencere dahil) evindeki Home Assistant,
  bağlantıyı kurmak için Home Assistant'ın sunucusuna (stun.home-assistant.io) evinin internet adresini sorabilir. Görüntü
  ve ses oraya gitmez. Home Assistant'ın kendi kamera ekranı da böyle çalışır.
- Kullanım koşulları ve lisans: Ayarlar → Sürüm ve destek → **Kullanım koşulları ve lisans** (paketteki `panel/LISANS.txt`).
- Panel ayarları ve lisans Home Assistant'ın
  kendi deposunda durur.
- 8098 portunu internete açmayın (port yönlendirme yapmayın). Uygulama giriş isteklerini yalnızca yerel ağdan iletir.
- Uygulama Home Assistant şifreni ya da anahtarını saklamaz. Erişim profili açarsan davet kodunun ve PIN'in yalnız özetini kendi klasöründe tutar; bunlar Home Assistant yedeğine de girer.
- **Erişim profilleri (Pro):** Erişim profilleri için uygulama Home Assistant'a bağlanma izni ister. Bu izin teknik olarak evin tamamına erişebilir; uygulama onu yalnız erişim profilleri için kullanır: ayarı açanın yönetici olduğunu ve Pro lisansını denetler, seçtiğin cihazların durumunu ve Home Assistant'taki kaydını okur (kaydı bulunamayan bir cihaz için cihaz listesine bir kez bakar), izin verdiğin işlemleri yapar. Hiç profil açmazsan Home Assistant'a bağlanmaz. Misafir sayfası evin ağında şifresiz açılır; misafirlerin için ayrı bir Wi-Fi ağı kullanıyorsan bu ağın Home Assistant'a ulaşabilmesi gerekir. 8098 portunu internete açma.
- **Bu cihazı hoparlör yapma (Pro):** Bağlantı evinin ağında kalır, ama Music Assistant'ın kimliği ayrıca doğrulanmaz; bu özelliği yalnız güvendiğin ağda kullan.
- Tabletin oturumu tarayıcısında durur ve Home Assistant'tan kapatılabilir.
- Tabletin giriş yenilemeleri Home Assistant'a uygulama üzerinden gider: HA'daki "son kullanım" adresi uygulamanın
  iç adresi görünür. HA'da `login_attempts_threshold` (IP engeli) kullanıyorsanız uygulama, aynı tabletten 15 dakikada
  5 başarısız denemeden sonra iletmeyi 15 dakika durdurur.

### Sorun giderme
- **Tablet "Bu tarayıcı OtonomPanel'i açamıyor" diyor:** tarayıcı çok eski. Android'de Chrome'u güncelleyin; kiosk uygulaması (ör.
  Fully Kiosk) ya da Home Assistant uygulaması kullanıyorsanız Play Store'da **Android System WebView**'u da güncelleyin, çünkü bu
  uygulamalar Chrome'u kullanmaz. iPad ve iPhone'da iOS 14 ya da üstü gerekir.
- **Tablet adresi açılmıyor:** `homeassistant.local` yerine Home Assistant'ın IP adresini deneyin; uygulamanın
  çalıştığını (Bilgi sekmesi) ve 8098 portunun açık olduğunu denetleyin.
- **"Home Assistant çalışıyor ama OtonomPanel uygulaması ona ulaşamıyor" (OP-111):** **Yapılandırma** sekmesinde `ha_adresi`'ni
  `http://homeassistant:8123` yapın, kaydedin ve uygulamayı yeniden başlatın. Home Assistant'ta 8123 ya da 80'den başka bir
  port ayarladıysanız sondaki sayı o olmalıdır.
- **"Home Assistant, OtonomPanel uygulamasını engelledi" (OP-112):** Home Assistant'ta başarısız giriş sınırı
  (`login_attempts_threshold`) koydunuz ve sınır doldu. Tabletler bu uygulama üzerinden giriş yaptığı için hepsi onun adresini
  kullanır. Ayar klasöründeki `ip_bans.yaml` dosyasından `172.30.33` ile başlayan adresi altındaki satırla birlikte silin, sonra
  Home Assistant'ı yeniden başlatın. Adresin tamamı **Günlük** sekmesinde yazar.
- **Giriş sonrası "Oturum kapandı":** tablet kullanıcısı devre dışı ya da oturum Home Assistant'ta kapatılmış;
  yeniden giriş yapın.
- **Kameranın canlı videosu geç başlıyor:** pencere önce resmi, birkaç saniye sonra videoyu gösterir. Hemen başlasın isterseniz
  Home Assistant'ta kameranın ayarlarını açıp **Kamera akışını önceden yükle** seçeneğini açın. Home Assistant o zaman yayını
  sürekli açık tutar, işlemcisi daha çok çalışır.
- Tabletlerin uyarı ve hataları bu uygulamanın **Günlük** sekmesine yazılır.
- **Yardım:** panelde Ayarlar → Sürüm ve destek → **Destek ve geri bildirim**; ayrıca OtonomEv Forum'daki
  [OtonomPanel başlığında](https://otonomev.com/forum/otonompanel/) sorabilirsiniz. Kılavuz:
  [otonomev.com/otonompanel/kilavuz](https://otonomev.com/otonompanel/kilavuz/).

### Bilinen sınırlar
- Home Assistant doğrudan HTTPS (kendi sertifikası) ile çalışıyorsa varsayılan iç adres `http://homeassistant:8123`
  çalışmaz; `ha_adresi` seçeneğini düzeltin.
- Home Assistant Container ya da Core kurulumları desteklenmez (uygulama mağazası gerekir).

### Lisans
OtonomPanel'in kullanım koşulları ve Pro lisansı: [otonomev.com/otonompanel/kosullar](https://otonomev.com/otonompanel/kosullar/).
