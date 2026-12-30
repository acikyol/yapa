# YAPA gizlilik politikası

YAPA, amatör telsizi USB ya da ses kablosuyla denetleyen bir Android uygulamasıdır.

- **Toplanan veri:** Geliştirici hiçbir veri toplamaz. Reklam ve izleme içermez.
- **İnternet izni:** DX Cluster bağlantısı ve WSPRnet'e yükleme için kullanılır. İkisi de kapalı gelir, kullanıcı açınca çalışır ve istediği an kapatılır.
  - **DX Cluster:** Açıkken çağrı işareti, kullanıcının seçtiği DX Cluster sunucusuna oturum açmak için gönderilir; sunucu bağlanan cihazın IP adresini de görür. Bağlantı şifresizdir. Bu sunucuları gönüllü amatörler işletir, bağlı istasyonların çağrı işaretlerini başkalarına gösterebilirler ve kendi kurallarına bağlıdırlar. Kullanıcı spot gönderirse yazdığı çağrı, frekans ve not kendi çağrı işaretiyle bu sunucuya gider ve herkese açık yayınlanır.
  - **WSPRnet:** Açıkken çağrı işareti, konum karesi ve duyulan WSPR sinyalleri wsprnet.org sitesine gönderilir ve orada herkese açık yayınlanır; site cihazın IP adresini de görür.
  - Log ve ses hiçbir zaman gönderilmez.
- **Mikrofon izni:** Android, telsizin USB ses kartından gelen sesi bu izinle verir. Ses, şelaleyi çizmek, modları çözmek ve istenirse hoparlörden dinletmek için cihazda anlık işlenir; ses kaydı saklanmaz.
- **Cihazda saklananlar:** Çağrı işareti, konum karesi, ayarlar (seçilen DX Cluster sunucusu dahil), log ve alınan SSTV resimleri. Uygulama kaldırılınca silinir. Android yedeklemesi açıksa bu veriler kullanıcının kendi Google hesabına yedeklenebilir. Kullanıcı bir yedek klasörü seçerse log oraya da yazılır; bu dosyalar ve dışa aktarılan ayar dosyası uygulama kaldırılınca silinmez.
- **Telsiz yayını:** Kullanıcı yayın yaptığında çağrı işareti, mesajlar ve APRS'te konum karesinin ortası telsizle herkese açık olarak gönderilir.
- **USB ve bildirim izinleri:** Telsize bağlanmak ve bağlantı sürerken bildirim göstermek için kullanılır.
- **Açılışta başlatma ve diğer uygulamaların üzerinde gösterme izinleri:** Yalnız kullanıcı "Cihaz açılınca başlat" ayarını açarsa, uygulamayı açılışta açmak için kullanılır.

İletişim: yapa@acikyol.com

---

# YAPA privacy policy

YAPA is an Android app that controls an amateur radio over USB or an audio cable.

- **Data collected:** The developer collects no data. There are no ads and no tracking.
- **Internet permission:** Used for the DX Cluster connection and for uploading to WSPRnet. Both are off by default, work only after the user turns them on, and can be turned off at any time.
  - **DX Cluster:** While on, the call sign is sent to the DX Cluster server chosen by the user in order to log in; the server also sees the device's IP address. The connection is not encrypted. These servers are run by volunteer amateurs, may show the call signs of connected stations to others and follow their own rules. If the user sends a spot, the call sign, frequency and note they typed go to this server together with their own call sign and are published for everyone.
  - **WSPRnet:** While on, the call sign, grid locator and the WSPR signals heard are sent to wsprnet.org and published there for everyone; the site also sees the device's IP address.
  - The log and audio are never sent.
- **Microphone permission:** Android uses this permission to give the app the sound from the radio's USB sound card. The sound is processed live on the device to draw the waterfall, decode the modes and, if wanted, play it through the speaker; no audio is saved.
- **Stored on the device:** Call sign, grid locator, settings (including the chosen DX Cluster server), the log and received SSTV pictures. They are deleted when the app is uninstalled. If Android backup is on, this data may be backed up to the user's own Google account. If the user chooses a backup folder, the log is also written there; those files and an exported settings file are not deleted when the app is uninstalled.
- **Radio transmission:** When the user transmits, the call sign, messages and, with APRS, the centre of the grid locator are sent openly over the radio.
- **USB and notification permissions:** Used to connect to the radio and to show a notification while connected.
- **Start at boot and display over other apps permissions:** Used only to open the app at startup, if the user turns on "Start when the device boots".

Contact: yapa@acikyol.com
