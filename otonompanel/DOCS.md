# OtonomPanel

**English** · [Türkçe](#türkçe)

## English

OtonomPanel scans your Home Assistant home and sets up a ready-to-use tablet dashboard. The dashboard runs in the tablet's browser. This app
only serves the dashboard files and carries Home Assistant sign-in over to your tablets.

### Requirements
- Home Assistant **2025.12** or later (the dashboard stores its settings in Home Assistant's own storage).
  The event list in the calendar details view requires 2026.5 or later.
- Tablet: Chrome 80 or later on Android, or iOS 14 or later on iPad / iPhone.

### Installation
1. Install the app (**Install**) and start it (**Start**). Leave **Show in sidebar** turned on.
2. Open **OtonomPanel** in the sidebar, or go to `http://HA-ADDRESS:8098` in a browser.
3. Tap **Sign in with Home Assistant** and sign in with your **administrator** user. The setup wizard scans your home,
   arranges your devices by room, and saves the dashboard to Home Assistant (this step requires an administrator).

If you have the **OtonomPanel-Kurulum.html** file on your computer (open it by double-clicking), it walks you through these steps
and the tablet connection, including a QR code.

### Updating
When a new version comes out, Home Assistant shows it under **Settings → System → Updates**. Click **Update**, or turn on
auto-update in this app's **Info** tab. Your settings are kept in Home Assistant and are not lost when you update.
Open tablets switch to the new version on their own within a minute.

### Tablet
1. In Home Assistant, create a separate user for the tablet: Settings → People → Users → Add user.
   **Don't make it an administrator.** If you like, turn on the "Can only log in from the local network" option.
2. On the tablet, open `http://HA-ADDRESS:8098` and sign in once with this user. Android tablets often can't
   resolve the name `homeassistant.local`. Use Home Assistant's IP address instead (Settings → System → Network).
3. Add the page to the home screen (Android Chrome: menu → Add to Home screen; iPad Safari: Share → Add to Home Screen).
   The dashboard opens full screen from there, and you won't be asked to sign in again.
4. If you lose the tablet, disable or delete the tablet user in Home Assistant. The dashboard will then ask you to sign in again.

All tablets in your home see the same dashboard. Any edit you make on the dashboard applies to all of them.

### Language
The dashboard follows Home Assistant's language: Turkish if Home Assistant is set to Turkish, English for every other language.
You can change it for every tablet in your home under Settings → Advanced → Language.

### Lite and Pro
The dashboard is free as **Lite**. Lite includes setup, all device cards and dialogs, the home screen, template pages
(Robot Vacuum, Media, Security), 1 custom page, alarm, locks, cameras, dashboard lock, and screensaver.

**Pro** is not on sale yet. Once it launches, it will be unlocked with a license and include unlimited custom pages, pages based on Home Assistant labels, energy flow, 30-day and
1-year graphs, live graphs, playing in another room, group volume, media shortcuts, sources shown on cards, dashboard
automations, long press and double tap, conditional cards, extra themes, live weather backgrounds, screensaver
customization, and per-tablet views.

- **Free trial:** once Pro launches, you can start a 14-day free trial from the dashboard (once per home). If you install Lite
  now, you'll be able to use the trial then, too.
- **License key:** Settings → Edition → "I have a license key". The key is stored in Home Assistant. You only need to enter it once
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
- The dashboard doesn't need the internet to work and never sends data anywhere on its own. There are three optional exceptions:
  - If you send a request yourself from Settings → Advanced → **Support and feedback**, your message and the
    diagnostic info shown on screen are sent to OtonomEv. Device, room, and person names, addresses, passwords, and keys are not sent.
  - If you tap **Give feedback** in the same section and then Send, only the answers you chose, your short note, and the
    panel's version and language are sent to OtonomEv. Your name, email and details about your home aren't sent, and your
    answer isn't linked to you.
  - If you turn on the Settings → Advanced → **Notify me about new versions** switch (off by default), the dashboard checks otonomev.com once a day
    and reads only the latest version number. It sends no information about your home or your installed version. If you
    installed it as an app, you don't need this: Home Assistant notifies you about updates itself.
  Details: otonomev.com/en/privacy
- Terms of use and license: Settings → Advanced → **Terms of use and license** (`panel/LISANS.txt` in the package).
- Dashboard settings and the license are stored in Home Assistant's
  own storage.
- Don't expose port 8098 to the internet (don't set up port forwarding). The app only forwards sign-in requests from the local network.
- The app doesn't store passwords or keys. The tablet's session is kept in its browser and can be revoked from Home Assistant.
- The tablet's sign-in refreshes reach Home Assistant through the app, so the "last used" address in HA shows the app's
  internal address. If you use `login_attempts_threshold` (IP ban) in HA, the app stops forwarding for 15 minutes after
  5 failed attempts from the same tablet within 15 minutes.

### Troubleshooting
- **The tablet says "This browser can't open OtonomPanel":** the browser is too old. Update Chrome (Android), or
  use a device with iOS 14 or later.
- **The tablet can't open the address:** try Home Assistant's IP address instead of `homeassistant.local`. Check that the app
  is running (Info tab) and that port 8098 is open.
- **"Session ended" after signing in:** the tablet user has been disabled, or the session was revoked in Home Assistant.
  Sign in again.
- Tablet warnings and errors are written to this app's **Log** tab.
- **Help:** in the dashboard, go to Settings → Advanced → **Support and feedback**. Guide:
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
yalnızca panel dosyalarını sunar ve Home Assistant girişini tabletlere taşır.

### Gereksinimler
- Home Assistant **2025.12** ya da üstü (panel ayarlarını Home Assistant'ın kendi deposunda saklar).
  Takvim ayrıntısındaki etkinlik listesi için 2026.5 ya da üstü.
- Tablet: Android'de Chrome 80 ya da üstü, iPad / iPhone'da iOS 14 ya da üstü.

### Kurulum
1. Uygulamayı kurun (**Kurulum**) ve başlatın (**Başlat**). **Kenar çubuğunda göster** açık kalsın.
2. Kenar çubuğundaki **OtonomPanel**'i açın ya da bir tarayıcıda `http://HA-ADRESİ:8098` adresine gidin.
3. **Home Assistant ile giriş yap**'a basın, **yönetici** kullanıcınızla girin. Kurulum yardımcısı evi tarar,
   cihazları odalara yerleştirir ve paneli Home Assistant'a kaydeder (bu adım için yönetici gerekir).

Bilgisayarınızda **OtonomPanel-Kurulum.html** dosyası varsa (çift tıklayarak açılır) bu adımları ve tablet bağlantısını
QR koduyla birlikte adım adım gösterir.

### Güncelleme
Yeni sürüm çıkınca Home Assistant **Ayarlar → Sistem → Güncellemeler**'de gösterir; **Güncelle**'ye basın ya da bu
uygulamanın **Bilgi** sekmesinde otomatik güncellemeyi açın. Ayarlarınız Home Assistant'ta durur, güncellemede
kaybolmaz. Açık tabletler yeni sürüme bir dakika içinde kendiliğinden geçer.

### Tablet
1. Home Assistant'ta tablet için ayrı bir kullanıcı açın: Ayarlar → Kişiler → Kullanıcılar → Kullanıcı ekle.
   **Yönetici yapmayın**; isterseniz "Yalnızca yerel ağdan giriş" seçeneğini açın.
2. Tablette `http://HA-ADRESİ:8098` adresini açın, bu kullanıcıyla bir kez giriş yapın. Android tabletler
   `homeassistant.local` adını çoğu zaman bulamaz: Home Assistant'ın IP adresini kullanın (Ayarlar → Sistem → Ağ).
3. Sayfayı ana ekrana ekleyin (Android Chrome: menü → Ana ekrana ekle; iPad Safari: Paylaş → Ana Ekrana Ekle).
   Panel oradan tam ekran açılır; sonraki açılışlarda giriş istenmez.
4. Tablet kaybolursa Home Assistant'ta tablet kullanıcısını devre dışı bırakın ya da silin; panel yeniden giriş ister.

Evdeki bütün tabletler aynı paneli görür; panelde yapılan düzenleme hepsine geçer.

### Dil
Panel Home Assistant'ın dilini izler: Home Assistant Türkçeyse Türkçe, diğer bütün dillerde İngilizce açılır.
Evdeki bütün tabletler için Ayarlar → Gelişmiş → Dil'den değiştirebilirsin.

### Lite ve Pro
Panel **Lite** olarak ücretsizdir: kurulum, bütün cihaz kartları ve pencereleri, ana ekran, şablon sayfalar
(Robot Süpürge, Medya, Güvenlik), 1 özel sayfa, alarm, kilit, kamera, panel kilidi, ekran koruyucu.

**Pro** henüz satışta değil; satışa çıktığında lisansla açılacak: sınırsız özel sayfa, Home Assistant etiketiyle sayfa, enerji akışı, 30 gün ve
1 yıl grafik, canlı grafik, başka odada çalma, grubun sesi, medya kısayolları, kartta görünen kaynaklar, panel
otomasyonları, uzun basma ve çift dokunma, koşullu kart, ek temalar, canlı hava arka planı, ekran koruyucuyu
özelleştirme, tablete özel görünüm.

- **Ücretsiz deneme:** Pro satışa çıktığında panelde 14 günlük ücretsiz deneme açılacak (ev başına bir kez). Lite'ı
  şimdi kuranlar da o zaman kullanabilecek.
- **Lisans anahtarı:** Ayarlar → Sürüm → "Lisans anahtarım var". Anahtar Home Assistant'ta saklanır; bir kez girmek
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
- Panel çalışmak için internete ihtiyaç duymaz ve kendiliğinden hiçbir yere veri göndermez. Üç isteğe bağlı istisna:
  - Ayarlar → Gelişmiş → **Destek ve geri bildirim** bölümünden kendiniz bir talep gönderirseniz yazdığınız mesaj ve ekranda
    gördüğünüz tanı bilgisi OtonomEv'e gider (cihaz, oda ve kişi adları, adresler, şifreler ve anahtarlar gitmez).
  - Aynı bölümde **Geri bildirim ver**'e basıp Gönder'e basarsanız yalnız seçtiğiniz cevaplar, yazdığınız kısa not,
    panelin sürümü ve dili OtonomEv'e gider. Adınız, e-postanız ve evinizle ilgili bilgi gitmez; cevap size bağlanmaz.
  - Ayarlar → Gelişmiş → **Yeni sürümleri haber ver** anahtarını açarsanız (kapalı gelir) panel günde bir kez otonomev.com'dan
    yalnız son sürüm numarasını okur; eviniz ya da kurulu sürümünüzle ilgili bilgi göndermez. Uygulama olarak
    kurduysanız buna gerek yoktur: güncellemeyi Home Assistant kendisi bildirir.
  Ayrıntı: otonomev.com/gizlilik
- Kullanım koşulları ve lisans: Ayarlar → Gelişmiş → **Kullanım koşulları ve lisans** (paketteki `panel/LISANS.txt`).
- Panel ayarları ve lisans Home Assistant'ın
  kendi deposunda durur.
- 8098 portunu internete açmayın (port yönlendirme yapmayın). Uygulama giriş isteklerini yalnızca yerel ağdan iletir.
- Uygulama şifre ya da anahtar saklamaz; tabletin oturumu tarayıcısında durur ve Home Assistant'tan kapatılabilir.
- Tabletin giriş yenilemeleri Home Assistant'a uygulama üzerinden gider: HA'daki "son kullanım" adresi uygulamanın
  iç adresi görünür. HA'da `login_attempts_threshold` (IP engeli) kullanıyorsanız uygulama, aynı tabletten 15 dakikada
  5 başarısız denemeden sonra iletmeyi 15 dakika durdurur.

### Sorun giderme
- **Tablet "Bu tarayıcı OtonomPanel'i açamıyor" diyor:** tarayıcı çok eski. Chrome'u güncelleyin (Android) ya da
  iOS 14 ve üstü bir cihaz kullanın.
- **Tablet adresi açılmıyor:** `homeassistant.local` yerine Home Assistant'ın IP adresini deneyin; uygulamanın
  çalıştığını (Bilgi sekmesi) ve 8098 portunun açık olduğunu denetleyin.
- **Giriş sonrası "Oturum kapandı":** tablet kullanıcısı devre dışı ya da oturum Home Assistant'ta kapatılmış;
  yeniden giriş yapın.
- Tabletlerin uyarı ve hataları bu uygulamanın **Günlük** sekmesine yazılır.
- **Yardım:** panelde Ayarlar → Gelişmiş → **Destek ve geri bildirim**; ayrıca OtonomEv Forum'daki
  [OtonomPanel başlığında](https://otonomev.com/forum/otonompanel/) sorabilirsiniz. Kılavuz:
  [otonomev.com/otonompanel/kilavuz](https://otonomev.com/otonompanel/kilavuz/).

### Bilinen sınırlar
- Home Assistant doğrudan HTTPS (kendi sertifikası) ile çalışıyorsa varsayılan iç adres `http://homeassistant:8123`
  çalışmaz; `ha_adresi` seçeneğini düzeltin.
- Home Assistant Container ya da Core kurulumları desteklenmez (uygulama mağazası gerekir).

### Lisans
OtonomPanel'in kullanım koşulları ve Pro lisansı: [otonomev.com/otonompanel/kosullar](https://otonomev.com/otonompanel/kosullar/).
