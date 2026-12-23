# OtonomPanel

**English** · [Türkçe](#türkçe)

OtonomPanel scans your Home Assistant home and sets up a clean, ready-to-use home dashboard for your tablet. Rooms, lights, climate, media, alarm,
locks, and cameras are on one screen, and you can customize every card and page.

- **Sets itself up:** the setup wizard finds your devices and arranges them by room. When you add a new device, the dashboard
  updates itself.
- **Made for tablets:** designed for touch, opens full screen when added to the home screen, and works on older tablets too.
- **Connects without typing a password:** scan a QR code with the tablet and approve it on your screen. The tablet gets its own Home Assistant
  user, which is not an administrator. Your password is not stored in the dashboard.
- **Stays local:** the dashboard doesn't need the internet to work and sends no usage data on its own. It connects outside your home
  only for things you ask for: a support request, feedback, the "Notify me about new versions" switch (off by default) and the Pro
  waitlist. The full list is under **Privacy and security** in the Documentation tab.
- **Access profiles (Pro):** For access profiles, the app needs permission to connect to Home Assistant. Technically this permission can reach your whole home; the app uses it only for access profiles: it checks that the person changing the settings is an administrator and that Pro is active, reads the state and the Home Assistant registry entry of the devices you chose (if an entry is not found, it checks the entity list once) and carries out the actions you allowed. If you create no profiles, it never connects. The guest page is not encrypted on your home network; a separate guest Wi-Fi must be able to reach Home Assistant. Do not expose port 8098 to the internet.
- **Lite is free.** Pro is coming soon.

Requirements: Home Assistant 2025.12 or later, Home Assistant OS (an installation with the app store).
See the **Documentation** tab for details.

---

## Türkçe

Home Assistant evinizi tarar ve tablet için hazır, sade bir ev paneli kurar. Odalar, ışıklar, iklim, medya, alarm,
kilit ve kameralar tek ekranda; her kart ve sayfa kişiselleştirilebilir.

- **Kendiliğinden kurulur:** kurulum yardımcısı cihazlarınızı bulur, odalara göre yerleştirir; yeni cihaz gelince panel
  kendini günceller.
- **Tablete göre:** dokunmatik için tasarlandı, ana ekrana eklenince tam ekran açılır, eski tabletlerde de çalışır.
- **Şifre yazmadan bağlanır:** tabletle QR kodu okutur, kendi ekranınızda onaylarsınız. Tablet, Home Assistant'ta yönetici olmayan ayrı bir
  kullanıcıyla açılır; şifreniz panelde saklanmaz.
- **Yerelde kalır:** panel çalışmak için internete ihtiyaç duymaz, kendiliğinden kullanım verisi göndermez. Dışarıya yalnız
  sizin istediğiniz işlerde bağlanır: destek talebi, geri bildirim, "Yeni sürümleri haber ver" anahtarı (kapalı gelir) ve Pro
  bekleme listesi. Tam liste Dökümanlar sekmesinde, **Gizlilik ve güvenlik** başlığında.
- **Erişim profilleri (Pro):** Erişim profilleri için uygulama Home Assistant'a bağlanma izni ister. Bu izin teknik olarak evin tamamına erişebilir; uygulama onu yalnız erişim profilleri için kullanır: ayarı açanın yönetici olduğunu ve Pro lisansını denetler, seçtiğin cihazların durumunu ve Home Assistant'taki kaydını okur (kaydı bulunamayan bir cihaz için cihaz listesine bir kez bakar), izin verdiğin işlemleri yapar. Hiç profil açmazsan Home Assistant'a bağlanmaz. Misafir sayfası evin ağında şifresiz açılır; misafirlerin için ayrı bir Wi-Fi ağı kullanıyorsan bu ağın Home Assistant'a ulaşabilmesi gerekir. 8098 portunu internete açma.
- **Lite ücretsiz.** Pro yakında.

Gereksinim: Home Assistant 2025.12 ya da üstü, Home Assistant OS (uygulama mağazası olan kurulum).
Ayrıntılar **Dökümanlar** sekmesindedir.
