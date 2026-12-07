# Belge Secure Library · Installation handbook

Library 0.1.0 · Alpha 1 · Windows x64 / Linux x64

[Türkçe](#türkçe) · [English](#english) · [Français](#français) · [Nederlands (BE)](#nederlands-be) · [Deutsch](#deutsch)

## Türkçe

Bu el kitabı yeni bir Library sunucusu kuran yönetici içindir. Başka birinin kurduğu Library’ye yalnızca Office’ten bağlanacaksanız 5. adıma geçin. İlk kurulumu örnek belgelerle tamamlayın.

### 1. Kurulumdan önce

Library’yi ve kimlik hizmetini aynı bilgisayara kurun. Bu el kitabındaki Windows ve Linux örnekleri tek sunucu kullanır. Sunucuda yönetici erişiminizi ve kurulum klasörlerini hazırlayın. Office’i sunucudan veya ağdaki başka bir bilgisayardan bağlayabilirsiniz.

**Alan adı almadan kurabilirsiniz.** Library, giriş ve MFA doğrulaması için ayrı bir kimlik hizmeti kullanır. Bu sürümde hizmeti sağlayan bileşen Keycloak’tur. `realm`, o hizmette Library’ye ayrılan kullanıcı ve giriş ayarları alanıdır; internetteki alan adı değildir.

1. **Sunucunun adresini bulun.** Windows’ta `ipconfig /all` çalıştırın. Etkin Ethernet veya Wi-Fi bağdaştırıcısının **IPv4 Adresi**, **Varsayılan Ağ Geçidi** ve **Fiziksel Adres** değerlerini bulun. Linux’ta `ip -br -4 addr show up` ile adresi, `ip route show default` ile ağ arayüzünü, `ip link show ARAYÜZ` ile MAC adresini okuyun. VPN ve sanal bağdaştırıcıları atlayın. `127.0.0.1` yalnız aynı bilgisayara aittir.
2. **Adresi sabitleyin.** Yönlendiricide veya kurumun DHCP sunucusunda **DHCP Rezervasyonu / Statik Kiralama** bölümünü açın. Etkin bağdaştırıcının MAC adresine bir IP ayırın. Ağ yöneticiniz sabit IP atadıysa onu kullanın. Yeniden bağlandıktan sonra aynı IPv4 adresini gördüğünüzü ilk komutla doğrulayın.
3. **İki hizmetin adresini yazın.** Aşağıdaki IP ve DNS adları yalnızca örnektir. Her iki adreste de kendi sunucunuzun sabit yerel IP’sini veya ağdaki DNS adını kullanın. Library `9443`, kimlik hizmeti `8443` portunda çalışır. İsteğe bağlı iki sunuculu kurulumda her hizmetin kendi adresini kullanın.

| Kurulum | Library HTTPS adresi | Kimlik sağlayıcı adresi |
| --- | --- | --- |
| Tek sunucu · yerel IP | `https://192.168.10.20:9443` | `https://192.168.10.20:8443/realms/belge-library` |
| Tek sunucu · DNS adı | `https://library.example:9443` | `https://library.example:8443/realms/belge-library` |

- **Hesapları ayırın.** Sunucu yöneticisi kurulumu yapar. Kimlik hizmeti yöneticisi Library alanını hazırlar. İlk Library yöneticisi, o alanda oluşturulan bir kullanıcıdır. Windows hizmet hesaplarını kurucu oluşturur. Linux için önceden ayrıcalıksız bir servis hesabı hazırlayın.
- **Diskleri seçin.** Program, yapılandırma, yerel katalog/veri, korunan anahtarlar ve yedek için ayrı yeni hedefler kullanın. Windows’ta önerilen ProgramData yolunu veya standart kullanıcıların yazamadığı yerel NTFS üst klasörünü seçin. Katalog yerelde kalır. İsterseniz şifreli belgeler için ayrı disk, yedekler için bağımsız korumalı bir hedef seçin.
- **Kimlik hizmeti eklentisini kurun.** Bu paket için sürüm `identity/policy-provider/manifest.json` dosyasında belirtilir. `bsecure-library-policy.jar` dosyasını Keycloak’un `providers/` dizinine, paketteki temaları `themes/` dizinine yerleştirin. Kullandığınız dağıtımın yeniden derleme/başlatma adımlarını tamamlayın. [Kimlik hizmeti eklenti kılavuzu](https://www.keycloak.org/server/configuration-provider)

Kimlik hizmeti henüz yoksa Library ile aynı bilgisayara kurun. Kalıcı veritabanını, HTTPS adresini ve ilk kimlik hizmeti yönetici hesabını hazırlayın. Yönetim konsoluna giriş yapabildiğinizi doğruladıktan sonra Library sihirbazına geçin. [Keycloak sunucu kurulumu](https://www.keycloak.org/server/configuration) · [Konteyner kurulumu](https://www.keycloak.org/server/containers)

**Uygulayın**

İndirme klasöründe Windows için `Get-FileHash .\BelgeSecure-Library-0.1.0-Alpha1-Windows-x64.zip -Algorithm SHA256`, Linux için `sha256sum BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` çalıştırın. Sonucu SHA256SUMS.txt içindeki aynı dosya adıyla karşılaştırın. Kimlik yöneticisinden yönetim konsolu adresini, yeni realm açma yetkisini ve varsa genel kök sertifikasını alın.

Yeni Linux kimlik hizmeti kuruyorsanız aşağıdaki örneği uyarlayın. Boş, kalıcı bir PostgreSQL veritabanı ve yalnız o veritabanına yetkili bir hesap hazırlayın. Yönetici hesabıyla https://192.168.10.20:8443/admin/ adresine giriş yapınca devam edin.

Örnek yapılandırmayı conf/keycloak.conf dosyasına yazın. Değerleri ağınıza göre değiştirin. Veritabanı bilgilerini hizmetin korumalı ortamından verin. Eklenti ve temaları yerleştirdikten sonra derleyip başlatın. `KC_DB_USERNAME` / `KC_DB_PASSWORD`. [İlk yönetici hesabı](https://www.keycloak.org/server/bootstrap-admin-recovery)

```ini
# conf/keycloak.conf
db=postgres
db-url=jdbc:postgresql://db.internal.example:5432/keycloak
hostname=https://192.168.10.20:8443
https-port=8443
https-certificate-file=/etc/identity/tls/server.crt
https-certificate-key-file=/etc/identity/tls/server.key
```

Yeni örnekte ilk çalıştırmadan önce komutun istediği geçici yönetici adını ve parolasını girin. Konsola girince kalıcı yönetici hesabınızı oluşturup geçici hesabı kaldırın.

```bash
./bin/kc.sh build --db=postgres
./bin/kc.sh bootstrap-admin user --optimized
./bin/kc.sh start --optimized
```

### 2. Sihirbazı başlatın

Kurucuyu arşivden çıkan klasörden başlatınca tarayıcıda Library sihirbazı açılır. Önce dosyaların saklanacağı klasörleri seçin. Ardından **Bağlantı** ekranına geçip hazırladığınız iki adresi girin. Kimlik ayarlarını indirince sihirbazı açık bırakın ve kimlik paneline ayrı bir sekmede geçin.

**Windows** — ZIP’in tamamını çıkarın ve `Start-Setup.cmd` dosyasını açın. Yeni kurulumda otomatik korumalı hesap seçeneğini kullanın ve mevcut kurulum alanını boş bırakın.

**Linux** — Arşivi sunucuda açın. Kurulum dizininde `sudo sh -c 'umask 022; exec ./start-setup.sh'` komutunu çalıştırın. Terminalde yazan tek kullanımlık adresi sunucunun tarayıcısında açın. Uzak sunucuda yönetici, kimliği doğrulanmış SSH ile aynı döngüsel porta yönlendirme yapabilir. Sihirbazın HTTP adresini ağda paylaşmayın.

Windows veya Linux’ta depolama hedeflerini girip **Bağlantı** adımına ilerleyin. Library’nin adresini ve kimlik hizmetinin **realm dahil tam HTTPS adresini** girin. Library adresini kapsayan yerel sertifika üretin veya geçerli sertifika ve özel anahtarı içe aktarın.

**Sihirbazda IP örneği.** **Library HTTPS adresi** alanına `https://192.168.10.20:9443`, **Dinleme adresi** alanına ağdaki Office bilgisayarları için `0.0.0.0`, **Port** alanına `9443` yazın. Office’te sunucu adresi olarak `https://192.168.10.20:9443` kullanılır. **Kimlik sağlayıcı adresi** `https://192.168.10.20:8443/realms/belge-library`, **Kimlik alanı (Realm)** `belge-library` olur. **Yerel sertifika** seçeneği Library’nin IP’sini kapsayan sertifikayı üretir. Sertifika içe aktaracaksanız IP, sertifikanın SAN alanında **IP adresi** olarak yer almalı. Kimlik hizmetinin sertifikası da kendi adresini kapsamalı.

**Uygulayın**

Windows’ta ZIP’e sağ tıklayıp **Tümünü ayıkla** deyin ve çıkan klasörden `Start-Setup.cmd` dosyasını açın. Linux’ta `tar -xzf BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` ile arşivi açın. `getent passwd belge-library` sonuç vermezse `sudo useradd --system --no-create-home --shell /usr/sbin/nologin belge-library` ile servis hesabını oluşturun. Arşivden çıkan klasörde `sudo sh -c 'umask 022; exec ./start-setup.sh'` çalıştırın.

**Kurulum** ekranında beş ayrı hedefi aşağıdaki örneğe göre girin. Windows’ta önerilen yeni yolları kullanabilirsiniz. Ayrı yedek diski varsa bağlı olduğunu doğrulayın.

**Bağlantı** ekranında önceki IP örneğindeki HTTPS adreslerini doldurun. Masaüstü istemcisi, API hedef kitlesi ve dönüş adresi için önerilen değerleri koruyun. Kimlik ayarlarını indirip bu ekranı açık bırakın.

- Uygulama — `/opt/belge-library`
- Depo — `/var/lib/belge-library`
- Yapılandırma — `/etc/belge-library`
- Korunan anahtarlar — `/var/lib/belge-library-keys`
- Yedek — `/srv/belge-library-backups`
- Servis hesabı — `belge-library`

Linux’ta kurulum komutu yalnız kurucu oturumu için dosya oluşturma maskesini ayarlar. Kısıtlı bir maske servis hesabının yapılandırmayı veya yerel genel sertifikayı okumasını engelleyebilir. Kurulum daha önce durmuşsa hata kaydını saklayın ve yeniden denemede yeni hedef klasörler kullanın.

Kimlik hizmeti kurum içi bir sertifika kullanıyorsa önce genel kök sertifikasını doğrulayın. Windows’ta hizmete başlamadan önce kökü sunucunun Yerel Bilgisayar → Güvenilen Kök Sertifika Yetkilileri deposuna alın. Linux’ta aşağıdaki örnekteki PEM dosyasını servis hesabının okuyabileceği kalıcı bir konuma yerleştirin. Adresi sertifikadaki ad veya IP ile aynı tutun.

```bash
sudo install -m 0644 ./identity-root.crt /etc/ssl/certs/belge-library-identity-root.pem
sudo env NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem sh -c 'umask 022; exec ./start-setup.sh'
```

[![Windows’ta otomatik korumalı hesaplarla depolama](images/installation-handbook/00-windows-setup-tr.png)](images/installation-handbook/00-windows-setup-tr.png)

[![Linux’ta depolama hedefleri](images/installation-handbook/01-install-tr.png)](images/installation-handbook/01-install-tr.png)

[![Sabit IP ile HTTPS ve kimlik bağlantısı](images/installation-handbook/02-connection-tr.png)](images/installation-handbook/02-connection-tr.png)

### 3. İlk kullanıcıyı kimlik hizmetinde hazırlayın

Kimlik panelinde biraz önce indirdiğiniz dosyayı kullanın. Yeni realm’i açtıktan sonra kullanıcı kaydından **ID**’yi, API istemcisinin **Credentials** sekmesinden istemci sırrını alın. Sihirbazda **Bağlantı** ekranına dönün. **Kimlik sağlayıcısını denetle** sonrasında **Sağlayıcı adresi ve güvenli giriş bilgileri doğrulandı** mesajını görünce **Sonraki** ile kimlik bilgilerini gireceğiniz ekrana geçin.

1. **Bağlantı** adımındaki **Kimlik ayarlarını indir** düğmesiyle `BelgeSecure-Library-Identity.json` dosyasını alın. Kimlik hizmetinin yönetim konsolunda bunu yeni ve Library’ye özel bir realm olarak içe aktarın. Var olan realm’in üzerine yazmadan ilerleyin. [Realm içe aktarma kılavuzu](https://www.keycloak.org/server/importExport)
2. Yeni realm’de **Users → Add user** ile ilk Library yöneticisini ekleyin. Giriş parolasını **Credentials** bölümünde belirleyin. Kullanıcı ayrıntısındaki değişmeyen **ID** değerini alın. Kullanıcı adı veya e-posta adresi yerine bu ID kullanılacak.
3. **Clients → gizli API istemcisi → Credentials** altında istemci sırrını alın. Gizli istemcinin kimliği sihirbazdaki **Hedef kitle** değeridir. Ayarları varsayılanda bıraktıysanız bu değer `belge-library-api` olur. Masaüstü istemcisini seçmeyin.
4. Sihirbazda **Kimlik sağlayıcıyı kontrol et** düğmesini çalıştırın. **İlk Library yöneticisi** adımına geçip yönetici adını, kuruluşu, kullanıcı ID’sini ve API istemci sırrını girin. Sırrı yalnız sunucunun kurulum sihirbazında kullanın. Office kullanıcılarına göndermeyin.

**Uygulayın**

Kimlik konsolunda **Manage realms → Create realm** yolunu açın. **Resource file** alanından sihirbazın indirdiği JSON’u seçin. Realm adı dosyadan doldurulunca **Create**’i seçin ve oluşturduğunuz realm’i açın.

**Users → Add user** ile etkin hesabı oluşturun. **Credentials → Set password** içinde ilk parolayı verin. **Temporary** açıksa kullanıcı ilk girişte parolayı değiştirir.

Kullanıcı ayrıntısından **ID**’yi, API istemcisinin **Credentials** sekmesinden sırrı alın ve sihirbazdaki karşılıklarına girin. Sağlayıcı kontrolünü çalıştırın. Keşif istemcide çalışıp sunucuda hata veriyorsa Library sunucusunun ağ yolunu ve kimlik sertifikasına duyduğu güveni kontrol edin.

[![İlk Library yöneticisinin kimlik alanları](images/installation-handbook/03-administrator-tr.png)](images/installation-handbook/03-administrator-tr.png)

### 4. Kurulumu bitirin ve hizmeti kontrol edin

Lisansı onaylayıp **Kur**’a basın. Windows yönetici onayı açılırsa bu kurucunun isteğinde **Evet**’i seçin ve tarayıcıya dönün. Linux’ta aşağıdaki hizmet adımlarını tamamlayın. Library çalışır durumdayken **Library’yi aç** ile yönetim paneline ulaşabildiğinizi kontrol edin, sonra **Office bağlantısını indir** ile dosyayı Office bilgisayarına alın.

**Ağ ve sertifikayı önce hazırlayın.** Ağdaki Office bilgisayarından önce TCP portlarını sınayın. Bağlantı yoksa aşağıdaki güvenlik duvarı kuralını kendi ağ kapsamınıza göre uygulayın. Yerel sertifika seçtiyseniz kurucunun son ekranında **Güven sertifikasını indir** ile `BelgeSecure-Library-Root.crt` dosyasını alın. Aşağıdaki SHA-256 sonucunu kurucudaki değerle karşılaştırın. Dosyayı Windows’ta açın, **Sertifikayı yükle → Yerel Bilgisayar → Güvenilen Kök Sertifika Yetkilileri** yolunu seçin. Bunu yerel sertifikaya güvenmesi gereken her Windows bilgisayarında yönetici olarak yapın. Ardından HTTPS kontrollerini ve yönetim panelini açın.

**Gözden geçir** adımında adresleri ve yeni hedefleri okuyun. **Office bağlantısını indir** ile `BelgeSecure-Library-Connection.json` dosyasını alın. Bu dosyada bağlantı ayarları bulunur. Lisansı okuyup kabul ediyorsanız kurun.

- **Windows** — Yönetici onayı geldiğinde doğru kurulum için onaylayın. Sihirbaz iki servis hesabını ve başlangıç görevlerini kaydeder. Sunucunun hazır sonucunu bekleyin.
- **Linux** — Sihirbazın yapılandırma dizinine yazdığı `belge-secure-library.service` dosyasında hesabı, yolları ve kimlik bilgisi bağlarını kontrol edin. Yeni bir kurulumda yönetici olarak dosyayı `/etc/systemd/system/` altına kopyalayın, ardından `sudo systemctl daemon-reload` ve `sudo systemctl enable --now belge-secure-library.service` çalıştırın. `systemctl status belge-secure-library.service` ile sonucu kontrol edin. Aynı adlı mevcut birime rastlarsanız önce o kurulumu inceleyin.

`https://SUNUCU:PORT/manage/` adresini ilk Library yöneticisiyle açın. Yerel sertifika seçtiyseniz, güvenilecek **genel kök sertifikasının** parmak izini yöneticiyle güvenilir bir kanaldan karşılaştırın. Özel anahtar sunucuda kalır. Yeni kurulumda MFA kapalı başlar. Kullanıcıları eklemeden önce **Yönetim → Giriş güvenliği** altında kurumun politikasını seçip ilk kullanıcıyla deneyin.

**Başka bir Office bilgisayarından kontrol edin.** Aşağıdaki PowerShell komutlarını kendi IP ve portlarınızla ayrı ayrı çalıştırın. Port testlerinde `TcpTestSucceeded: True` beklenir. HTTPS yanıtlarında Library’nin `service` değerini ve kimlik hizmetinin tam `issuer` adresini kontrol edin. Hata varsa adresi, dinleme portunu ve kurum ağına tanımlı güvenlik duvarı kuralını inceleyin. Güven eklemeden önce genel kök sertifikasının SHA-256 parmak izini doğrulayın. Bu örnekte yönetim adresi `https://192.168.10.20:9443/manage/` olur.

```powershell
Test-NetConnection 192.168.10.20 -Port 9443
Test-NetConnection 192.168.10.20 -Port 8443
Invoke-RestMethod 'https://192.168.10.20:9443/_library/ready'
Invoke-RestMethod 'https://192.168.10.20:8443/realms/belge-library/.well-known/openid-configuration' | Select-Object -ExpandProperty issuer
```

**Güvenlik duvarı ve sertifika.** Örnekteki `192.168.10.0/24` yerine ağ yöneticinizin verdiği gerçek alt ağı yazın. Windows kuralını yalnız Library sunucusunda yönetici PowerShell’de çalıştırın. Linux’ta yalnız sunucunuz UFW kullanıyorsa UFW komutunu uygulayın. Kimlik sunucusunun `8443` portu için gerekiyorsa aynı kuralı o makinede ve o portla oluşturun. `BelgeSecure-Library-Root.crt` parmak izini aşağıdaki komutlardan biriyle hesaplayıp yönetim ekranındaki değerle karşılaştırın; sonra yalnız genel kök sertifikasını güven deposuna ekleyin.

```powershell
New-NetFirewallRule -DisplayName 'Belge Secure Library HTTPS (LAN)' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 9443 -Profile Domain,Private -RemoteAddress '192.168.10.0/24'
$cert = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path 'BelgeSecure-Library-Root.crt').Path)
$sha = [Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($sha.ComputeHash($cert.RawData)).Replace('-', '')
$sha.Dispose()
```

```bash
sudo ufw allow from 192.168.10.0/24 to any port 9443 proto tcp
openssl x509 -in BelgeSecure-Library-Root.crt -noout -fingerprint -sha256
```

**Uygulayın**

**Gözden geçir** ekranında iki HTTPS adresini ve beş hedefi okuyun. Office bağlantı dosyasını indirin, lisansı kabul edip kurulumu başlatın. Windows’ta **Görev Zamanlayıcı Kitaplığı**’nda Library görevlerini kontrol edin.

Linux hatalarında `sudo journalctl -u belge-secure-library.service -n 50 --no-pager` çalıştırın. Yerel sertifika seçtiyseniz sihirbazdan genel **root.crt** dosyasını alın, yukarıdaki parmak izi kontrolü sonrası Office bilgisayarında yönetici PowerShell’de `Import-Certificate -FilePath (Resolve-Path root.crt).Path -CertStoreLocation Cert:\LocalMachine\Root` komutunu çalıştırın. Farklı bir özel kök kullanan kimlik hizmeti için işlemi onun doğrulanmış genel köküyle tekrarlayın.

Her iki HTTPS kontrolünü yineleyin. **Yönetim → Giriş güvenliği** altında deneme için her girişte MFA’yı seçin. Ayrı tarayıcı oturumunda kod uygulamasını kaydedin ve yeni girişte kodla paneli açın.

İkinci oturum çalışınca ilkini kapatın.

Library yerel sertifika kullanıyorsa MFA’yı etkinleştirmeden önce kimlik hizmeti yöneticisi Library’nin genel kök sertifikasını realm’deki bsecure.library.ca özniteliğine PEM olarak eklemelidir. bsecure.library.origin değerinin bağlantı dosyasındaki Library HTTPS adresiyle aynı olduğunu kontrol edin. Bu ayar kimlik hizmetinin Library’yi doğrulamasını sağlar.

Kurulumun sonunda Linux’ta **Başlangıcı yapılandır** seçeneği yeni hizmeti kaydedip başlatabilir. Sertifika için aşağıdaki servis ayarı gerekiyorsa önce birimi yerleştirin ve ayarı ekleyin, sonra hizmeti açın. Sonraki komutlar kurulu Library’nin kimlik hizmeti sertifikasına güvenmesini sağlar.

```bash
sudo systemctl edit belge-secure-library.service
```

```ini
[Service]
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now belge-secure-library.service
```

**Doğrulayıcıyı ilk kez kaydedin**

Politika değişikliğini onayladıktan sonra yeni bir tarayıcı oturumunda giriş yapın. İlk kayıtta telefonu veya kod üretecini ekrandaki QR koduyla eşleyin. Üretilen altı haneli kodu girin ve istenirse cihaz için bir ad yazın. QR kodunu, kurulum anahtarını ve doğrulama kodunu özel tutun. Çıkış yaptıktan sonra yeni oturumda parola ve doğrulayıcıdan aldığınız güncel kodla giriş yapın. **Giriş güvenliği** ekranında seçtiğiniz MFA politikasını kontrol edin.

[![Doğrulayıcının ilk kayıt alanları](images/installation-handbook/windows-mfa-enroll-tr.png)](images/installation-handbook/windows-mfa-enroll-tr.png)

[![Her girişte MFA politikası](images/installation-handbook/windows-mfa-tr.png)](images/installation-handbook/windows-mfa-tr.png)

### 5. Office’ten ilk belgeyi kaydedin

#### İlk Office bağlantısı

Bu adımlar Office Alpha 1 ile Library 0.1.0 Alpha 1 içindir.

1. Kurucunun son ekranından **Office bağlantısını indir** ile JSON dosyasını alın. Office bilgisayarından Library ve kimlik hizmetine HTTPS ile ulaşılabildiğini 4. adımdaki kontrollerle doğrulayın. Yerel sertifika varsa yöneticinin doğruladığı genel kök sertifikasını Office bilgisayarına ekleyin.
2. Office’te **Çalışma yöntemi → Kütüphanede çalış** yolunu açın. JSON’u aşağıdaki gibi açıp beş değeri tablodaki alanlara girin.

Office bilgisayarında Dosya Gezgini’nden **İndirilenler** klasörünü açın. `BelgeSecure-Library-Connection.json` dosyasına sağ tıklayın ve **Birlikte aç → Not Defteri**’ni seçin. Office’e gireceğiniz değerler bu dosyada görünür.

| JSON anahtarı | Office alanı |
| --- | --- |
| `server` | **Sunucu adresi** |
| `issuer` | **Kimlik sağlayıcı** |
| `clientId` | **İstemci kimliği** |
| `audience` | **Hedef kitle** |
| `redirectUri` | **Giriş dönüş adresi** |

3. **Tarayıcıda giriş yap** ile kurum hesabınızı kullanın. Politika isterse tarayıcıdaki MFA doğrulamasını tamamlayın.
4. Office’e dönün, **Kuruluş** ve **Ortak Alan**’ı seçin. Belge adına tıklayın ve ilgili Office sekmesinin açıldığını kontrol edin.

#### Mevcut çalışan başka bir bilgisayardan bağlanır

[Kullanım kılavuzu](USER-GUIDE.md#library-another-computer-tr)

#### İlk yönetici ve yeni çalışana yetki verme

Kurulum, **İlk Library yöneticisi** ekranına girilen kimlik sağlayıcısı ve kullanıcı ID’siyle ilk yöneticiyi ve kuruluş sahibini belirler. Bu atama kurulumda yapılır. Giriş sırası, aynı ağda olmak veya bağlantı dosyasına erişmek yönetici ya da üye yetkisi vermez.

1. Yönetici kimlik hizmetinde çalışanın hesabını hazırlar ve kullanıcı kaydındaki **ID**’yi alır.
2. Library panelinde **Yönetim → Kullanıcılar → Kullanıcı ekle** ile hesabı bu ID’ye bağlar.
3. **Kütüphaneler → Kurum üyeleri → Üye ekle** ile çalışanı kuruluşa ekler.
4. Ortak alanı açıp **Yetkileri yönet → Üye ekle** ile **Okuyucu** veya **Düzenleyen** rolü verir. Okuyucu belgeyi açabilir. Düzenleyen Library’ye değişiklik kaydedebilir.
5. Yönetici bağlantı JSON’unu çalışana verir. Çalışan ilk bağlantı adımlarını tamamlayıp kendisine açılan alanı görür.

Etkin kuruluş üyeleri **Yeni alan** ile varsayılan ayarlarda bireysel veya ortak alan oluşturabilir ve bu alanın sahibi olur. Library, var olan bir alanı listelemeden, belgeyi açmadan veya kaydetmeden önce etkin hesabı, kuruluş üyeliğini ve ilgili alan rolünü kontrol eder.

[![Alan rolü verilmeden önce kuruluş üyesinin ekranı](images/installation-handbook/membership-no-access-tr.png)](images/installation-handbook/membership-no-access-tr.png)

[![Yöneticinin ortak alana verdiği Okuyucu rolü](images/installation-handbook/membership-reader-grant-tr.png)](images/installation-handbook/membership-reader-grant-tr.png)

#### MFA ne zaman çıkar?

Yönetici **Yönetim → Giriş güvenliği** altında politikayı seçer. İkinci faktör gerektiğinde uyarı Office’in açtığı tarayıcıda çıkar. Doğrulayıcı henüz kayıtlı değilse tarayıcı ilk kaydı ister.

- **Her girişte MFA** her etkileşimli girişte doğrulama ister.
- **Takvim gününde bir kez MFA** seçilen saat diliminde kullanıcı ve cihaz başına günde bir kez ister.
- **Yeni cihazda MFA** yeni bilgisayarda bir kez ister. Güven kaldırılırsa veya yerel cihaz anahtarı kaybolursa yeniden doğrulama gerekir.
- **Kullanıcı adı ve parola** politikasında Library ikinci faktör istemez.

[![Başka bilgisayarda Office girişinde açılan MFA kodu ekranı](images/installation-handbook/membership-mfa-tr.png)](images/installation-handbook/membership-mfa-tr.png)

[![Okuyucu rolü ve MFA sonrasında Office’te açılan DOCX](images/installation-handbook/membership-office-open-tr.png)](images/installation-handbook/membership-office-open-tr.png)

<a name="notes-pdf-autosave-tr"></a>

#### Notes ve PDF’de Library’ye otomatik kayıt

[Kullanım kılavuzu](USER-GUIDE.md#notes-pdf-autosave-tr)

#### Açık oturumda alan yetkisini kaldırma

[Kullanım kılavuzu](USER-GUIDE.md#library-remove-access-tr)

#### Library üyelik şeması

```mermaid
flowchart TD
  A["Kurulumda belirlenen ilk yönetici"]
  B["Kimlik hizmetindeki hesap ve kullanıcı ID’si"]
  C["Library’de etkin kullanıcı"]
  D["Kuruluş üyeliği"]
  E["Alan rolü veya kendi alanını oluşturma"]
  F["Office oturumu ve politikaya göre MFA"]
  G["Yetkili belge işlemi"]
  A --> B --> C --> D --> E
  E --> G
  F --> G
```

#### Library çalışma ve saklama şeması

```mermaid
flowchart TD
  A["Office bilgisayarı"]
  B["Kimlik hizmeti"]
  C["Kimlik veritabanı · hesap, parola doğrulaması, MFA kaydı"]
  D["Library sunucusu · kimlik ve alan rolü kontrolü"]
  E["Yerel SQLite kataloğu · kullanıcı eşlemesi, roller, belge adları ve sürümler"]
  F["Belge deposu · Bsecure şifreli içerik ve sürümler"]
  G["Sunucuda korunan anahtarlar"]
  A --> B --> C
  A <--> D
  D --> E
  D <--> F
  G --> D
```

Parola ve ikinci faktör kimlik hizmetinde kullanılır. Library, kimlik sağlayıcısı ve kullanıcı ID’sini yerel hesabına eşler. Canlı SQLite kataloğunu ve etkinlik kayıtlarını işletim sistemi izinleri korur. Belge içerikleri depoda Bsecure şifrelidir. Depo ayrı bir konumda tutulabilir ve katalog Library sunucusunda kalır. Library sunucusu yönetilen belgeleri yetki kontrolünden sonra açıp HTTPS üzerinden Office’e iletebilir.

#### İlk kaydı doğrulayın

Kurum ve ortak alanı seçin. Bir test DOCX açın, ayırt edici bir satır yazın ve **Kaydet** düğmesine basın. **Kaydedildi** durumunu gördükten sonra sekmeyi kapatıp aynı belgeyi yeniden açın. Satırın ve yeni sürümün geldiğini kontrol edin.

**Office’te IP kullanırken.** Bağlantı dosyasındaki Library ve kimlik hizmeti adreslerini portlarıyla girin. **Giriş dönüş adresini** dosyadaki yerel değerle bırakın; örneğin `http://127.0.0.1:54327/callback`. Tarayıcı bu adresten aynı bilgisayardaki Office uygulamasına döner.

**Uygulayın**

Kimlik hizmetinde bir test kullanıcısı oluşturun. Library’de **Yönetim → Kullanıcılar → Kullanıcı ekle** ile sağlayıcı ID’sini eşleyin. **Kütüphaneler → Yeni alan** üzerinden deneme alanı oluşturun.

**Yetkileri yönet** bölümünde düzenleme yetkisi verin. Ayrı bir test hesabıyla okuyucu rolünü deneyin. Office bağlantı ekranında JSON’daki her değeri kendi alanına girin.

Tarayıcıdan giriş sonrası Office’e dönüp kurum ve alanı seçin. DOCX’i iki ayrı metinle iki kez kaydedin. Sekmeyi kapatıp alan listesinden yeniden açın.

Son metni ve iki sürümü kontrol edin. Okuyucu belgeyi açabilmeli ve değişikliği Library’ye kaydetme yetkisi bulunmamalı.

Office’te Library’ye yerleştirilmiş bir örnek DOCX’i açın. Docs’ta ayırt edici bir satır ekleyip **Kaydet** düğmesini kullanın. Office durum çubuğunda dosya adıyla birlikte **Kaydedildi** mesajını görün. Yedek tamamlandıktan ve test hizmeti ayrı depoyla açıldıktan sonra belgeyi ortak alandan tekrar açın. Eklediğiniz satırın geldiğini kontrol edin.

[![Library örnek belgesini Docs’ta kaydetme](images/installation-handbook/office-saved-tr.png)](images/installation-handbook/office-saved-tr.png)

**Okuyucu yetkisini kontrol edin**

Önce **Kütüphaneler → Kurum üyeleri → Üye ekle** ile hesabı kuruma **Üye** olarak ekleyin. Ortak alanı açın ve **Yetkileri yönet → Üye ekle** ile **Okuyucu** rolünü seçin. Office’te okuyucu hesabıyla oturum açıp belgeyi açın. Örnek bir değişikliği Library’ye kaydetmeyi denediğinizde kayıt reddedilir. Sekmede kalan değişikliği kapatın ve belgeyi ortak alandan yeniden açarak paylaşılan sürümün aynı kaldığını kontrol edin.

[![Ortak alana verilen Okuyucu rolü](images/installation-handbook/windows-reader-tr.png)](images/installation-handbook/windows-reader-tr.png)

[![Okuyucunun Office’ten kaydetme denemesi](images/installation-handbook/windows-readonly-tr.png)](images/installation-handbook/windows-readonly-tr.png)

[![Windows Library’ye kaydedilen örnek belge](images/installation-handbook/windows-save-tr.png)](images/installation-handbook/windows-save-tr.png)

### 6. İlk yedeği geri yükleyerek doğrulayın

Önce Office’te açabildiğiniz bir örnek belge seçin, adını ve sürümünü kaydedin. Yönetim panelinde yedeği tamamlayın ve yedek kimliğini alın. Geri yüklemenin hedefi ayrı bir test deposu olmalı. Test hizmetine Office’ten bağlandıktan sonra aynı belgeyi açıp içeriği, sürümü ve erişim rolünü karşılaştırın.

**Yönetim → Yedekler** bölümünde yedek işlemini başlatın ve tamamlanmış kaydı görün. Belge deposunun şifreli yedeğini, korunan anahtarların kurtarma kopyalarını ve kimlik hizmetinin yedeğini planlayın. Kurtarma parolasını anahtar kopyasından ayrı tutun. **Kurtarma** bölümündeki yönergeyi alın. Sunucu yöneticisi, özgün depoyu koruyarak eşleşen anahtarlarla ayrı bir test hedefine geri yüklesin. Bu hedefte Office’ten belgeyi yeniden açıp satırı, sürümü ve erişim rolünü kontrol edin. Yedek tamamlandı mesajı tek başına geri yüklemenin çalıştığını göstermez.

**Takılırsanız** — HTTPS hatasında ad ve güven zincirini kontrol edin. Giriş hatasında realm adresi, API sırrı ve kullanıcı ID’sini karşılaştırın. Alan görünmüyorsa Library üyeliğini ve alan rolünü inceleyin. Kurulum yarıda durursa mevcut depo ve anahtar klasörlerini koruyun, kurulumun bildirdiği adımı inceleyin.

**Uygulayın**

**Yönetim → Yedekler → Şimdi yedekle** yolunu açın. Geçmişte **Tamamlandı** görünce yedek kimliğini kaydedin. Şifreli anahtar kurtarma kopyasını ve parolasını ayrı yerlerde saklayın.

Kimlik veritabanını ve HTTPS yapılandırmasını ayrıca yedekleyin. **Yönetim → Kurtarma → Rehberi indir** yolunu açın. Kurtarma sorumlusu test hizmeti duruyken ayrı yapılandırmanın **directory** değerini boş ve yalıtılmış hedefe versin.

Kurtarılan anahtar hedef servis kimliğine bağlanmalı. Canlı Windows servis hesabının parolasını değiştirmeyin. Linux’ta rehberdeki korunan sistem kimlik bilgilerini kullanın.

Aşağıdaki komutu kurulu uygulama dizininden rehberdeki kimlikle çalıştırın. Yalnız test hizmetini başlatın. Office’te son ve önceki sürümü açın, okuma/düzenleme yetkilerini ve kotayı doğrulayın.

Tarih ve yedek kimliğini kurtarma kaydına yazın.

Kurtarma hedefinin **üst klasörünü** hazırlayın ve hedef servis hesabına yazma yetkisi verin. Yapılandırmanın `directory` alanına, bu üst klasörün altında **henüz oluşturulmamış** bir alt klasör yazın. Kurtarma komutu bu klasörü kendisi oluşturur. `DESTINATION_EXISTS` görürseniz var olan depoyu koruyup yeni bir alt klasör adı seçin. Linux’ta kurtarma hizmetinin `ReadWritePaths` alanında hedefin üst klasörü yazılabilir olmalı.

```text
node bin/library.cjs ABSOLUTE_RECOVERY_CONFIG_JSON restore ABSOLUTE_BACKUP_DIRECTORY
```

[![Belge deposu yedeği ve tamamlanma durumu](images/installation-handbook/04-backup-tr.png)](images/installation-handbook/04-backup-tr.png)

[![Yalnız belge deposunu kurtarma](images/installation-handbook/06-recovery-tr.png)](images/installation-handbook/06-recovery-tr.png)

[![Geri yüklenen belge Docs’ta](images/installation-handbook/office-restored-tr.png)](images/installation-handbook/office-restored-tr.png)

**Windows’ta belge deposunu geri yükleyin**

Windows’ta geri yüklemeyi depo anahtarını açabilen yetkili servis kimliğinden çalıştırın. Aynı sunucuda deneme yaparken özgün depoyu stop edilen hizmetle birlikte koruyun. Ayrı, özel bir NTFS üst klasörde henüz oluşturulmamış bir hedef seçin. **Kurtarma → Yalnız belge deposunu kurtarma** bölümünü açın. Test hizmeti geri yüklenen depoyla açılınca Office’ten aynı belgeyi açın ve yedek öncesi eklediğiniz satırı kontrol edin.

[![Windows’ta tamamlanan belge deposu yedeği](images/installation-handbook/windows-backup-tr.png)](images/installation-handbook/windows-backup-tr.png)

[![Windows’ta belge deposu kurtarma adımları](images/installation-handbook/windows-recovery-tr.png)](images/installation-handbook/windows-recovery-tr.png)

[![Windows Library’den geri yüklenen belge Docs’ta](images/installation-handbook/windows-restored-tr.png)](images/installation-handbook/windows-restored-tr.png)

## English

This handbook is for the administrator setting up a new Library. If a Library already exists and you only need to connect Office, skip to step 5. Start with sample documents.

### 1. Prepare the server and accounts

Install Library and the identity service on the same computer. The Windows and Linux examples in this handbook use one server. Prepare administrator access and the installation folders. You can connect Office from the server or another computer on the network.

**A public domain is optional.** Library uses a separate identity service for sign-in and MFA. The component used by this release is Keycloak. A `realm` is the group of user accounts and sign-in settings dedicated to Library within that service.

1. **Find the server’s LAN IPv4 address.** On Windows run `ipconfig /all` and note the active Ethernet or Wi-Fi adapter’s IPv4 address, default gateway and physical address. On Linux run `ip -br -4 addr show up` for the address, `ip route show default` for the interface and `ip link show INTERFACE` for its MAC address. Skip virtual and VPN adapters. On another computer, `127.0.0.1` points back to that computer.
2. **Reserve the address.** In your router or DHCP console, open **DHCP reservation** or **Static lease** and reserve the address using the adapter’s MAC. Use the static IP assigned by your network administrator if one exists. Reconnect and confirm that the first command shows the same IPv4 address.
3. **Record both addresses.** The IP address and DNS name below are examples. Use your server’s fixed LAN IP or its DNS name in both addresses. Library listens on port `9443` and the identity service listens on port `8443`. If you choose two servers, use each service’s own address.

| Setup | Library HTTPS address | Identity issuer |
| --- | --- | --- |
| One server · private IP | `https://192.168.10.20:9443` | `https://192.168.10.20:8443/realms/belge-library` |
| One server · DNS name | `https://library.example:9443` | `https://library.example:8443/realms/belge-library` |

- The server administrator runs setup. The identity-service administrator prepares the realm. The first Library administrator is a user in that realm. Setup creates the two Windows service accounts. On Linux, prepare a dedicated unprivileged service account.
- Choose separate new destinations for the application, configuration, local catalogue/data, protected keys and backup. On Windows, use the suggested ProgramData location or a protected parent on local NTFS. Keep the catalogue local. A separate document disk and an independent protected backup target can be selected.
- Check the supported identity service version in `identity/policy-provider/manifest.json`. Install the supplied `bsecure-library-policy.jar` in its `providers/` directory and the supplied themes in `themes/`. Follow your distribution’s build and restart process. [Keycloak provider guide](https://www.keycloak.org/server/configuration-provider)

If the identity service is missing, install it on the Library server with a persistent database, an HTTPS address and an initial identity service administrator. Confirm that you can open the identity administration console before moving on. [Keycloak server setup](https://www.keycloak.org/server/configuration) · [Container setup](https://www.keycloak.org/server/containers)

**Do this**

Run `Get-FileHash .\BelgeSecure-Library-0.1.0-Alpha1-Windows-x64.zip -Algorithm SHA256` on Windows or `sha256sum BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` on Linux in the download directory and compare the result against the matching filename in SHA256SUMS.txt. Ask the identity administrator for the console address, permission to create a realm, and the verified public root certificate if applicable. For a new Linux identity service, adapt the example below.

Prepare an empty persistent PostgreSQL database and a dedicated account limited to that database. Confirm you can sign in as the identity administrator at https://192.168.10.20:8443/admin/.

Put the example configuration in conf/keycloak.conf and adapt the values. Supply database credentials through the protected service environment. After installing the extension and themes, build and start the service. `KC_DB_USERNAME` / `KC_DB_PASSWORD`. [First administrator account](https://www.keycloak.org/server/bootstrap-admin-recovery)

```ini
# conf/keycloak.conf
db=postgres
db-url=jdbc:postgresql://db.internal.example:5432/keycloak
hostname=https://192.168.10.20:8443
https-port=8443
https-certificate-file=/etc/identity/tls/server.crt
https-certificate-key-file=/etc/identity/tls/server.key
```

On a new instance, enter the temporary administrator name and password when prompted before first start. Sign in, create your permanent administrator, then remove the temporary account.

```bash
./bin/kc.sh build --db=postgres
./bin/kc.sh bootstrap-admin user --optimized
./bin/kc.sh start --optimized
```

### 2. Open the setup wizard

Start setup from the extracted package to open the Library wizard in a browser. Choose the folders first. On **Connection**, enter the two addresses you prepared. Download the identity settings and leave the setup tab open while you switch to the identity console in a separate tab.

**Windows** — Extract the complete ZIP and open `Start-Setup.cmd`. Select automatic protected accounts. Leave the existing installation field blank for a fresh setup.

**Linux** — Extract the bundle and run `sudo sh -c 'umask 022; exec ./start-setup.sh'` from its folder. Open the one-use URL printed in the terminal in a browser on the server. For a remote server, use authenticated SSH forwarding to the matching loopback port. Keep the wizard’s HTTP address private.

Enter the destinations, then go to **Connection**. Enter the Library HTTPS address and full identity issuer including its realm. Generate a local certificate for the Library address or supply a valid matching certificate and private key.

**Enter the IP example in the wizard.** Set **Library HTTPS address** to `https://192.168.10.20:9443`, **Listen address** to `0.0.0.0` for Office computers on the LAN, and **Port** to `9443`. Office connects to `https://192.168.10.20:9443`. Set **Identity issuer** to `https://192.168.10.20:8443/realms/belge-library` and **Realm** to `belge-library`. **Local certificate** generates a Library certificate covering its IP. An imported certificate must include the IP as an **IP address** SAN. The identity service’s certificate must cover its own address.

**Do this**

On Windows, right-click the ZIP, choose **Extract All**, and open `Start-Setup.cmd` from the extracted folder. On Linux, run `tar -xzf BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz`. If `getent passwd belge-library` returns no account, use `sudo useradd --system --no-create-home --shell /usr/sbin/nologin belge-library`.

In the extracted directory, run `sudo sh -c 'umask 022; exec ./start-setup.sh'`. In **Install Library**, enter the five separate destinations below. On Windows, you can keep the proposed new paths.

Verify that any separate backup disk is mounted. In **Connection**, enter the two HTTPS addresses from the IP example. Keep the proposed desktop client, API audience and callback.

Download the identity settings and leave this screen open.

- Application — `/opt/belge-library`
- Repository — `/var/lib/belge-library`
- Configuration — `/etc/belge-library`
- Protected keys — `/var/lib/belge-library-keys`
- Backup — `/srv/belge-library-backups`
- Service account — `belge-library`

The Linux command sets the file creation mask for the installer session only. A restrictive mask can prevent the service account from reading its configuration or local public certificate. If installation previously stopped, retain the error record and use new destination folders for the retry.

If the identity service uses a private certificate, verify its public root first. On Windows, import it into Local Computer → Trusted Root Certification Authorities on the server before starting the service. On Linux, place the PEM file shown below at a persistent path readable by the service account. Use the same hostname or IP address as in the certificate.

```bash
sudo install -m 0644 ./identity-root.crt /etc/ssl/certs/belge-library-identity-root.pem
sudo env NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem sh -c 'umask 022; exec ./start-setup.sh'
```

[![Windows storage and automatic protected accounts](images/installation-handbook/00-windows-setup-en.png)](images/installation-handbook/00-windows-setup-en.png)

[![Linux storage destinations](images/installation-handbook/01-install-en.png)](images/installation-handbook/01-install-en.png)

[![Fixed-IP HTTPS and identity connection](images/installation-handbook/02-connection-en.png)](images/installation-handbook/02-connection-en.png)

### 3. Create the first Library account in the identity service

Use the file you just downloaded in the identity console. In the new realm, get the user’s **ID** from the user record and the client secret from the API client’s **Credentials** tab. Return to **Connection** in the wizard and select **Check identity provider**. When the issuer and secure sign-in metadata are verified, select **Next** to enter the administrator details.

1. Click **Download identity settings** and import `BelgeSecure-Library-Identity.json` into the identity service as a **new dedicated realm**. Preserve existing realms. [Keycloak realm import](https://www.keycloak.org/server/importExport)
2. In that realm choose **Users → Add user**. Set a sign-in password in **Credentials** and copy the user’s stable **ID** from the user record. Use that ID for the provider subject.
3. In **Clients → confidential API client → Credentials**, copy the client secret. The confidential client ID equals the wizard’s **Audience**, typically `belge-library-api` when using defaults. The desktop client is a separate entry.
4. In the wizard run **Check identity provider**. Choose **First Library administrator** and enter the name, organisation, copied user ID and API client secret. Enter the secret in the server wizard only. Office users receive connection settings.

**Do this**

In the identity console, go to **Manage realms → Create realm**. Under **Resource file**, select the JSON exported by the wizard. When the realm name appears, select **Create**, then open the realm you created.

In **Users → Add user**, create an enabled account. In **Credentials → Set password**, set its initial password. **Temporary** requires a change at first sign-in.

Copy **ID** from the user details and the secret from the API client’s **Credentials** tab into the matching wizard fields. Run **Check identity provider**. If discovery succeeds on the workstation but fails on Library, check the server’s network route and trust for the identity certificate.

[![First Library administrator fields](images/installation-handbook/03-administrator-en.png)](images/installation-handbook/03-administrator-en.png)

### 4. Install and confirm the server is ready

Accept the licence and select **Install**. If Windows requests administrator approval, choose **Yes** for this installer and return to the browser. On Linux, follow the service steps below. When Library is running, use **Open Library** to check that you can reach the management panel, then select **Download Office connection** and take the file to the Office computer.

**Prepare the network and trust the certificate first.** From the Office computer, test the TCP ports first. If a port is blocked, apply the firewall rule below with your actual network scope. If you chose a local certificate, use **Download trust certificate** on the wizard’s final screen to get `BelgeSecure-Library-Root.crt`. Compare its SHA-256 fingerprint with the wizard’s value. Open the file on Windows and choose **Install Certificate → Local Machine → Trusted Root Certification Authorities**. Do this as administrator on each Windows computer that needs to trust it. Then run the HTTPS checks and open the management panel.

On **Review**, check addresses and destinations. Download `BelgeSecure-Library-Connection.json` using **Download Office connection**. Read the licence and proceed if you accept it.

- **Windows** — Approve the administrator prompt for this installation. The wizard creates both service accounts and their startup tasks. Wait for the ready result.
- **Linux** — Review the generated `belge-secure-library.service` in the configuration folder, including its user, directory and credential settings. For a new installation copy it to `/etc/systemd/system/`, then run `sudo systemctl daemon-reload` and `sudo systemctl enable --now belge-secure-library.service`. Check with `systemctl status belge-secure-library.service`. Review any existing unit before proceeding.

Open `https://SERVER:PORT/manage/` and sign in with the first Library administrator’s identity-service account. If using a local CA, verify the **public root certificate** fingerprint through a trusted channel before trusting it on clients. Keep the private key on the server. New installations start with MFA disabled. Choose a policy under **Administration → Sign-in security** and test it before inviting users.

**Check from another Office computer.** Run each PowerShell line with your own IPs and ports. The port check should show `TcpTestSucceeded: True`. The HTTPS checks should return the Library `service` and the exact identity `issuer`. If a check fails, review the addresses, listening ports and LAN firewall rule. Verify the public root certificate’s SHA-256 fingerprint before trusting it. For this example, the management address is `https://192.168.10.20:9443/manage/`.

```powershell
Test-NetConnection 192.168.10.20 -Port 9443
Test-NetConnection 192.168.10.20 -Port 8443
Invoke-RestMethod 'https://192.168.10.20:9443/_library/ready'
Invoke-RestMethod 'https://192.168.10.20:8443/realms/belge-library/.well-known/openid-configuration' | Select-Object -ExpandProperty issuer
```

**Firewall and certificate.** Replace `192.168.10.0/24` with your actual LAN subnet. Run the Windows firewall command in administrator PowerShell on the Library server only. Use the Linux command only if the server uses UFW. If port `8443` needs a rule on the identity server, apply the equivalent rule on that server and port. Calculate the `BelgeSecure-Library-Root.crt` fingerprint with one of the commands below, compare it with the management screen and add only the public root certificate to the trust store.

```powershell
New-NetFirewallRule -DisplayName 'Belge Secure Library HTTPS (LAN)' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 9443 -Profile Domain,Private -RemoteAddress '192.168.10.0/24'
$cert = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path 'BelgeSecure-Library-Root.crt').Path)
$sha = [Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($sha.ComputeHash($cert.RawData)).Replace('-', '')
$sha.Dispose()
```

```bash
sudo ufw allow from 192.168.10.0/24 to any port 9443 proto tcp
openssl x509 -in BelgeSecure-Library-Root.crt -noout -fingerprint -sha256
```

**Do this**

In **Review**, verify both HTTPS addresses and five destinations. Download the Office connection file, accept the licence and install. On Windows, check the Library tasks in **Task Scheduler Library**.

On Linux, read errors with `sudo journalctl -u belge-secure-library.service -n 50 --no-pager`. If using local HTTPS, obtain the public **root.crt** from setup. After verifying its fingerprint as described above, run `Import-Certificate -FilePath (Resolve-Path root.crt).Path -CertStoreLocation Cert:\LocalMachine\Root` in elevated PowerShell on the Office workstation.

Repeat for the identity service’s verified public root if different. Repeat both HTTPS checks. In **Administration → Sign-in security**, choose MFA at each sign-in for this exercise.

Enrol an authenticator in a separate browser session and verify access with a code at the next sign-in before closing the original session.

If Library uses a local certificate, have the identity administrator add Library’s public root certificate as PEM in the realm’s bsecure.library.ca attribute before enabling MFA. Confirm that bsecure.library.origin matches the Library HTTPS address in the connection file. This lets the identity service verify Library.

At the end of Linux setup, **Configure startup** can register and start a new service. When the certificate setting below is needed, place the unit and add the setting before starting it. The commands below let the installed service trust the identity service certificate.

```bash
sudo systemctl edit belge-secure-library.service
```

```ini
[Service]
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now belge-secure-library.service
```

**Enroll the authenticator**

After applying the policy, sign in in a new browser session. For first-time enrollment, pair your authenticator using the QR code on screen. Enter the generated six-digit code and name the device if prompted. Keep the QR code, setup key and verification code private. Sign out and open a fresh session with your password and a current authenticator code. Check the selected policy in **Sign-in security**.

[![First-time authenticator enrollment fields](images/installation-handbook/windows-mfa-enroll-en.png)](images/installation-handbook/windows-mfa-enroll-en.png)

[![MFA at each sign-in policy](images/installation-handbook/windows-mfa-en.png)](images/installation-handbook/windows-mfa-en.png)

### 5. Save a sample document from Office

#### Connect Office for the first time

These steps apply to Office Alpha 1 and Library 0.1.0 Alpha 1.

1. At the end of Library setup, select **Download Office connection**. Follow step 4 to check HTTPS access to both services from the Office computer. If using a local certificate, install the public root your administrator verified.
2. In Office select **Working method → Work in Library**. Open the JSON as shown below and enter its five values in the matching fields.

On the Office computer, open **Downloads** in File Explorer. Right-click `BelgeSecure-Library-Connection.json` and select **Open with → Notepad** to see the values to copy into Office.

| JSON key | Office field |
| --- | --- |
| `server` | **Server address** |
| `issuer` | **Identity provider** |
| `clientId` | **Client ID** |
| `audience` | **Audience** |
| `redirectUri` | **Login return address** |

3. Select **Sign in in browser** and use your organisation account. Complete any MFA challenge requested by the policy.
4. Return to Office, select **Organization** and **Shared Space**, then click a document name and check that its Office tab opens.

#### An existing employee connects from another computer

[User guide](USER-GUIDE.md#library-another-computer-en)

#### First administrator and access for a new employee

Setup uses the identity provider and user ID entered on **First Library administrator** to designate the first administrator and organisation owner. This happens during setup. Sign-in order, network access and possession of the connection file grant no administrative or membership rights.

1. The administrator prepares the employee’s identity account and copies the **ID** from the user record.
2. Link that ID in Library through **Administration → Users → Create user**.
3. Add the employee through **Libraries → Organization members → Add member**.
4. Open the shared area and assign **Reader** or **Editor** through **Manage access → Add member**. A reader can open documents. An editor can save changes to Library.
5. Give the employee the connection JSON. They follow the first connection steps and check that the assigned area appears.

Active organisation members can use **New area** to create a personal or shared area with default settings. They become the owner of the area they create. Library checks the active account, organisation membership and area role before listing an existing area or opening or saving its documents.

[![The organisation member’s view before receiving an area role](images/installation-handbook/membership-no-access-en.png)](images/installation-handbook/membership-no-access-en.png)

[![Reader role assigned to the employee in the shared area](images/installation-handbook/membership-reader-grant-en.png)](images/installation-handbook/membership-reader-grant-en.png)

#### When MFA appears

The administrator selects the policy under **Administration → Sign-in security**. A challenge appears in the browser opened by Office. The browser asks for enrolment if an authenticator has yet to be set up.

- **MFA at every sign-in** asks at each interactive sign-in.
- **MFA once per calendar day** asks once per user and device in the selected time zone.
- **MFA on a new device** asks once on a new computer, and again if trust is revoked or the local device key is lost.
- **Username and password** adds no Library second-factor challenge.

[![The MFA code prompt during Office sign-in on another computer](images/installation-handbook/membership-mfa-en.png)](images/installation-handbook/membership-mfa-en.png)

[![DOCX opened in Office after the Reader grant and MFA](images/installation-handbook/membership-office-open-en.png)](images/installation-handbook/membership-office-open-en.png)

<a name="notes-pdf-autosave-en"></a>

#### AutoSave Notes and PDF documents to Library

[User guide](USER-GUIDE.md#notes-pdf-autosave-en)

#### Remove area access during an active session

[User guide](USER-GUIDE.md#library-remove-access-en)

#### Library membership flow

```mermaid
flowchart TD
  A["First administrator selected during setup"]
  B["Account and user ID at the identity provider"]
  C["Active Library user"]
  D["Organisation membership"]
  E["Area role or creation of an owned area"]
  F["Office sign-in and MFA per policy"]
  G["Authorised document operation"]
  A --> B --> C --> D --> E
  E --> G
  F --> G
```

#### Library operation and storage

```mermaid
flowchart TD
  A["Office computer"]
  B["Identity service"]
  C["Identity database · accounts, password verification, MFA enrolment"]
  D["Library server · identity and area role checks"]
  E["Local SQLite catalog · user mapping, roles, document names and revisions"]
  F["Document repository · Bsecure-encrypted content and revisions"]
  G["Protected server keys"]
  A --> B --> C
  A <--> D
  D --> E
  D <--> F
  G --> D
```

Passwords and second factors are used at the identity service. Library maps the issuer and user ID to its local account. Operating-system permissions protect the live SQLite catalog and activity records. Bsecure protects document content at rest. The repository can be placed separately while the catalog stays on the Library server. The server can decrypt managed content after the access check and deliver it to Office over HTTPS.

#### Verify the first save

Select the organisation and shared area. Open a sample DOCX, add an identifying line and save it. After **Saved** appears, close the tab and reopen the same document. Verify the line and new revision.

**Office connection over IP.** Use the Library and identity service addresses with their ports from the connection file. Retain the local **Sign-in callback** from the file, such as `http://127.0.0.1:54327/callback`. This returns the browser to Office on the same computer.

**Do this**

Create a test user in the identity service and map its provider ID via **Administration → Users → Create user** in Library. In **Libraries → New area**, create a test area. Grant editing rights through **Manage access**.

Use a separate account to try the reader role. Enter the connection JSON values field by field in Office. Return from browser sign-in and select your organization and test area.

Save a DOCX twice with different text. Close the tab and reopen it from the area. Check the latest text and both versions.

The reader should be able to open the document and should lack permission to save changes to Library.

Open a sample DOCX already placed in Library. In Docs, add a distinctive line and use **Save**. Check **Saved** with the file name in the Office status bar. Once the backup is complete and the test service is running with the separate repository, reopen the document from its shared area. Check that the added line is present.

**Check the Reader role**

First add the account as a **Member** through **Libraries → Organization members → Add member**. Open the shared area and assign **Reader** via **Manage access → Add member**. Sign in to Office as the reader and open the document. An attempt to save a sample edit to Library is rejected. Close the unsaved tab and reopen the document from the shared area to check that the shared version is unchanged.

[![Reader role assigned to a shared area](images/installation-handbook/windows-reader-en.png)](images/installation-handbook/windows-reader-en.png)

[![Reader’s attempt to save in Office](images/installation-handbook/windows-readonly-en.png)](images/installation-handbook/windows-readonly-en.png)

### 6. Verify recovery from the first backup

Choose a sample document you can already open in Office and record its name and revision. Complete the backup in Library administration and keep its backup ID. Restore into a separate test repository. Connect Office to the test service, open the same document, and compare its content, revision and access role.

Start a backup through **Administration → Backups** and check its completion. Plan separately for the encrypted repository backup, protected-key recovery copies and the identity-service backup. Keep the recovery passphrase separately. Get the instructions in **Recovery**. Have the server operator restore to a new isolated destination with matching keys while preserving the original repository. Open the restored sample in Office and verify the line, revision and permissions.

**If a step fails** — Check certificate trust and the actual server name for HTTPS errors. For failed sign-in, compare the issuer, confidential client secret and user ID. For missing areas, review Library membership and area roles. If setup stops, keep existing data and key directories and investigate the reported step.

**Do this**

Open **Administration → Backups → Back up now**. Wait for **Completed** in the history and record the backup ID. Store the encrypted key recovery copy and its passphrase separately.

Back up the identity database and HTTPS configuration separately. Open **Administration → Recovery → Download guide**. Have the recovery owner stop the test service, point **directory** in a separate config to an empty isolated destination, and bind the recovered key to the target service identity.

Keep the live Windows service account password intact. On Linux use the guide’s protected service credentials. Run the example command from the installed application directory using the identity described in the guide.

Start only the test service. Open the latest and earlier versions in Office and check access roles and the quota. Record the date and backup ID in Recovery.

Create the **parent folder** of the restore destination and grant the target service account write access. In the setup copy, set `directory` to a child path that **does not exist yet**. The restore command creates it. If you see `DESTINATION_EXISTS`, keep the existing repository and use a new child name. On Linux, the recovery unit needs the parent folder in its writable `ReadWritePaths`.

```text
node bin/library.cjs ABSOLUTE_RECOVERY_CONFIG_JSON restore ABSOLUTE_BACKUP_DIRECTORY
```

[![Document repository backup and completion status](images/installation-handbook/04-backup-en.png)](images/installation-handbook/04-backup-en.png)

[![Repository-only recovery](images/installation-handbook/06-recovery-en.png)](images/installation-handbook/06-recovery-en.png)

[![Restored document in Docs](images/installation-handbook/office-restored-en.png)](images/installation-handbook/office-restored-en.png)

**Restore the Windows document repository**

On Windows, run recovery as the authorized service identity that can open the repository key. For a test on the same host, stop the test service and preserve the original repository. Choose a destination that does not yet exist under a separate private NTFS parent. Open **Recovery → Repository-only recovery**. Once the service is running with the restored repository, open the same document from Office and check the line added before the backup.

[![Completed Windows document repository backup](images/installation-handbook/windows-backup-en.png)](images/installation-handbook/windows-backup-en.png)

[![Windows repository recovery steps](images/installation-handbook/windows-recovery-en.png)](images/installation-handbook/windows-recovery-en.png)

[![Document restored from Windows Library in Docs](images/installation-handbook/windows-restored-en.png)](images/installation-handbook/windows-restored-en.png)

## Français

Ce guide s’adresse à la personne chargée d’installer un nouveau serveur Library. Pour connecter Office à un serveur existant, passez à l’étape 5. Commencez avec des documents d’essai.

### 1. Préparer les adresses, les comptes et les dossiers

Installez Library et le service d’identité sur le même ordinateur. Les exemples Windows et Linux de ce manuel utilisent un seul serveur. Préparez l’accès administrateur et les dossiers d’installation. Office peut se connecter depuis le serveur ou depuis un autre poste du réseau.

**Un nom de domaine public est facultatif.** Library utilise un service d’identité distinct pour la connexion et la MFA. Cette version utilise le composant Keycloak. Le `realm` regroupe les comptes et les paramètres de connexion réservés à Library.

1. **Trouvez l’adresse IPv4 locale du serveur.** Sous Windows, exécutez `ipconfig /all` et repérez l’adresse IPv4, la passerelle par défaut et l’adresse physique de l’interface Ethernet ou Wi-Fi active. Sous Linux, utilisez `ip -br -4 addr show up` pour l’adresse, `ip route show default` pour trouver l’interface et `ip link show INTERFACE` pour son adresse MAC. Écartez les interfaces virtuelles et VPN. Depuis un autre poste, `127.0.0.1` pointe vers ce poste lui-même.
2. **Réservez l’adresse.** Dans le routeur ou le serveur DHCP, ouvrez **Réservation DHCP** ou **Bail statique**, puis associez l’adresse IP à l’adresse MAC de cette interface. Si l’administration réseau a fourni une IP statique, utilisez-la. Reconnectez le serveur et vérifiez que son IPv4 reste identique.
3. **Notez les deux adresses.** L’adresse IP et le nom DNS ci-dessous sont des exemples. Utilisez l’adresse IP locale fixe ou le nom DNS de votre serveur dans les deux adresses. Library écoute sur le port `9443` et le service d’identité sur le port `8443`. Si vous choisissez deux serveurs, utilisez l’adresse propre à chaque service.

| Configuration | Adresse HTTPS de Library | Émetteur d’identité |
| --- | --- | --- |
| Un serveur · IP privée | `https://192.168.10.20:9443` | `https://192.168.10.20:8443/realms/belge-library` |
| Un serveur · nom DNS | `https://library.example:9443` | `https://library.example:8443/realms/belge-library` |


L’administrateur du serveur installe Library et l’administrateur du service d’identité prépare le domaine d’identité. Le premier administrateur Library est un utilisateur de ce domaine. Le programme d’installation crée les deux comptes de service Windows. Sous Linux, préparez un compte de service sans privilèges.

Choisissez des destinations nouvelles et séparées pour le programme, la configuration, le catalogue local, les clés protégées et les sauvegardes. Sous Windows, préférez le chemin ProgramData proposé ou un dossier parent NTFS local protégé contre l’écriture des utilisateurs standard. Gardez le catalogue en local. Vérifiez la version du service d’identité dans `identity/policy-provider/manifest.json`. Placez le JAR fourni dans `providers/` et les thèmes dans `themes/`, puis reconstruisez ou redémarrez Keycloak selon votre installation. [Guide des extensions Keycloak](https://www.keycloak.org/server/configuration-provider)

Si le service d’identité est encore à installer, installez-le sur le serveur Library avec une base de données persistante, une adresse HTTPS et un premier compte d’administration. Vérifiez l’accès à la console d’administration avant de passer à Library. [Installation de Keycloak](https://www.keycloak.org/server/configuration) · [Installation en conteneur](https://www.keycloak.org/server/containers)

**Marche à suivre**

Dans le dossier de téléchargement, exécutez `Get-FileHash .\BelgeSecure-Library-0.1.0-Alpha1-Windows-x64.zip -Algorithm SHA256` sous Windows ou `sha256sum BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` sous Linux. Comparez au fichier correspondant dans SHA256SUMS.txt. Demandez l’adresse de la console d’identité, les droits de création d’un realm et le certificat racine public si nécessaire.

Pour un nouveau service Linux, adaptez l’exemple ci-dessous. Préparez une base PostgreSQL persistante et vide ainsi qu’un compte limité à cette base. Connectez-vous en tant qu’administrateur du service sur https://192.168.10.20:8443/admin/.

Adaptez cet exemple dans conf/keycloak.conf. Fournissez les paramètres de connexion à la base via l’environnement protégé du service. Après installation de l’extension et des thèmes, compilez et lancez le service. `KC_DB_USERNAME` / `KC_DB_PASSWORD`. [Premier compte administrateur](https://www.keycloak.org/server/bootstrap-admin-recovery)

```ini
# conf/keycloak.conf
db=postgres
db-url=jdbc:postgresql://db.internal.example:5432/keycloak
hostname=https://192.168.10.20:8443
https-port=8443
https-certificate-file=/etc/identity/tls/server.crt
https-certificate-key-file=/etc/identity/tls/server.key
```

Pour une nouvelle instance, saisissez à l’invite le nom et le mot de passe de l’administrateur temporaire avant le premier démarrage. Connectez-vous, créez un administrateur permanent puis supprimez le compte temporaire.

```bash
./bin/kc.sh build --db=postgres
./bin/kc.sh bootstrap-admin user --optimized
./bin/kc.sh start --optimized
```

### 2. Lancer l’assistant

Lancez l’installation depuis le dossier extrait pour ouvrir l’assistant Library dans le navigateur. Choisissez les dossiers, puis saisissez les deux adresses préparées dans **Connexion**. Téléchargez les paramètres d’identité et laissez l’assistant ouvert pendant que vous ouvrez la console d’identité dans un autre onglet.

**Windows** — Extrayez tout le ZIP et lancez `Start-Setup.cmd`. Utilisez les comptes protégés automatiques. Pour une première installation, laissez vide le champ de l’installation existante.

**Linux** — Extrayez l’archive et lancez `sudo sh -c 'umask 022; exec ./start-setup.sh'` dans le dossier. Ouvrez dans le navigateur du serveur l’adresse à usage unique indiquée dans le terminal. À distance, utilisez un tunnel SSH authentifié vers le même port de bouclage. Gardez l’adresse HTTP de l’assistant privée.

Choisissez les dossiers puis ouvrez **Connexion**. Saisissez les adresses HTTPS de Library et du domaine du service d’identité. Générez un certificat local couvrant l’adresse Library ou importez le certificat correspondant et sa clé privée.

**Exemple IP dans l’assistant.** Indiquez `https://192.168.10.20:9443` pour l’adresse HTTPS de Library, `0.0.0.0` pour l’adresse d’écoute sur le réseau local et `9443` pour le port. Office se connecte à `https://192.168.10.20:9443`. L’émetteur d’identité est `https://192.168.10.20:8443/realms/belge-library` et le realm `belge-library`. Le certificat local de Library couvre son IP. Un certificat importé doit contenir l’IP en tant qu’**adresse IP** dans le SAN. Le certificat du service d’identité couvre sa propre adresse.

**Marche à suivre**

Sous Windows, faites un clic droit sur le ZIP, choisissez **Extraire tout** puis ouvrez `Start-Setup.cmd`. Sous Linux, exécutez `tar -xzf BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz`. Si `getent passwd belge-library` ne renvoie aucun compte, créez-le avec `sudo useradd --system --no-create-home --shell /usr/sbin/nologin belge-library`.

Dans le répertoire extrait, exécutez `sudo sh -c 'umask 022; exec ./start-setup.sh'`. Renseignez les cinq destinations ci-dessous. Sous Windows, vous pouvez garder les chemins proposés.

Vérifiez le montage d’un éventuel disque de sauvegarde. Dans **Connexion**, saisissez les deux adresses HTTPS. Gardez les valeurs proposées pour le client de bureau, l’audience API et le retour.

Téléchargez les paramètres d’identité et laissez l’écran ouvert.

- Application — `/opt/belge-library`
- Dépôt — `/var/lib/belge-library`
- Configuration — `/etc/belge-library`
- Clés protégées — `/var/lib/belge-library-keys`
- Sauvegarde — `/srv/belge-library-backups`
- Compte de service — `belge-library`

La commande Linux règle le masque de création des fichiers pour la session d’installation uniquement. Un masque trop restrictif peut empêcher le compte de service de lire sa configuration ou le certificat public local. Si l’installation s’est interrompue, conservez le message d’erreur et choisissez de nouveaux dossiers pour la relancer.

Si le service d’identité utilise un certificat privé, vérifiez d’abord sa racine publique. Sous Windows, importez-la sur le serveur dans Ordinateur local → Autorités de certification racines de confiance avant le démarrage. Sous Linux, placez le fichier PEM de l’exemple ci-dessous à un emplacement durable et lisible par le compte de service. Utilisez le nom ou l’adresse IP du certificat.

```bash
sudo install -m 0644 ./identity-root.crt /etc/ssl/certs/belge-library-identity-root.pem
sudo env NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem sh -c 'umask 022; exec ./start-setup.sh'
```

[![Stockage Windows et comptes protégés automatiques](images/installation-handbook/00-windows-setup-fr.png)](images/installation-handbook/00-windows-setup-fr.png)

[![Destinations de stockage Linux](images/installation-handbook/01-install-fr.png)](images/installation-handbook/01-install-fr.png)

[![Connexion HTTPS et identité par IP fixe](images/installation-handbook/02-connection-fr.png)](images/installation-handbook/02-connection-fr.png)

### 3. Préparer le premier compte dans le service d’identité

Dans la console d’identité, utilisez le fichier que vous venez de télécharger. Dans le nouveau domaine, relevez l’**ID** de la fiche utilisateur et le secret dans **Credentials** du client API. Revenez dans **Connexion** et choisissez **Vérifier le fournisseur d’identité**. Lorsque les métadonnées sont vérifiées, cliquez sur **Suivant** pour saisir les données de l’administrateur.

Téléchargez `BelgeSecure-Library-Identity.json` à l’étape **Connexion**. Dans la console d’administration, importez le fichier comme nouveau domaine dédié. Conservez les domaines existants. [Importation de domaine Keycloak](https://www.keycloak.org/server/importExport)

Dans le domaine importé, ouvrez **Users → Add user** et définissez un mot de passe dans **Credentials**. Copiez l’**ID** stable du compte. Dans **Clients → client API confidentiel → Credentials**, récupérez le secret client. L’identifiant de ce client correspond à la valeur **Audience**, généralement `belge-library-api` avec les paramètres par défaut. Exécutez la vérification du fournisseur dans l’assistant. Entrez le nom, l’organisation, l’ID utilisateur et le secret API à l’étape du premier administrateur. Gardez le secret côté serveur.

**Marche à suivre**

Dans la console d’identité, ouvrez **Manage realms → Create realm**. Dans **Resource file**, sélectionnez le JSON exporté par l’assistant. Lorsque le nom du domaine apparaît, cliquez sur **Create**, puis ouvrez le domaine créé. Dans **Users → Add user**, créez un compte actif.

Réglez son mot de passe dans **Credentials → Set password**. **Temporary** impose un changement à la première connexion. Reportez l’**ID** de la fiche utilisateur et le secret dans **Credentials** du client API dans les champs correspondants.

Lancez le contrôle du fournisseur. Si la découverte passe sur le poste mais échoue sur Library, vérifiez l’accès réseau et la chaîne de certificats sur le serveur.

[![Champs du premier administrateur Library](images/installation-handbook/03-administrator-fr.png)](images/installation-handbook/03-administrator-fr.png)

### 4. Terminer l’installation

Acceptez la licence et choisissez **Installer**. Si Windows demande une autorisation, cliquez sur **Oui** pour cet installateur et revenez au navigateur. Sous Linux, suivez les étapes de démarrage ci-dessous. Quand Library fonctionne, ouvrez son panneau de gestion, puis téléchargez le fichier de connexion et transférez-le sur l’ordinateur Office.

**Préparez le réseau et approuvez le certificat d’abord.** Testez les ports TCP depuis le poste Office. Si un port est bloqué, appliquez la règle de pare-feu ci-dessous avec la plage de votre réseau. Si vous avez choisi un certificat local, utilisez **Télécharger le certificat de confiance** à la fin de l’assistant pour obtenir `BelgeSecure-Library-Root.crt`. Comparez son empreinte SHA-256 à celle de l’assistant. Dans Windows, ouvrez le fichier et choisissez **Installer le certificat → Ordinateur local → Autorités de certification racines de confiance**. Faites-le en tant qu’administrateur sur les ordinateurs Windows concernés. Vérifiez ensuite les adresses HTTPS et ouvrez le panneau de gestion.

À l’étape de vérification, téléchargez `BelgeSecure-Library-Connection.json` et relisez les destinations et la licence. Sous Windows, approuvez la demande d’administration de cette installation et attendez la confirmation du démarrage. Sous Linux, vérifiez le compte, les chemins et les identifiants protégés de l’unité `belge-secure-library.service` générée. Pour un nouveau service, copiez-la dans `/etc/systemd/system/`, puis exécutez `sudo systemctl daemon-reload` et `sudo systemctl enable --now belge-secure-library.service`. Consultez `systemctl status belge-secure-library.service`. Examinez toute unité existante avant de la remplacer.

Ouvrez `https://SERVEUR:PORT/manage/` avec le premier compte Library. Vérifiez l’empreinte publique du certificat racine local par un canal de confiance avant de l’approuver sur les postes. L’authentification multifacteur est désactivée au départ. Choisissez et testez la politique dans **Administration → Sécurité de connexion** avant d’inviter l’équipe.

**Vérifiez depuis un autre poste Office.** Exécutez les lignes suivantes séparément dans PowerShell avec vos adresses et ports. Le test doit afficher `TcpTestSucceeded: True`. Vérifiez `service` dans la réponse Library et l’`issuer` exact du service d’identité. En cas d’échec, contrôlez l’adresse, le port d’écoute et la règle du pare-feu local. Vérifiez l’empreinte SHA-256 du certificat racine public avant de lui faire confiance. Dans cet exemple, ouvrez `https://192.168.10.20:9443/manage/`.

```powershell
Test-NetConnection 192.168.10.20 -Port 9443
Test-NetConnection 192.168.10.20 -Port 8443
Invoke-RestMethod 'https://192.168.10.20:9443/_library/ready'
Invoke-RestMethod 'https://192.168.10.20:8443/realms/belge-library/.well-known/openid-configuration' | Select-Object -ExpandProperty issuer
```

**Pare-feu et certificat.** Remplacez `192.168.10.0/24` par le sous-réseau local réel. Exécutez la commande Windows dans PowerShell administrateur sur le serveur Library. Sous Linux, utilisez la commande proposée si le serveur utilise UFW. Si nécessaire, appliquez la règle équivalente sur le serveur d’identité pour son port `8443`. Calculez l’empreinte de `BelgeSecure-Library-Root.crt`, comparez-la à celle de l’écran d’administration, puis ajoutez uniquement le certificat public au magasin de confiance.

```powershell
New-NetFirewallRule -DisplayName 'Belge Secure Library HTTPS (LAN)' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 9443 -Profile Domain,Private -RemoteAddress '192.168.10.0/24'
$cert = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path 'BelgeSecure-Library-Root.crt').Path)
$sha = [Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($sha.ComputeHash($cert.RawData)).Replace('-', '')
$sha.Dispose()
```

```bash
sudo ufw allow from 192.168.10.0/24 to any port 9443 proto tcp
openssl x509 -in BelgeSecure-Library-Root.crt -noout -fingerprint -sha256
```

**Marche à suivre**

Sur l’écran récapitulatif, vérifiez les deux adresses HTTPS et les cinq dossiers. Téléchargez le fichier de connexion et installez après acceptation de la licence. Sous Windows, vérifiez les tâches Library dans la **Bibliothèque du Planificateur de tâches**.

Sous Linux, consultez les erreurs avec `sudo journalctl -u belge-secure-library.service -n 50 --no-pager`. Si vous avez choisi un certificat local, prenez le fichier public **root.crt** fourni par l’assistant. Après vérification de son empreinte, exécutez `Import-Certificate -FilePath (Resolve-Path root.crt).Path -CertStoreLocation Cert:\LocalMachine\Root` dans PowerShell en tant qu’administrateur sur le poste Office.

Faites de même pour la racine publique vérifiée du service d’identité si elle diffère. Répétez les deux contrôles HTTPS. Pour l’exercice, choisissez la MFA à chaque connexion dans **Administration → Sécurité de connexion**.

Enregistrez l’authentificateur dans une deuxième session et vérifiez le code à la connexion suivante avant de fermer la session initiale.

Si Library utilise un certificat local, l’administrateur d’identité ajoute le certificat racine public de Library en PEM dans l’attribut bsecure.library.ca du realm avant d’activer la MFA. Vérifiez que bsecure.library.origin correspond à l’adresse HTTPS de Library dans le fichier de connexion.

À la fin de l’installation Linux, l’option de configuration du démarrage peut enregistrer et démarrer un nouveau service. Si le réglage de certificat ci-dessous est nécessaire, placez l’unité et ajoutez le réglage avant de la démarrer. Les commandes suivantes donnent au service installé la confiance requise.

```bash
sudo systemctl edit belge-secure-library.service
```

```ini
[Service]
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now belge-secure-library.service
```

**Associer l’application d’authentification**

Après avoir appliqué la politique, connectez-vous dans une nouvelle session. Lors de la première association, scannez le QR code avec votre authentificateur. Saisissez le code à six chiffres et nommez l’appareil si demandé. Gardez le QR code, la clé de configuration et les codes privés. Déconnectez-vous puis ouvrez une nouvelle session avec votre mot de passe et un code actuel. Vérifiez la politique sélectionnée dans **Sécurité de connexion**.

[![Champs de première association de l’authentificateur](images/installation-handbook/windows-mfa-enroll-fr.png)](images/installation-handbook/windows-mfa-enroll-fr.png)

[![MFA à chaque connexion](images/installation-handbook/windows-mfa-fr.png)](images/installation-handbook/windows-mfa-fr.png)

### 5. Ouvrir et enregistrer dans Office

#### Connecter Office pour la première fois

Ces étapes s’appliquent à Office Alpha 1 et à Library 0.1.0 Alpha 1.

1. À la fin de l’installation, téléchargez le fichier de connexion Office. Suivez l’étape 4 pour vérifier l’accès HTTPS aux deux services depuis le poste Office. Avec un certificat local, installez la racine publique vérifiée par votre administrateur.
2. Dans Office, ouvrez **Mode de travail → Travailler en bibliothèque**. Ouvrez le JSON et reportez ses cinq valeurs dans les champs ci-dessous.

Sur l’ordinateur Office, ouvrez **Téléchargements** dans l’Explorateur de fichiers. Faites un clic droit sur `BelgeSecure-Library-Connection.json` et choisissez **Ouvrir avec → Bloc-notes** pour voir les valeurs à recopier dans Office.

| Clé JSON | Champ Office |
| --- | --- |
| `server` | **Adresse du serveur** |
| `issuer` | **Fournisseur d’identité** |
| `clientId` | **Identifiant client** |
| `audience` | **Audience** |
| `redirectUri` | **Adresse de retour** |

3. Choisissez **Se connecter dans le navigateur** et utilisez votre compte d’organisation. Suivez la demande de MFA si la politique l’exige.
4. Revenez dans Office, choisissez **Organisation** et **Espace partagé**, puis cliquez sur un document et vérifiez que son onglet s’ouvre.

#### Un collaborateur se connecte depuis un autre poste

[Guide d’utilisation](USER-GUIDE.md#library-another-computer-fr)

#### Premier administrateur et accès d’un nouveau collaborateur

L’assistant désigne le premier administrateur et propriétaire de l’organisation à partir du fournisseur d’identité et de l’ID saisis à l’étape **Premier administrateur Library**. L’ordre de connexion, l’accès au réseau et la possession du fichier ne confèrent aucun droit.

1. L’administrateur prépare le compte chez le fournisseur d’identité et copie l’**ID** de la fiche du collaborateur.
2. Associez cet ID dans Library via **Administration → Utilisateurs → Créer un utilisateur**.
3. Ajoutez le compte via **Bibliothèques → Membres de l’organisation → Ajouter un membre**.
4. Dans l’espace partagé, ouvrez **Gérer les accès → Ajouter un membre** et attribuez **Lecteur** ou **Éditeur**. Le lecteur peut ouvrir des documents et l’éditeur peut enregistrer dans Library.
5. Transmettez le JSON au collaborateur. Il suit les étapes de première connexion et vérifie que l’espace attribué est visible.

Un membre actif peut créer un espace personnel ou partagé avec les réglages par défaut et en devient propriétaire. Pour lister un espace existant, ouvrir un document ou le modifier, Library vérifie le compte actif, l’appartenance à l’organisation et le rôle dans l’espace.

[![Vue du membre de l’organisation avant l’attribution d’un rôle d’espace](images/installation-handbook/membership-no-access-fr.png)](images/installation-handbook/membership-no-access-fr.png)

[![Rôle Lecteur attribué par l’administrateur dans l’espace partagé](images/installation-handbook/membership-reader-grant-fr.png)](images/installation-handbook/membership-reader-grant-fr.png)

#### Quand la MFA apparaît

L’administrateur choisit la politique dans **Administration → Sécurité de connexion**. La demande apparaît dans le navigateur ouvert par Office. Si aucun authentificateur n’est inscrit, le navigateur demande son inscription.

- **MFA à chaque connexion** pour chaque connexion interactive.
- **MFA une fois par jour civil** une fois par utilisateur et par appareil selon le fuseau choisi.
- **MFA sur un nouvel appareil** une fois sur un nouveau poste, puis de nouveau si la confiance est révoquée ou si la clé locale de l’appareil disparaît.
- **Identifiant et mot de passe** sans deuxième facteur demandé par Library.

[![Demande du code MFA pendant la connexion à Office sur un autre ordinateur](images/installation-handbook/membership-mfa-fr.png)](images/installation-handbook/membership-mfa-fr.png)

[![DOCX ouvert dans Office après attribution du rôle Lecteur et validation MFA](images/installation-handbook/membership-office-open-fr.png)](images/installation-handbook/membership-office-open-fr.png)

<a name="notes-pdf-autosave-fr"></a>

#### Enregistrer automatiquement les documents Notes et PDF dans Library

[Guide d’utilisation](USER-GUIDE.md#notes-pdf-autosave-fr)

#### Retirer l’accès à un espace pendant une session active

[Guide d’utilisation](USER-GUIDE.md#library-remove-access-fr)

#### Attribution des accès Library

```mermaid
flowchart TD
  A["Premier administrateur désigné à l’installation"]
  B["Compte et ID chez le fournisseur d’identité"]
  C["Utilisateur Library actif"]
  D["Appartenance à l’organisation"]
  E["Rôle d’espace ou création de son espace"]
  F["Connexion Office et MFA selon la politique"]
  G["Opération autorisée sur un document"]
  A --> B --> C --> D --> E
  E --> G
  F --> G
```

#### Fonctionnement et stockage de Library

```mermaid
flowchart TD
  A["Poste Office"]
  B["Service d’identité"]
  C["Base d’identité · comptes, vérification du mot de passe, inscription MFA"]
  D["Serveur Library · contrôle de l’identité et du rôle"]
  E["Catalogue SQLite local · comptes associés, rôles, noms et révisions"]
  F["Dépôt documentaire · contenus et révisions chiffrés en Bsecure"]
  G["Clés protégées sur le serveur"]
  A --> B --> C
  A <--> D
  D --> E
  D <--> F
  G --> D
```

Le mot de passe et le deuxième facteur sont utilisés auprès du service d’identité. Library associe le fournisseur et l’ID à son compte local. Les permissions du système protègent le catalogue SQLite en service et les journaux d’activité. Bsecure chiffre les contenus au repos. Le dépôt peut résider à un emplacement distinct tandis que le catalogue reste sur le serveur Library. Après contrôle d’accès, le serveur peut déchiffrer le contenu géré et le transmettre à Office via HTTPS.

#### Vérifier le premier enregistrement

Dans l’espace partagé, ouvrez un DOCX d’essai, ajoutez une ligne distincte et enregistrez. Après confirmation, fermez puis rouvrez le document et vérifiez la ligne et la révision.

**Connexion Office par IP.** Reprenez dans le fichier de connexion les adresses et ports de Library et du service d’identité. Conservez l’**adresse de retour** locale du fichier, par exemple `http://127.0.0.1:54327/callback`. Elle ramène le navigateur vers Office sur le même ordinateur.

**Marche à suivre**

Créez un utilisateur d’essai dans le service d’identité. Associez son ID fournisseur via **Administration → Utilisateurs → Créer un utilisateur** dans Library. Créez un espace d’essai et accordez les droits de modification dans **Gérer les accès**.

Utilisez un autre compte pour tester le rôle de lecteur. Renseignez les valeurs du JSON dans Office. À votre retour du navigateur, choisissez l’organisation et l’espace d’essai.

Enregistrez deux fois le même DOCX avec un texte différent. Fermez puis rouvrez le document depuis l’espace. Vérifiez le dernier texte et les deux versions.

Le lecteur peut ouvrir, avec des droits de lecture uniquement.

Ouvrez un DOCX d’exemple déjà déposé dans Library. Dans Docs, ajoutez une ligne reconnaissable puis choisissez **Enregistrer**. Vérifiez le message de confirmation avec le nom du fichier dans la barre d’état d’Office. Une fois la sauvegarde terminée et le service d’essai connecté au dépôt séparé, rouvrez le document depuis l’espace. Vérifiez la présence de la ligne ajoutée.

**Vérifier le rôle Lecteur**

Ajoutez d’abord le compte comme **Membre** via **Bibliothèques → Membres de l’organisation → Ajouter un membre**. Ouvrez l’espace partagé et attribuez **Lecteur** dans **Gérer les accès → Ajouter un membre**. Connectez-vous à Office avec le compte lecteur et ouvrez le document. Une tentative d’enregistrement dans Library est refusée. Fermez l’onglet sans enregistrer et rouvrez le document depuis l’espace pour vérifier que sa version partagée est intacte.

[![Rôle Lecteur dans un espace partagé](images/installation-handbook/windows-reader-fr.png)](images/installation-handbook/windows-reader-fr.png)

[![Tentative d’enregistrement du lecteur dans Office](images/installation-handbook/windows-readonly-fr.png)](images/installation-handbook/windows-readonly-fr.png)

### 6. Tester une restauration

Choisissez un document que vous pouvez déjà ouvrir dans Office. Relevez son nom et sa révision. Terminez la sauvegarde dans l’administration Library et notez son identifiant. Restaurez dans un dépôt de test distinct. Connectez Office au service de test et comparez le contenu, la révision et le rôle d’accès du document restauré.

Lancez une sauvegarde dans **Administration → Sauvegardes**. Préparez aussi les copies de récupération des clés protégées et la sauvegarde du service d’identité. Gardez la phrase de récupération à part. Suivez le guide de récupération et restaurez vers une nouvelle destination isolée avec les clés correspondantes. Conservez le dépôt source. Rouvrez l’exemple dans Office et vérifiez le texte, la révision et les droits.

**En cas de blocage** — Vérifiez le nom du serveur et les certificats, puis l’émetteur, le secret API et l’ID utilisateur. Si un espace manque, vérifiez l’adhésion et le rôle. Conservez les clés et les dossiers de données si l’assistant s’arrête.

**Marche à suivre**

Ouvrez **Administration → Sauvegardes → Sauvegarder maintenant**, puis relevez l’identifiant quand l’historique indique **Terminée**. Conservez séparément la copie chiffrée de récupération de la clé et sa phrase secrète. Sauvegardez aussi, séparément, la base d’identité et la configuration HTTPS.

Dans **Restauration**, téléchargez le guide. Le responsable arrête le service d’essai, configure **directory** dans une configuration séparée vers une destination vide et isolée et rattache la clé à l’identité de service cible. Conservez le mot de passe du service Windows de production.

Sous Linux, utilisez les identifiants protégés du guide. Exécutez la commande ci-dessous depuis le dossier de l’application sous l’identité décrite. Démarrez uniquement le service d’essai.

Ouvrez les deux versions dans Office, contrôlez les rôles et le quota, puis consignez la date et l’identifiant.

Créez le **dossier parent** et donnez au compte de service cible le droit d’y écrire. Dans la copie de configuration, renseignez sous `directory` un sous-dossier **encore inexistant**. La commande de restauration le crée. Avec `DESTINATION_EXISTS`, préservez le dépôt présent et choisissez un autre nom. Sous Linux, ajoutez le dossier parent aux chemins accessibles en écriture dans `ReadWritePaths` de l’unité de restauration.

```text
node bin/library.cjs ABSOLUTE_RECOVERY_CONFIG_JSON restore ABSOLUTE_BACKUP_DIRECTORY
```

[![Sauvegarde du dépôt et état de fin](images/installation-handbook/04-backup-fr.png)](images/installation-handbook/04-backup-fr.png)

[![Restauration du dépôt seul](images/installation-handbook/06-recovery-fr.png)](images/installation-handbook/06-recovery-fr.png)

[![Document restauré dans Docs](images/installation-handbook/office-restored-fr.png)](images/installation-handbook/office-restored-fr.png)

**Restaurer le dépôt de documents sous Windows**

Sous Windows, exécutez la restauration avec l’identité de service autorisée à ouvrir la clé du dépôt. Pour un essai sur le même serveur, arrêtez le service de test et préservez le dépôt original. Choisissez une destination encore inexistante sous un dossier parent NTFS privé distinct. Ouvrez **Restauration** et dépliez la section consacrée au dépôt seul. Une fois le service relancé sur le dépôt restauré, rouvrez le document dans Office et vérifiez la ligne ajoutée avant la sauvegarde.

[![Sauvegarde du dépôt Windows terminée](images/installation-handbook/windows-backup-fr.png)](images/installation-handbook/windows-backup-fr.png)

[![Étapes de restauration du dépôt Windows](images/installation-handbook/windows-recovery-fr.png)](images/installation-handbook/windows-recovery-fr.png)

[![Document Windows restauré dans Docs](images/installation-handbook/windows-restored-fr.png)](images/installation-handbook/windows-restored-fr.png)

## Nederlands (BE)

Deze handleiding is bedoeld voor de beheerder die een nieuwe Library installeert. Wilt u Office verbinden met een bestaande Library, ga dan naar stap 5. Gebruik eerst oefendocumenten.

### 1. Bereid de server voor

Installeer Library en de identiteitsdienst op dezelfde computer. De Windows- en Linux-voorbeelden in deze handleiding gebruiken één server. Zorg voor beheerderstoegang en kies de installatiemappen. Office kan verbinding maken vanaf de server of vanaf een andere computer in het netwerk.

**Een publieke domeinnaam is optioneel.** Library gebruikt een aparte identiteitsdienst voor aanmelding en MFA. In deze versie is dat Keycloak. Een `realm` omvat de eigen gebruikers en aanmeldinstellingen van Library binnen die dienst.

1. **Zoek het lokale IPv4-adres van de server.** Voer op Windows `ipconfig /all` uit en lees het IPv4-adres, de standaardgateway en het fysieke adres van de actieve Ethernet- of wifi-adapter. Gebruik op Linux `ip -br -4 addr show up` voor het IP-adres, `ip route show default` voor de interface en `ip link show INTERFACE` voor het MAC-adres. Sla virtuele en VPN-adapters over. Op een andere pc verwijst `127.0.0.1` naar die pc zelf.
2. **Reserveer het adres.** Open op de router of DHCP-server **DHCP-reservering** of **Statische lease** en koppel de IP aan het MAC-adres. Gebruik het vaste adres dat uw netwerkbeheerder eventueel heeft toegewezen. Maak opnieuw verbinding en controleer of hetzelfde IPv4-adres terugkomt.
3. **Noteer beide adressen.** Het IP-adres en de DNS-naam hieronder zijn voorbeelden. Gebruik in beide adressen het vaste lokale IP-adres of de DNS-naam van uw server. Library luistert op poort `9443` en de identiteitsdienst op poort `8443`. Kiest u voor twee servers, gebruik dan het eigen adres van elke dienst.

| Opstelling | HTTPS-adres van Library | Identiteitsuitgever |
| --- | --- | --- |
| Eén server · privé-IP | `https://192.168.10.20:9443` | `https://192.168.10.20:8443/realms/belge-library` |
| Eén server · DNS-naam | `https://library.example:9443` | `https://library.example:8443/realms/belge-library` |


De serverbeheerder installeert Library. De beheerder van de identiteitsdienst maakt het identiteitsrealm klaar. De eerste Library-beheerder is een gebruiker in dat realm. Setup maakt de twee Windows-serviceaccounts aan. Voor Linux maakt u vooraf een serviceaccount zonder beheerdersrechten.

Kies afzonderlijke nieuwe locaties voor programma, configuratie, lokale catalogus, beschermde sleutels en back-ups. Gebruik op Windows het voorgestelde ProgramData-pad of een map op lokaal NTFS waar gewone gebruikers geen schrijfrechten hebben. De catalogus blijft lokaal. Controleer de versie van de identiteitsdienst in `identity/policy-provider/manifest.json`. Plaats de meegeleverde JAR in `providers/` en de thema’s in `themes/`. Bouw Keycloak opnieuw of herstart volgens uw installatiemethode. [Keycloak-uitbreidingen](https://www.keycloak.org/server/configuration-provider)

Installeert u de identiteitsdienst voor het eerst, installeer die dan op de Library-server met een permanente databank, een HTTPS-adres en een eerste beheerder van de identiteitsdienst. Controleer of u de beheerconsole kunt openen voordat u Library installeert. [Keycloak installeren](https://www.keycloak.org/server/configuration) · [Installatie in een container](https://www.keycloak.org/server/containers)

**Zo voert u dit uit**

Voer in de downloadmap `Get-FileHash .\BelgeSecure-Library-0.1.0-Alpha1-Windows-x64.zip -Algorithm SHA256` uit op Windows of `sha256sum BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` op Linux. Vergelijk met de bijbehorende regel in SHA256SUMS.txt. Vraag het adres van de beheerconsole, rechten om een realm te maken en zo nodig het openbare rootcertificaat.

Pas het voorbeeld hieronder aan voor een nieuwe Linux-identiteitsdienst. Voorzie een lege permanente PostgreSQL-database en een account dat alleen die database mag gebruiken. Controleer uw beheerdersaanmelding op https://192.168.10.20:8443/admin/.

Pas het voorbeeld in conf/keycloak.conf aan. Geef de databasereferenties door via de beveiligde serviceomgeving. Bouw en start de dienst nadat extensie en thema’s op hun plaats staan. `KC_DB_USERNAME` / `KC_DB_PASSWORD`. [Eerste beheerdersaccount](https://www.keycloak.org/server/bootstrap-admin-recovery)

```ini
# conf/keycloak.conf
db=postgres
db-url=jdbc:postgresql://db.internal.example:5432/keycloak
hostname=https://192.168.10.20:8443
https-port=8443
https-certificate-file=/etc/identity/tls/server.crt
https-certificate-key-file=/etc/identity/tls/server.key
```

Geef bij een nieuwe instantie vóór de eerste start de gevraagde naam en het wachtwoord van de tijdelijke beheerder op. Meld u aan, maak een permanente beheerder aan en verwijder het tijdelijke account.

```bash
./bin/kc.sh build --db=postgres
./bin/kc.sh bootstrap-admin user --optimized
./bin/kc.sh start --optimized
```

### 2. Open de installatiewizard

Start de installatie vanuit de uitgepakte map. De Library-wizard opent in de browser. Kies eerst de mappen en vul daarna de twee voorbereide adressen in bij **Verbinding**. Download de identiteitsinstellingen, laat de wizard openstaan en gebruik een apart tabblad voor de identiteitsconsole.

**Windows** — Pak de volledige ZIP uit en open `Start-Setup.cmd`. Kies automatische beschermde accounts. Laat het veld voor een bestaande installatie leeg.

**Linux** — Pak het archief uit en voer `sudo sh -c 'umask 022; exec ./start-setup.sh'` uit in de uitgepakte map. Open de eenmalige URL uit de terminal in een browser op de server. Gebruik op afstand een geauthenticeerde SSH-tunnel naar dezelfde loopbackpoort. Deel het HTTP-adres van de wizard niet op het netwerk.

Vul de mappen in. Geef bij **Verbinding** het HTTPS-adres van Library en de volledige identiteitsuitgever met het realm op. Laat een lokaal certificaat voor het adres maken of importeer een passend certificaat met privésleutel.

**IP-voorbeeld in de wizard.** Gebruik `https://192.168.10.20:9443` als HTTPS-adres van Library, `0.0.0.0` als luisteradres voor Office op het lokale netwerk en `9443` als poort. Office verbindt met `https://192.168.10.20:9443`. De identiteitsuitgever is `https://192.168.10.20:8443/realms/belge-library` en het realm `belge-library`. Een lokaal certificaat dekt de Library-IP. Een geïmporteerd certificaat moet de IP als **IP-adres** in de SAN opnemen. Het certificaat van de identiteitsdienst moet haar eigen adres dekken.

**Zo voert u dit uit**

Klik in Windows met rechts op het zipbestand, kies **Alles uitpakken** en open `Start-Setup.cmd`. Voer op Linux `tar -xzf BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` uit. Geeft `getent passwd belge-library` geen account terug, maak het aan met `sudo useradd --system --no-create-home --shell /usr/sbin/nologin belge-library`.

Voer in de uitgepakte map `sudo sh -c 'umask 022; exec ./start-setup.sh'` uit. Geef de vijf aparte bestemmingen hieronder op. In Windows kunt u de voorgestelde nieuwe paden behouden.

Controleer de koppeling van een aparte back-upschijf. Vul bij **Verbinding** de twee HTTPS-adressen in. Behoud desktopclient, API-doelgroep en terugkeeradres.

Download de identiteitsinstellingen en laat het scherm open.

- Toepassing — `/opt/belge-library`
- Opslag — `/var/lib/belge-library`
- Configuratie — `/etc/belge-library`
- Beveiligde sleutels — `/var/lib/belge-library-keys`
- Back-up — `/srv/belge-library-backups`
- Serviceaccount — `belge-library`

De Linux-opdracht stelt het masker voor nieuwe bestanden alleen voor de installatiesessie in. Door een te strikt masker kan het serviceaccount de configuratie of het openbare lokale certificaat mogelijk niet lezen. Als de installatie is gestopt, bewaar dan het foutbericht en gebruik nieuwe bestemmingsmappen voor de volgende poging.

Verifieer eerst de openbare root als de identiteitsdienst een privaat certificaat gebruikt. Importeer die op Windows vóór de servicestart in Lokale computer → Vertrouwde basiscertificeringsinstanties op de server. Plaats het PEM-bestand uit het voorbeeld hieronder op Linux op een vaste plek die leesbaar is voor het serviceaccount. Gebruik de hostnaam of het IP-adres uit het certificaat.

```bash
sudo install -m 0644 ./identity-root.crt /etc/ssl/certs/belge-library-identity-root.pem
sudo env NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem sh -c 'umask 022; exec ./start-setup.sh'
```

[![Windows-opslag en automatische beveiligde accounts](images/installation-handbook/00-windows-setup-nl.png)](images/installation-handbook/00-windows-setup-nl.png)

[![Opslagbestemmingen op Linux](images/installation-handbook/01-install-nl.png)](images/installation-handbook/01-install-nl.png)

[![HTTPS- en identiteitsverbinding via een vast IP-adres](images/installation-handbook/02-connection-nl.png)](images/installation-handbook/02-connection-nl.png)

### 3. Maak het eerste account aan bij de identiteitsdienst

Gebruik het gedownloade bestand in de identiteitsconsole. Haal in de nieuwe realm de **ID** uit de gebruikersfiche en het clientgeheim uit **Credentials** van de API-client. Keer terug naar **Verbinding** en kies **Identiteitsprovider controleren**. Kies **Volgende** zodra de aanmeldingsgegevens zijn gecontroleerd en vul de beheerdersgegevens in.

Download bij **Verbinding** het bestand `BelgeSecure-Library-Identity.json`. Importeer het in de beheerconsole als een nieuw realm dat alleen voor Library dient. Behoud bestaande realms. [Realm importeren in Keycloak](https://www.keycloak.org/server/importExport)

Maak in dat realm via **Users → Add user** de eerste beheerder aan. Stel het wachtwoord in onder **Credentials** en kopieer de vaste gebruikers-**ID**. Haal via **Clients → vertrouwelijke API-client → Credentials** het clientgeheim op. De ID van die client komt overeen met **Doelgroep** in de wizard. Bij de standaardinstellingen is dit doorgaans `belge-library-api`. Controleer de identiteitsdienst vanuit de wizard en geef de beheerdersnaam, organisatie, gebruikers-ID en het API-geheim op. Geef het geheim alleen aan de setup op de server.

**Zo voert u dit uit**

Open in de identiteitsconsole **Manage realms → Create realm**. Selecteer onder **Resource file** het JSON-bestand uit de wizard. Kies **Create** zodra de realmnaam is ingevuld en open de aangemaakte realm.

Maak via **Users → Add user** een actief account. Stel het wachtwoord in met **Credentials → Set password**. Met **Temporary** moet de gebruiker het bij de eerste aanmelding wijzigen.

Kopieer **ID** uit de gebruikersdetails en het geheim uit **Credentials** van de API-client naar de bijbehorende velden. Voer de providercontrole uit. Werkt Discovery alleen op het werkstation, controleer dan het netwerk en certificaatvertrouwen op de Library-server.

[![Velden voor de eerste Library-beheerder](images/installation-handbook/03-administrator-nl.png)](images/installation-handbook/03-administrator-nl.png)

### 4. Rond de installatie af

Aanvaard de licentie en kies **Installeren**. Vraagt Windows toestemming, kies dan **Ja** voor dit installatieprogramma en keer terug naar de browser. Volg onder Linux de stappen voor de service hieronder. Open het beheerpaneel zodra Library draait. Download dan het Office-verbindingsbestand en neem het mee naar de Office-computer.

**Bereid eerst het netwerk en het certificaatvertrouwen voor.** Test de TCP-poorten vanaf de Office-computer. Als een poort geblokkeerd is, gebruik dan de firewallregel hieronder met het bereik van uw eigen netwerk. Koos u een lokaal certificaat, gebruik dan **Vertrouwenscertificaat downloaden** op het laatste scherm om `BelgeSecure-Library-Root.crt` op te halen. Vergelijk de SHA-256-vingerafdruk met de waarde in de wizard. Open het bestand in Windows en kies **Certificaat installeren → Lokale computer → Vertrouwde basiscertificeringsinstanties**. Doe dit als beheerder op de betrokken Windows-computers. Voer daarna de HTTPS-controles uit en open het beheerpaneel.

Controleer de instellingen en download `BelgeSecure-Library-Connection.json`. Lees de licentie. Geef op Windows beheerdersgoedkeuring voor deze installatie en wacht tot de server klaar is. Controleer op Linux het account, de paden en de beveiligde referenties van de gegenereerde `belge-secure-library.service`. Kopieer bij een nieuwe installatie de unit naar `/etc/systemd/system/` en voer `sudo systemctl daemon-reload` en `sudo systemctl enable --now belge-secure-library.service` uit. Controleer `systemctl status belge-secure-library.service`. Bekijk een bestaande unit vóór u die vervangt.

Open `https://SERVER:POORT/manage/` en meld u aan met de eerste Library-beheerder. Vergelijk bij een lokale CA via een vertrouwd kanaal de vingerafdruk van het openbare rootcertificaat. Nieuwe installaties starten zonder MFA. Kies en test het beleid via **Beheer → Aanmeldbeveiliging** vóór u collega’s toegang geeft.

**Controleer vanaf een andere Office-computer.** Voer de PowerShell-regels apart uit met uw eigen adressen en poorten. De poortcontrole moet `TcpTestSucceeded: True` tonen. Controleer `service` in het Library-antwoord en de exacte `issuer` in het identiteitsantwoord. Controleer bij problemen adres, luisterpoort en firewallregel voor uw lokale netwerk. Vergelijk de SHA-256-vingerafdruk van het openbare rootcertificaat voor u het vertrouwt. Open hier `https://192.168.10.20:9443/manage/`.

```powershell
Test-NetConnection 192.168.10.20 -Port 9443
Test-NetConnection 192.168.10.20 -Port 8443
Invoke-RestMethod 'https://192.168.10.20:9443/_library/ready'
Invoke-RestMethod 'https://192.168.10.20:8443/realms/belge-library/.well-known/openid-configuration' | Select-Object -ExpandProperty issuer
```

**Firewall en certificaat.** Vervang `192.168.10.0/24` door uw werkelijke lokale subnet. Voer de Windows-regel uit als beheerder op de Library-server. Gebruik op Linux de opdracht alleen als de server UFW gebruikt. Pas indien nodig de overeenkomstige regel op de identiteitsserver toe voor poort `8443`. Bereken de vingerafdruk van `BelgeSecure-Library-Root.crt`, vergelijk die met het beheerscherm en voeg alleen het openbare rootcertificaat toe aan het vertrouwensarchief.

```powershell
New-NetFirewallRule -DisplayName 'Belge Secure Library HTTPS (LAN)' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 9443 -Profile Domain,Private -RemoteAddress '192.168.10.0/24'
$cert = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path 'BelgeSecure-Library-Root.crt').Path)
$sha = [Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($sha.ComputeHash($cert.RawData)).Replace('-', '')
$sha.Dispose()
```

```bash
sudo ufw allow from 192.168.10.0/24 to any port 9443 proto tcp
openssl x509 -in BelgeSecure-Library-Root.crt -noout -fingerprint -sha256
```

**Zo voert u dit uit**

Controleer beide HTTPS-adressen en vijf paden in het overzicht. Download het Office-verbindingsbestand, aanvaard de licentie en installeer. Controleer de Library-taken in **Taakplannerbibliotheek** op Windows.

Lees Linux-fouten met `sudo journalctl -u belge-secure-library.service -n 50 --no-pager`. Neem bij lokale HTTPS het openbare bestand **root.crt** uit de wizard. Controleer de vingerafdruk en voer op de Office-pc in PowerShell als beheerder `Import-Certificate -FilePath (Resolve-Path root.crt).Path -CertStoreLocation Cert:\LocalMachine\Root` uit.

Herhaal voor een andere geverifieerde openbare root van de identiteitsdienst. Herhaal beide HTTPS-controles. Kies voor de oefening bij **Beheer → Aanmeldbeveiliging** MFA bij elke aanmelding.

Koppel de authenticator in een tweede browsersessie en gebruik een code bij de volgende aanmelding voordat u de eerste sessie sluit.

Gebruikt Library een lokaal certificaat, laat de identiteitsbeheerder dan vóór het inschakelen van MFA het openbare Library-rootcertificaat in PEM toevoegen aan het realm-attribuut bsecure.library.ca. Controleer of bsecure.library.origin overeenkomt met het Library-HTTPS-adres in het verbindingsbestand.

Na de Linux-installatie kan de optie voor opstartconfiguratie een nieuwe service registreren en starten. Als de certificaatinstelling hieronder nodig is, plaats dan de service-eenheid en voeg eerst de instelling toe. Met de onderstaande opdrachten vertrouwt de geïnstalleerde dienst het certificaat van de identiteitsdienst.

```bash
sudo systemctl edit belge-secure-library.service
```

```ini
[Service]
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now belge-secure-library.service
```

**De authenticator voor het eerst koppelen**

Meld u na het toepassen van het beleid in een nieuwe browsersessie aan. Koppel de authenticator de eerste keer met de QR-code op het scherm. Geef de gegenereerde zescijferige code en zo nodig een apparaatnaam op. Hou de QR-code, installatiesleutel en verificatiecode privé. Meld u af en open een nieuwe sessie met uw wachtwoord en een actuele code. Controleer het gekozen beleid onder **Aanmeldbeveiliging**.

[![Velden voor de eerste authenticatorkoppeling](images/installation-handbook/windows-mfa-enroll-nl.png)](images/installation-handbook/windows-mfa-enroll-nl.png)

[![MFA bij elke aanmelding](images/installation-handbook/windows-mfa-nl.png)](images/installation-handbook/windows-mfa-nl.png)

### 5. Sla een proefdocument op vanuit Office

#### Office voor het eerst verbinden

Deze stappen gelden voor Office Alpha 1 en Library 0.1.0 Alpha 1.

1. Download na de installatie het Office-verbindingsbestand. Controleer vanaf de Office-computer beide HTTPS-verbindingen uit stap 4. Installeer bij een lokaal certificaat het door de beheerder geverifieerde openbare rootcertificaat.
2. Open **Werkwijze → Werken in bibliotheek** in Office. Open de JSON en vul de vijf waarden in volgens de tabel hieronder.

Open op de Office-computer **Downloads** in Verkenner. Klik met de rechtermuisknop op `BelgeSecure-Library-Connection.json` en kies **Openen met → Kladblok** om de waarden voor Office te bekijken.

| JSON-sleutel | Office-veld |
| --- | --- |
| `server` | **Serveradres** |
| `issuer` | **Identiteitsprovider** |
| `clientId` | **Client-ID** |
| `audience` | **Doelgroep** |
| `redirectUri` | **Terugkeeradres** |

3. Kies **Aanmelden in browser** en gebruik uw organisatieaccount. Voltooi een MFA-controle als het beleid die vraagt.
4. Keer terug naar Office en kies de **Organisatie** en **Gedeelde ruimte**. Klik op een document en controleer of het tabblad opent.

#### Een bestaande medewerker verbindt een andere computer

[Gebruikersgids](USER-GUIDE.md#library-another-computer-nl)

#### Eerste beheerder en toegang voor een nieuwe medewerker

De wizard wijst de eerste beheerder en organisatie-eigenaar aan met de identiteitsprovider en gebruikers-ID van **Eerste Library-beheerder**. Dit gebeurt bij de installatie. Aanmeldvolgorde, netwerktoegang en het verbindingsbestand geven geen beheer- of ledenrechten.

1. De beheerder maakt het account bij de identiteitsdienst klaar en kopieert de **ID** uit de gebruikersfiche.
2. Koppel de ID in Library via **Beheer → Gebruikers → Gebruiker toevoegen**.
3. Voeg het account toe via **Bibliotheken → Organisatieleden → Lid toevoegen**.
4. Kies in de gedeelde ruimte **Toegang beheren → Lid toevoegen**. Geef de rol **Lezer** of **Bewerker**. Een lezer kan documenten openen. Een bewerker kan wijzigingen opslaan in Library.
5. Geef het JSON-bestand aan de medewerker. Die volgt de eerste verbindingsstappen en controleert de toegewezen ruimte.

Een actief organisatielid kan met de standaardinstellingen een persoonlijke of gedeelde ruimte maken en wordt eigenaar. Library controleert het actieve account, lidmaatschap en de ruimterol voordat een bestaande ruimte wordt getoond of een document wordt geopend of opgeslagen.

[![Weergave voor het organisatielid vóór toewijzing van een ruimterol](images/installation-handbook/membership-no-access-nl.png)](images/installation-handbook/membership-no-access-nl.png)

[![De beheerder wijst de rol Lezer toe in de gedeelde ruimte](images/installation-handbook/membership-reader-grant-nl.png)](images/installation-handbook/membership-reader-grant-nl.png)

#### Wanneer MFA verschijnt

De beheerder kiest het beleid in **Beheer → Aanmeldbeveiliging**. Een gevraagde controle verschijnt in de browser die Office opent. Als er nog geen authenticator is geregistreerd, vraagt de browser om registratie.

- **MFA bij elke aanmelding** bij elke interactieve aanmelding.
- **MFA eenmaal per kalenderdag** per gebruiker en apparaat in de gekozen tijdzone.
- **MFA op een nieuw apparaat** eenmaal op een nieuwe computer en opnieuw als vertrouwen wordt ingetrokken of de lokale apparaatsleutel verloren gaat.
- **Gebruikersnaam en wachtwoord** zonder tweede factor vanuit Library.

[![MFA-code bij aanmelding in Office op een andere computer](images/installation-handbook/membership-mfa-nl.png)](images/installation-handbook/membership-mfa-nl.png)

[![DOCX geopend in Office na de toekenning van de rol Lezer en MFA](images/installation-handbook/membership-office-open-nl.png)](images/installation-handbook/membership-office-open-nl.png)

<a name="notes-pdf-autosave-nl"></a>

#### Notes- en PDF-documenten automatisch opslaan in Library

[Gebruikersgids](USER-GUIDE.md#notes-pdf-autosave-nl)

#### Toegang tot een ruimte intrekken tijdens een actieve sessie

[Gebruikersgids](USER-GUIDE.md#library-remove-access-nl)

#### Library-lidmaatschap en toegang

```mermaid
flowchart TD
  A["Bij installatie gekozen eerste beheerder"]
  B["Account en ID bij de identiteitsdienst"]
  C["Actieve Library-gebruiker"]
  D["Organisatielidmaatschap"]
  E["Ruimterol of eigen ruimte aanmaken"]
  F["Office-aanmelding en MFA volgens beleid"]
  G["Toegestane documentbewerking"]
  A --> B --> C --> D --> E
  E --> G
  F --> G
```

#### Werking en opslag van Library

```mermaid
flowchart TD
  A["Office-computer"]
  B["Identiteitsdienst"]
  C["Identiteitsdatabase · accounts, wachtwoordcontrole, MFA-registratie"]
  D["Library-server · controle van identiteit en ruimterol"]
  E["Lokale SQLite-catalogus · gebruikerskoppelingen, rollen, namen en versies"]
  F["Documentopslag · met Bsecure versleutelde inhoud en versies"]
  G["Beveiligde sleutels op de server"]
  A --> B --> C
  A <--> D
  D --> E
  D <--> F
  G --> D
```

Het wachtwoord en de tweede factor worden gebruikt bij de identiteitsdienst. Library koppelt de provider en gebruikers-ID aan een lokaal account. Besturingssysteemrechten beschermen de actieve SQLite-catalogus en activiteitslogboeken. Bsecure versleutelt opgeslagen documentinhoud. Documentopslag kan op een aparte locatie staan terwijl de catalogus op de Library-server blijft. De server kan beheerde inhoud na de toegangscontrole ontsleutelen en via HTTPS aan Office leveren.

#### Controleer de eerste opslag

Open een proef-DOCX uit de gedeelde ruimte, voeg een herkenbare regel toe en sla op. Sluit het tabblad na de bevestiging, open het document opnieuw en controleer de regel en versie.

**Office verbinden via IP.** Neem adressen en poorten van Library en de identiteitsdienst over uit het verbindingsbestand. Behoud het lokale **Retouradres** uit dat bestand, bijvoorbeeld `http://127.0.0.1:54327/callback`. De browser keert via dit adres terug naar Office op dezelfde computer.

**Zo voert u dit uit**

Maak bij de identiteitsdienst een testgebruiker. Koppel de provider-ID in Library via **Beheer → Gebruikers**. Maak een testruimte, open **Toegang beheren** en ken schrijfrechten toe.

Probeer de lezersrol met een apart account. Vul de waarden uit het JSON-bestand in Office in. Ga na de browseraanmelding terug naar Office en kies de organisatie en de testruimte.

Sla hetzelfde DOCX-bestand tweemaal op met verschillende tekst. Sluit het tabblad en open het document opnieuw vanuit de ruimte. Controleer de recentste tekst en beide versies.

Bevestig dat de lezer kan openen en geen wijzigingen in Library mag opslaan.

Open een DOCX-voorbeeld dat al in Library staat. Voeg in Docs herkenbare tekst toe en kies **Opslaan**. Controleer het bevestigingsbericht samen met de bestandsnaam in de Office-statusbalk. Open het document opnieuw vanuit de gedeelde ruimte zodra de back-up klaar is en de testservice de aparte opslag gebruikt. Controleer of de toegevoegde regel zichtbaar is.

**De lezersrol controleren**

Voeg het account eerst als **Lid** toe via **Bibliotheken → Organisatieleden → Lid toevoegen**. Open de gedeelde ruimte en geef via **Toegang beheren → Lid toevoegen** de rol **Lezer**. Meld u in Office aan als lezer en open het document. Een poging om een proefwijziging in Library op te slaan wordt geweigerd. Sluit het tabblad zonder op te slaan en open het document opnieuw vanuit de ruimte om de gedeelde versie te controleren.

[![Lezersrol in een gedeelde ruimte](images/installation-handbook/windows-reader-nl.png)](images/installation-handbook/windows-reader-nl.png)

[![Opslagpoging van de lezer in Office](images/installation-handbook/windows-readonly-nl.png)](images/installation-handbook/windows-readonly-nl.png)

### 6. Test herstel vanuit de eerste back-up

Kies een document dat u al in Office kunt openen en noteer de naam en versie. Rond de back-up af in Library-beheer en bewaar de back-up-ID. Herstel naar een aparte testopslag. Verbind Office met de testservice en vergelijk de inhoud, versie en toegangsrol van hetzelfde document.

Start een back-up via **Beheer → Back-ups**. Plan ook herstelkopieën van de beschermde sleutels en een back-up van de identiteitsdienst. Bewaar de herstelzin apart. Volg de herstelgids en herstel met de overeenkomstige sleutels naar een nieuwe, geïsoleerde locatie. Bewaar de oorspronkelijke opslag. Open het herstelde document in Office en controleer inhoud, versie en rechten.

**Probleem onderweg** — Controleer servernaam en certificaatvertrouwen, daarna de issuer, het API-geheim en de gebruikers-ID. Als een ruimte ontbreekt, controleer het lidmaatschap en de rol. Laat gegevens en sleutels staan als setup stopt.

**Zo voert u dit uit**

Open **Beheer → Back-ups → Nu back-up maken**. Wacht op **Voltooid** en noteer de back-up-ID. Bewaar de versleutelde sleutelherstelkopie en wachtzin apart.

Maak ook afzonderlijke back-ups van de identiteitsdatabase en HTTPS-configuratie. Download de handleiding in **Herstel**. Laat de herstelverantwoordelijke de testservice stoppen, **directory** in een aparte configuratie op een lege geïsoleerde bestemming zetten en de sleutel binden aan de doelidentiteit.

Behoud het wachtwoord van de actieve Windows-service. Gebruik onder Linux de beveiligde referenties uit de handleiding. Voer het voorbeeldcommando uit vanuit de geïnstalleerde toepassingsmap met de beschreven identiteit.

Start alleen de testservice. Open beide versies in Office, controleer rollen en quota en noteer datum en back-up-ID.

Maak de **bovenliggende map** van het hersteldoel en geef het serviceaccount schrijfrechten. Zet in de configuratiekopie `directory` op een submap die **nog niet bestaat**. De herstelopdracht maakt die aan. Gebruik bij `DESTINATION_EXISTS` een nieuwe submapnaam en bewaar de bestaande opslag. Voeg op Linux de bovenliggende map toe aan de schrijfbare paden in `ReadWritePaths` van de hersteleenheid.

```text
node bin/library.cjs ABSOLUTE_RECOVERY_CONFIG_JSON restore ABSOLUTE_BACKUP_DIRECTORY
```

[![Back-up van de documentopslag en voltooiingsstatus](images/installation-handbook/04-backup-nl.png)](images/installation-handbook/04-backup-nl.png)

[![Alleen de documentopslag herstellen](images/installation-handbook/06-recovery-nl.png)](images/installation-handbook/06-recovery-nl.png)

[![Hersteld document in Docs](images/installation-handbook/office-restored-nl.png)](images/installation-handbook/office-restored-nl.png)

**De Windows-documentopslag herstellen**

Voer herstel onder Windows uit als de bevoegde service-identiteit die de opslagsleutel kan openen. Stop voor een test op dezelfde host de testservice en bewaar de oorspronkelijke opslag. Kies een nog niet bestaande doelmap onder een aparte private NTFS-map. Open **Herstel** en klap het gedeelte voor enkel de documentopslag open. Open het document opnieuw in Office zodra de service de herstelde opslag gebruikt. Controleer de regel die vóór de back-up is toegevoegd.

[![Windows-back-up voltooid](images/installation-handbook/windows-backup-nl.png)](images/installation-handbook/windows-backup-nl.png)

[![Herstelstappen voor de Windows-opslag](images/installation-handbook/windows-recovery-nl.png)](images/installation-handbook/windows-recovery-nl.png)

[![Hersteld Windows-document in Docs](images/installation-handbook/windows-restored-nl.png)](images/installation-handbook/windows-restored-nl.png)

## Deutsch

Dieses Handbuch richtet sich an die Administration einer neuen Library. Für die Office-Verbindung zu einem vorhandenen Server gehen Sie direkt zu Schritt 5. Beginnen Sie mit Beispieldokumenten.

### 1. Adressen, Konten und Speicher vorbereiten

Installieren Sie Library und den Identitätsdienst auf demselben Rechner. Die Windows- und Linux-Beispiele in diesem Handbuch verwenden einen Server. Bereiten Sie den Administratorzugang und die Installationsordner vor. Office kann sich vom Server oder von einem anderen Rechner im Netzwerk aus verbinden.

**Eine öffentliche Domain ist optional.** Library verwendet einen getrennten Identitätsdienst für Anmeldung und MFA. In dieser Version ist das Keycloak. Ein `Realm` ist der eigene Bereich für Library-Konten und Anmeldeeinstellungen in diesem Dienst.

1. **Ermitteln Sie die LAN-IPv4-Adresse des Servers.** Führen Sie unter Windows `ipconfig /all` aus und lesen Sie IPv4-Adresse, Standardgateway und physische Adresse des aktiven Ethernet- oder WLAN-Adapters ab. Nutzen Sie unter Linux `ip -br -4 addr show up` für die Adresse, `ip route show default` für die Schnittstelle und `ip link show SCHNITTSTELLE` für deren MAC-Adresse. Überspringen Sie virtuelle und VPN-Adapter. Auf einem anderen Rechner verweist `127.0.0.1` auf diesen Rechner selbst.
2. **Reservieren Sie die Adresse.** Öffnen Sie im Router oder DHCP-Server **DHCP-Reservierung** oder **Statische Zuordnung** und verknüpfen Sie IP- und MAC-Adresse. Wurde eine statische IP-Adresse vom Netzwerkteam vergeben, verwenden Sie diese. Verbinden Sie den Server neu und prüfen Sie, ob dieselbe IPv4-Adresse angezeigt wird.
3. **Notieren Sie beide Adressen.** Die IP-Adresse und der DNS-Name unten sind Beispiele. Verwenden Sie in beiden Adressen die feste lokale IP-Adresse oder den DNS-Namen Ihres Servers. Library verwendet Port `9443`, der Identitätsdienst Port `8443`. Wenn Sie zwei Server einsetzen, verwenden Sie die jeweilige Adresse des Dienstes.

| Variante | Library-HTTPS-Adresse | Identitätsaussteller |
| --- | --- | --- |
| Ein Server · private IP | `https://192.168.10.20:9443` | `https://192.168.10.20:8443/realms/belge-library` |
| Ein Server · DNS-Name | `https://library.example:9443` | `https://library.example:8443/realms/belge-library` |


Die Serveradministration richtet Library ein, die Administration des Identitätsdienstes den Realm. Das erste Library-Administratorkonto ist ein Benutzer dieses Realms. Das Setup erstellt zwei Windows-Dienstkonten. Unter Linux wird ein eigenes Dienstkonto ohne Administratorrechte vorbereitet.

Wählen Sie getrennte neue Ziele für Programm, Konfiguration, lokalen Katalog, geschützte Schlüssel und Sicherungen. Verwenden Sie unter Windows den vorgeschlagenen ProgramData-Pfad oder einen lokalen NTFS-Ordner ohne Schreibzugriff für Standardbenutzer. Der Katalog bleibt lokal. Prüfen Sie die Version des Identitätsdienstes in `identity/policy-provider/manifest.json`. Legen Sie die mitgelieferte JAR-Datei in `providers/` und die Themes in `themes/` ab. Bauen Sie Keycloak neu oder starten Sie es entsprechend Ihrer Installation neu. [Keycloak-Provider einrichten](https://www.keycloak.org/server/configuration-provider)

Falls der Identitätsdienst noch fehlt, installieren Sie ihn auf dem Library-Server mit dauerhafter Datenbank, HTTPS-Adresse und einem ersten Administratorkonto des Identitätsdienstes ein. Prüfen Sie den Zugriff auf die Administrationskonsole, bevor Sie Library einrichten. [Keycloak installieren](https://www.keycloak.org/server/configuration) · [Container-Installation](https://www.keycloak.org/server/containers)

**Vorgehen**

Führen Sie im Download-Ordner `Get-FileHash .\BelgeSecure-Library-0.1.0-Alpha1-Windows-x64.zip -Algorithm SHA256` unter Windows oder `sha256sum BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` unter Linux aus. Vergleichen Sie den Wert mit der passenden Zeile in SHA256SUMS.txt. Erfragen Sie Konsolenadresse, Realm-Erstellungsrecht und bei Bedarf das öffentliche Stammzertifikat des Identitätsdienstes.

Passen Sie das Beispiel für einen neuen Linux-Dienst an. Legen Sie eine leere dauerhafte PostgreSQL-Datenbank und ein darauf beschränktes Konto an. Prüfen Sie die Administratoranmeldung unter https://192.168.10.20:8443/admin/.

Passen Sie das Beispiel in conf/keycloak.conf an. Setzen Sie die Datenbank-Zugangsdaten über die geschützte Dienstumgebung. Bauen und starten Sie den Dienst nach der Installation von Erweiterung und Themes. `KC_DB_USERNAME` / `KC_DB_PASSWORD`. [Erstes Administratorkonto](https://www.keycloak.org/server/bootstrap-admin-recovery)

```ini
# conf/keycloak.conf
db=postgres
db-url=jdbc:postgresql://db.internal.example:5432/keycloak
hostname=https://192.168.10.20:8443
https-port=8443
https-certificate-file=/etc/identity/tls/server.crt
https-certificate-key-file=/etc/identity/tls/server.key
```

Geben Sie bei einer neuen Instanz vor dem ersten Start den angeforderten Namen und das Passwort für den temporären Administrator ein. Melden Sie sich an, legen Sie ein dauerhaftes Administratorkonto an und entfernen Sie das temporäre Konto.

```bash
./bin/kc.sh build --db=postgres
./bin/kc.sh bootstrap-admin user --optimized
./bin/kc.sh start --optimized
```

### 2. Einrichtungsassistenten starten

Starten Sie die Installation aus dem entpackten Ordner. Der Library-Assistent öffnet sich im Browser. Wählen Sie zuerst die Ordner und geben Sie anschließend unter **Verbindung** die beiden vorbereiteten Adressen ein. Laden Sie die Identitätseinstellungen herunter und öffnen Sie die Identitätskonsole in einem separaten Tab.

**Windows** — Entpacken Sie die ZIP-Datei vollständig und starten Sie `Start-Setup.cmd`. Wählen Sie automatische geschützte Konten. Lassen Sie das Feld für eine vorhandene Installation bei einer Neuinstallation leer.

**Linux** — Entpacken Sie das Archiv und führen Sie im Ordner `sudo sh -c 'umask 022; exec ./start-setup.sh'` aus. Öffnen Sie die einmalige Adresse aus dem Terminal im Browser auf dem Server. Verwenden Sie bei Fernzugriff eine authentifizierte SSH-Weiterleitung zum gleichen Loopback-Port. Geben Sie die HTTP-Adresse des Assistenten nicht im Netzwerk frei.

Geben Sie die Speicherziele an. Tragen Sie unter **Verbindung** die Library-Adresse und den vollständigen HTTPS-Aussteller einschließlich Realm des Identitätsdienstes ein. Erzeugen Sie ein lokales Zertifikat für die Library-Adresse oder importieren Sie ein passendes Zertifikat mit privatem Schlüssel.

**IP-Beispiel im Assistenten.** Tragen Sie `https://192.168.10.20:9443` als Library-HTTPS-Adresse, `0.0.0.0` als Listen-Adresse für Office-Rechner im LAN und `9443` als Port ein. Office verbindet sich mit `https://192.168.10.20:9443`. Der Identitätsaussteller lautet `https://192.168.10.20:8443/realms/belge-library`, der Realm `belge-library`. Das lokale Zertifikat deckt die Library-IP ab. Bei einem importierten Zertifikat muss die IP als **IP-Adresse** im SAN enthalten sein. Das Zertifikat des Identitätsdienstes muss dessen eigene Adresse abdecken.

**Vorgehen**

Wählen Sie unter Windows per Rechtsklick **Alle extrahieren** und öffnen Sie `Start-Setup.cmd`. Führen Sie unter Linux `tar -xzf BelgeSecure-Library-0.1.0-Alpha1-Linux-x64.tar.gz` aus. Liefert `getent passwd belge-library` kein Konto, legen Sie es mit `sudo useradd --system --no-create-home --shell /usr/sbin/nologin belge-library` an.

Führen Sie im entpackten Ordner `sudo sh -c 'umask 022; exec ./start-setup.sh'` aus. Geben Sie die fünf getrennten Ziele unten an. Unter Windows können Sie die vorgeschlagenen neuen Pfade verwenden.

Prüfen Sie, ob ein eigenes Sicherungslaufwerk eingebunden ist. Tragen Sie unter **Verbindung** die beiden HTTPS-Adressen ein. Übernehmen Sie Desktop-Client, API-Zielgruppe und Rückrufadresse.

Laden Sie die Identitätseinstellungen herunter und lassen Sie das Fenster geöffnet.

- Anwendung — `/opt/belge-library`
- Archiv — `/var/lib/belge-library`
- Konfiguration — `/etc/belge-library`
- Geschützte Schlüssel — `/var/lib/belge-library-keys`
- Sicherung — `/srv/belge-library-backups`
- Dienstkonto — `belge-library`

Der Linux-Befehl setzt die Dateierstellungsmaske nur für die Installationssitzung. Eine zu strenge Maske kann verhindern, dass das Dienstkonto die Konfiguration oder das lokale öffentliche Zertifikat liest. Bewahren Sie nach einem Abbruch die Fehlermeldung auf und verwenden Sie für den erneuten Versuch neue Zielordner.

Prüfen Sie bei einem privaten Zertifikat des Identitätsdienstes zuerst dessen öffentliches Stammzertifikat. Importieren Sie es vor Dienststart auf dem Windows-Server unter Lokaler Computer → Vertrauenswürdige Stammzertifizierungsstellen. Legen Sie die PEM-Datei aus dem folgenden Beispiel unter Linux dauerhaft und lesbar für das Dienstkonto ab. Verwenden Sie den Hostnamen oder die IP-Adresse aus dem Zertifikat.

```bash
sudo install -m 0644 ./identity-root.crt /etc/ssl/certs/belge-library-identity-root.pem
sudo env NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem sh -c 'umask 022; exec ./start-setup.sh'
```

[![Windows-Speicher und automatisch geschützte Konten](images/installation-handbook/00-windows-setup-de.png)](images/installation-handbook/00-windows-setup-de.png)

[![Speicherziele unter Linux](images/installation-handbook/01-install-de.png)](images/installation-handbook/01-install-de.png)

[![HTTPS- und Identitätsverbindung über feste IP](images/installation-handbook/02-connection-de.png)](images/installation-handbook/02-connection-de.png)

### 3. Das erste Konto beim Identitätsdienst vorbereiten

Verwenden Sie in der Identitätskonsole die heruntergeladene Datei. Lesen Sie im neuen Realm die **ID** aus dem Benutzerdatensatz und das Geheimnis unter **Credentials** des API-Clients ab. Kehren Sie zu **Verbindung** zurück und wählen Sie **Identitätsanbieter prüfen**. Wählen Sie nach erfolgreicher Prüfung **Weiter** und tragen Sie die Administratordaten ein.

Laden Sie unter **Verbindung** die Datei `BelgeSecure-Library-Identity.json` herunter. Importieren Sie sie in der Administrationskonsole als neuen eigenen Realm. Lassen Sie vorhandene Realms bestehen. [Keycloak-Realm importieren](https://www.keycloak.org/server/importExport)

Legen Sie dort unter **Users → Add user** das Administratorkonto an. Setzen Sie das Anmeldekennwort unter **Credentials** und kopieren Sie die feste Benutzer-**ID**. Öffnen Sie **Clients → vertraulicher API-Client → Credentials** und kopieren Sie das Client-Geheimnis. Die ID dieses Clients entspricht **Zielgruppe** im Assistenten. Mit den Standardwerten ist dies in der Regel `belge-library-api`. Prüfen Sie den Identitätsanbieter im Assistenten und geben Sie Name, Organisation, Benutzer-ID und API-Geheimnis ein. Das Geheimnis bleibt beim Server.

**Vorgehen**

Öffnen Sie in der Identitätskonsole **Manage realms → Create realm**. Wählen Sie unter **Resource file** die vom Assistenten exportierte JSON-Datei. Sobald der Realm-Name angezeigt wird, wählen Sie **Create** und öffnen den erstellten Realm.

Legen Sie unter **Users → Add user** ein aktives Konto an. Setzen Sie das Startpasswort unter **Credentials → Set password**. Mit **Temporary** ist die Änderung bei der ersten Anmeldung erforderlich.

Übertragen Sie die Benutzer-**ID** und das Geheimnis aus **Credentials** des API-Clients in die passenden Felder. Führen Sie die Anbieterprüfung aus. Funktioniert Discovery nur am Arbeitsplatz, prüfen Sie Netzwerk und Zertifikatsvertrauen auf dem Library-Host.

[![Felder für das erste Library-Administratorkonto](images/installation-handbook/03-administrator-de.png)](images/installation-handbook/03-administrator-de.png)

### 4. Installation abschließen

Akzeptieren Sie die Lizenz und wählen Sie **Installieren**. Wenn Windows um Administratorbestätigung bittet, wählen Sie für dieses Installationsprogramm **Ja** und kehren Sie zum Browser zurück. Führen Sie unter Linux die folgenden Dienstschritte aus. Öffnen Sie bei laufender Library die Verwaltung, laden Sie die Office-Verbindungsdatei herunter und übertragen Sie sie auf den Office-Computer.

**Richten Sie zuerst das Netzwerk und das Zertifikatsvertrauen ein.** Prüfen Sie die TCP-Ports vom Office-Computer aus. Ist ein Port blockiert, verwenden Sie die folgende Firewallregel mit Ihrem tatsächlichen Netzwerkbereich. Bei einem lokalen Zertifikat wählen Sie am Ende des Assistenten **Vertrauenszertifikat herunterladen** und laden `BelgeSecure-Library-Root.crt` herunter. Vergleichen Sie den SHA-256-Fingerabdruck mit dem Wert im Assistenten. Öffnen Sie in Windows die Datei und wählen Sie **Zertifikat installieren → Lokaler Computer → Vertrauenswürdige Stammzertifizierungsstellen**. Führen Sie dies als Administrator auf den betroffenen Windows-Rechnern aus. Prüfen Sie erst danach die HTTPS-Adressen und öffnen Sie die Verwaltung.

Prüfen Sie die Angaben und laden Sie `BelgeSecure-Library-Connection.json` herunter. Lesen Sie die Lizenz. Bestätigen Sie unter Windows die Administratoranfrage für diese Installation und warten Sie auf die Bestätigung der Betriebsbereitschaft. Prüfen Sie unter Linux Konto, Pfade und Zugangsdatenbindungen in der erzeugten Unit `belge-secure-library.service`. Kopieren Sie die Unit bei einer Neuinstallation nach `/etc/systemd/system/` und führen Sie `sudo systemctl daemon-reload` und `sudo systemctl enable --now belge-secure-library.service` aus. Prüfen Sie den Status mit `systemctl status belge-secure-library.service`. Prüfen Sie vorhandene Units vor einer Änderung.

Öffnen Sie `https://SERVER:PORT/manage/` und melden Sie sich mit dem ersten Library-Konto an. Überprüfen Sie bei einer lokalen CA den Fingerabdruck des öffentlichen Stammzertifikats über einen vertrauenswürdigen Kanal. MFA ist anfangs ausgeschaltet. Wählen und testen Sie die Richtlinie unter **Verwaltung → Anmeldesicherheit**, bevor Sie Benutzer einladen.

**Prüfen Sie auf einem anderen Office-Rechner.** Führen Sie die PowerShell-Zeilen einzeln mit Ihren Adressen und Ports aus. Die Portprüfung muss `TcpTestSucceeded: True` anzeigen. Prüfen Sie `service` in der Library-Antwort und den exakten `issuer` in der Identitätsantwort. Bei Fehlern prüfen Sie Adresse, Listen-Port und Firewallregel für das LAN. Gleichen Sie vor dem Vertrauen den SHA-256-Fingerabdruck des öffentlichen Stammzertifikats ab. Öffnen Sie hier `https://192.168.10.20:9443/manage/`.

```powershell
Test-NetConnection 192.168.10.20 -Port 9443
Test-NetConnection 192.168.10.20 -Port 8443
Invoke-RestMethod 'https://192.168.10.20:9443/_library/ready'
Invoke-RestMethod 'https://192.168.10.20:8443/realms/belge-library/.well-known/openid-configuration' | Select-Object -ExpandProperty issuer
```

**Firewall und Zertifikat.** Ersetzen Sie `192.168.10.0/24` durch Ihr tatsächliches lokales Subnetz. Führen Sie die Windows-Regel in einer PowerShell als Administrator auf dem Library-Server aus. Verwenden Sie den Linux-Befehl, wenn der Server UFW einsetzt. Falls nötig, richten Sie auf dem Identitätsserver die entsprechende Regel für Port `8443` ein. Berechnen Sie den Fingerabdruck von `BelgeSecure-Library-Root.crt`, vergleichen Sie ihn mit der Verwaltungsoberfläche und fügen Sie nur das öffentliche Stammzertifikat zum Vertrauensspeicher hinzu.

```powershell
New-NetFirewallRule -DisplayName 'Belge Secure Library HTTPS (LAN)' -Direction Inbound -Action Allow -Protocol TCP -LocalPort 9443 -Profile Domain,Private -RemoteAddress '192.168.10.0/24'
$cert = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path 'BelgeSecure-Library-Root.crt').Path)
$sha = [Security.Cryptography.SHA256]::Create()
[BitConverter]::ToString($sha.ComputeHash($cert.RawData)).Replace('-', '')
$sha.Dispose()
```

```bash
sudo ufw allow from 192.168.10.0/24 to any port 9443 proto tcp
openssl x509 -in BelgeSecure-Library-Root.crt -noout -fingerprint -sha256
```

**Vorgehen**

Prüfen Sie in der Übersicht beide HTTPS-Adressen und die fünf Ziele. Laden Sie die Office-Verbindungsdatei herunter und installieren Sie nach Annahme der Lizenz. Prüfen Sie die Library-Aufgaben in der **Aufgabenplanungsbibliothek**.

Lesen Sie Linux-Fehler mit `sudo journalctl -u belge-secure-library.service -n 50 --no-pager`. Bei lokalem HTTPS laden Sie die öffentliche Datei **root.crt** aus dem Assistenten. Prüfen Sie den Fingerabdruck und führen Sie auf dem Office-PC in einer PowerShell mit Administratorrechten `Import-Certificate -FilePath (Resolve-Path root.crt).Path -CertStoreLocation Cert:\LocalMachine\Root` aus.

Wiederholen Sie dies für ein anderes geprüftes öffentliches Stammzertifikat des Identitätsdienstes. Wiederholen Sie beide HTTPS-Tests. Wählen Sie für die Übung unter **Verwaltung → Anmeldesicherheit** MFA bei jeder Anmeldung.

Richten Sie den Authenticator in einer zweiten Browsersitzung ein und prüfen Sie die nächste Anmeldung per Code, bevor Sie die ursprüngliche Sitzung schließen.

Bei einem lokalen Library-Zertifikat hinterlegt der Identitätsadministrator vor Aktivierung der MFA das öffentliche Library-Stammzertifikat als PEM im Realm-Attribut bsecure.library.ca. Prüfen Sie, ob bsecure.library.origin der Library-HTTPS-Adresse in der Verbindungsdatei entspricht.

Am Ende der Linux-Installation kann die Option zur Startkonfiguration einen neuen Dienst registrieren und starten. Falls die Zertifikatseinstellung unten erforderlich ist, legen Sie zuerst die Unit ab und ergänzen Sie die Einstellung vor dem Start. Die folgenden Befehle richten das Vertrauen für den installierten Dienst ein.

```bash
sudo systemctl edit belge-secure-library.service
```

```ini
[Service]
Environment=NODE_EXTRA_CA_CERTS=/etc/ssl/certs/belge-library-identity-root.pem
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now belge-secure-library.service
```

**Authenticator erstmals registrieren**

Melden Sie sich nach dem Anwenden der Richtlinie in einer neuen Browsersitzung an. Koppeln Sie den Authenticator bei der ersten Registrierung über den angezeigten QR-Code. Geben Sie den erzeugten sechsstelligen Code und bei Bedarf einen Gerätenamen ein. Halten Sie QR-Code, Einrichtungsschlüssel und Verifizierungscode geheim. Melden Sie sich ab und öffnen Sie eine neue Sitzung mit Passwort und aktuellem Code. Prüfen Sie unter **Anmeldesicherheit** die gewählte Richtlinie.

[![Felder der ersten Authenticator-Registrierung](images/installation-handbook/windows-mfa-enroll-de.png)](images/installation-handbook/windows-mfa-enroll-de.png)

[![MFA bei jeder Anmeldung](images/installation-handbook/windows-mfa-de.png)](images/installation-handbook/windows-mfa-de.png)

### 5. Beispieldokument in Office speichern

#### Office zum ersten Mal verbinden

Diese Schritte gelten für Office Alpha 1 und Library 0.1.0 Alpha 1.

1. Laden Sie nach der Installation die Office-Verbindungsdatei herunter. Prüfen Sie vom Office-Computer aus beide HTTPS-Verbindungen nach Schritt 4. Installieren Sie bei einem lokalen Zertifikat das geprüfte öffentliche Stammzertifikat.
2. Öffnen Sie in Office **Arbeitsweise → In Bibliothek arbeiten**. Öffnen Sie die JSON-Datei und tragen Sie die fünf Werte gemäß der folgenden Tabelle ein.

Öffnen Sie auf dem Office-Computer im Datei-Explorer den Ordner **Downloads**. Klicken Sie mit der rechten Maustaste auf `BelgeSecure-Library-Connection.json` und wählen Sie **Öffnen mit → Editor**, um die Werte für Office anzuzeigen.

| JSON-Schlüssel | Office-Feld |
| --- | --- |
| `server` | **Serveradresse** |
| `issuer` | **Identitätsanbieter** |
| `clientId` | **Client-ID** |
| `audience` | **Zielgruppe** |
| `redirectUri` | **Rücksprungadresse** |

3. Wählen Sie **Im Browser anmelden** und verwenden Sie Ihr Organisationskonto. Folgen Sie einer MFA-Abfrage, wenn die Richtlinie es verlangt.
4. Kehren Sie zu Office zurück, wählen Sie **Organisation** und **Gemeinsamer Bereich**, klicken Sie auf ein Dokument und prüfen Sie, ob sein Tab geöffnet wird.

#### Ein vorhandener Mitarbeiter verbindet einen anderen Computer

[Benutzerhandbuch](USER-GUIDE.md#library-another-computer-de)

#### Erster Administrator und Zugang für einen neuen Mitarbeiter

Die Einrichtung bestimmt den ersten Administrator und Organisationseigentümer anhand des Identitätsanbieters und der unter **Erster Library-Administrator** eingetragenen Benutzer-ID. Das geschieht während der Einrichtung. Anmeldereihenfolge, Netzwerkzugang und Verbindungsdatei vergeben keine Verwaltungs- oder Mitgliedschaftsrechte.

1. Die Administration bereitet das Konto beim Identitätsdienst vor und kopiert die **ID** aus dem Benutzerdatensatz.
2. Ordnen Sie die ID in Library über **Verwaltung → Benutzer → Benutzer erstellen** zu.
3. Fügen Sie das Konto über **Bibliotheken → Organisationsmitglieder → Mitglied hinzufügen** der Organisation hinzu.
4. Öffnen Sie den gemeinsamen Bereich unter **Zugriff verwalten → Mitglied hinzufügen**. Weisen Sie **Leser** oder **Bearbeiter** zu. Leser können Dokumente öffnen. Bearbeiter können Änderungen in Library speichern.
5. Geben Sie die JSON-Datei weiter. Der Mitarbeiter folgt den Schritten für die erste Verbindung und prüft, ob der zugewiesene Bereich erscheint.

Aktive Organisationsmitglieder können einen persönlichen oder gemeinsamen Bereich mit den Standardoptionen anlegen und werden dessen Eigentümer. Vor dem Anzeigen eines vorhandenen Bereichs sowie vor Öffnen und Speichern prüft Library das aktive Konto, die Mitgliedschaft und die Bereichsrolle.

[![Ansicht des Organisationsmitglieds vor Zuweisung einer Bereichsrolle](images/installation-handbook/membership-no-access-de.png)](images/installation-handbook/membership-no-access-de.png)

[![Die Verwaltung hat im gemeinsamen Bereich die Rolle Leser zugewiesen](images/installation-handbook/membership-reader-grant-de.png)](images/installation-handbook/membership-reader-grant-de.png)

#### Wann MFA abgefragt wird

Die Administration legt die Richtlinie unter **Verwaltung → Anmeldesicherheit** fest. Eine Abfrage erscheint im Browser, den Office öffnet. Ist kein Authenticator eingerichtet, verlangt der Browser zunächst die Registrierung.

- **MFA bei jeder Anmeldung** bei jeder interaktiven Anmeldung.
- **MFA einmal pro Kalendertag** pro Benutzer und Gerät in der gewählten Zeitzone.
- **MFA auf einem neuen Gerät** einmal auf einem neuen Computer. Nach Widerruf des Vertrauens oder Verlust des lokalen Geräteschlüssels ist eine erneute Prüfung nötig.
- **Benutzername und Passwort** ohne zweiten Faktor durch Library.

[![MFA-Codeabfrage bei der Office-Anmeldung auf einem anderen Computer](images/installation-handbook/membership-mfa-de.png)](images/installation-handbook/membership-mfa-de.png)

[![Nach Leserfreigabe und MFA in Office geöffnetes DOCX](images/installation-handbook/membership-office-open-de.png)](images/installation-handbook/membership-office-open-de.png)

<a name="notes-pdf-autosave-de"></a>

#### Notes- und PDF-Dokumente automatisch in Library speichern

[Benutzerhandbuch](USER-GUIDE.md#notes-pdf-autosave-de)

#### Bereichszugriff während einer aktiven Sitzung entziehen

[Benutzerhandbuch](USER-GUIDE.md#library-remove-access-de)

#### Library-Mitgliedschaft und Berechtigungen

```mermaid
flowchart TD
  A["Bei der Einrichtung bestimmter erster Administrator"]
  B["Konto und ID beim Identitätsdienst"]
  C["Aktiver Library-Benutzer"]
  D["Organisationsmitgliedschaft"]
  E["Bereichsrolle oder eigenen Bereich anlegen"]
  F["Office-Anmeldung und MFA nach Richtlinie"]
  G["Berechtigte Dokumentaktion"]
  A --> B --> C --> D --> E
  E --> G
  F --> G
```

#### Arbeitsweise und Speicherung in Library

```mermaid
flowchart TD
  A["Office-Computer"]
  B["Identitätsdienst"]
  C["Identitätsdatenbank · Konten, Passwortprüfung, MFA-Registrierung"]
  D["Library-Server · Identitäts- und Rollenprüfung"]
  E["Lokaler SQLite-Katalog · Benutzerzuordnungen, Rollen, Dokumentnamen und Versionen"]
  F["Dokumentenablage · Bsecure-verschlüsselte Inhalte und Versionen"]
  G["Geschützte Serverschlüssel"]
  A --> B --> C
  A <--> D
  D --> E
  D <--> F
  G --> D
```

Passwort und zweiter Faktor werden beim Identitätsdienst verwendet. Library ordnet Anbieter und Benutzer-ID einem lokalen Konto zu. Betriebssystemrechte schützen den aktiven SQLite-Katalog und die Aktivitätsprotokolle. Bsecure verschlüsselt gespeicherte Inhalte. Die Dokumentenablage kann separat liegen, während der Katalog auf dem Library-Server bleibt. Nach der Zugriffsprüfung kann der Server verwaltete Inhalte entschlüsseln und über HTTPS an Office senden.

#### Erstes Speichern überprüfen

Öffnen Sie eine Test-DOCX aus dem gemeinsamen Bereich, fügen Sie eine erkennbare Zeile hinzu und speichern Sie. Öffnen Sie das Dokument nach der Bestätigung erneut und prüfen Sie Zeile und Version.

**Office über IP verbinden.** Übernehmen Sie Adressen und Ports von Library und Identitätsdienst aus der Verbindungsdatei. Lassen Sie die lokale **Rücksprungadresse** aus der Datei bestehen, zum Beispiel `http://127.0.0.1:54327/callback`. So gelangt der Browser zurück zu Office auf demselben Rechner.

**Vorgehen**

Legen Sie beim Identitätsdienst einen Testbenutzer an. Ordnen Sie die Anbieter-ID über **Verwaltung → Benutzer** in Library zu. Erstellen Sie einen Testbereich und vergeben Sie über **Zugriff verwalten** Schreibrechte.

Verwenden Sie für die Leserrolle ein separates Konto. Übertragen Sie die JSON-Werte in die passenden Office-Felder. Wählen Sie nach der Browser-Anmeldung Organisation und Testbereich.

Speichern Sie dasselbe DOCX zweimal mit unterschiedlichem Text. Schließen Sie den Tab und öffnen Sie das Dokument erneut aus dem Bereich. Prüfen Sie die letzte Fassung und beide Versionen.

Das Lesekonto darf öffnen und besitzt kein Schreibrecht in Library.

Öffnen Sie ein DOCX-Beispiel, das bereits in Library liegt. Fügen Sie in Docs eine erkennbare Zeile hinzu und wählen Sie **Speichern**. Achten Sie in der Office-Statusleiste auf die Bestätigung mit Dateiname. Sobald die Sicherung abgeschlossen ist und der Testdienst das separate Archiv verwendet, öffnen Sie das Dokument erneut aus dem Bereich. Prüfen Sie die hinzugefügte Zeile.

**Leserrolle prüfen**

Fügen Sie das Konto zuerst über **Bibliotheken → Organisationsmitglieder → Mitglied hinzufügen** als **Mitglied** hinzu. Öffnen Sie den gemeinsamen Bereich und wählen Sie über **Zugriff verwalten → Mitglied hinzufügen** die Rolle **Leser**. Melden Sie sich in Office als Leser an und öffnen Sie das Dokument. Der Versuch, eine Teständerung in Library zu speichern, wird abgelehnt. Schließen Sie den Tab ohne Speichern und öffnen Sie das Dokument erneut aus dem Bereich, um die gemeinsame Version zu prüfen.

[![Leserrolle im gemeinsamen Bereich](images/installation-handbook/windows-reader-de.png)](images/installation-handbook/windows-reader-de.png)

[![Speicherversuch des Lesers in Office](images/installation-handbook/windows-readonly-de.png)](images/installation-handbook/windows-readonly-de.png)

### 6. Wiederherstellung aus der ersten Sicherung testen

Wählen Sie ein Dokument, das sich bereits in Office öffnen lässt, und notieren Sie Name und Version. Erstellen Sie in der Library-Verwaltung die Sicherung und halten Sie ihre ID fest. Stellen Sie sie in einer separaten Testablage wieder her. Verbinden Sie Office mit dem Testdienst und vergleichen Sie Inhalt, Version und Zugriffsrolle des Dokuments.

Starten Sie eine Sicherung unter **Verwaltung → Sicherungen**. Planen Sie außerdem Wiederherstellungskopien der geschützten Schlüssel und eine Sicherung des Identitätsdienstes. Bewahren Sie die Wiederherstellungsphrase getrennt auf. Folgen Sie der Wiederherstellungsanleitung und stellen Sie mit den passenden Schlüsseln in einem neuen isolierten Ziel wieder her. Erhalten Sie den ursprünglichen Speicher. Öffnen Sie das wiederhergestellte Dokument in Office und prüfen Sie Inhalt, Version und Rechte.

**Wenn etwas nicht klappt** — Prüfen Sie Servername und Zertifikatsvertrauen, dann Aussteller, API-Geheimnis und Benutzer-ID. Fehlt ein Bereich, prüfen Sie Mitgliedschaft und Rolle. Lassen Sie vorhandene Daten- und Schlüsselordner bestehen, wenn das Setup abbricht.

**Vorgehen**

Öffnen Sie **Verwaltung → Sicherungen → Jetzt sichern**. Warten Sie auf **Abgeschlossen** und notieren Sie die Sicherungs-ID. Bewahren Sie verschlüsselte Schlüsselwiederherstellungskopie und Passphrase getrennt auf.

Sichern Sie Identitätsdatenbank und HTTPS-Konfiguration zusätzlich. Laden Sie unter **Wiederherstellung** die Anleitung herunter. Die zuständige Person stoppt den Testdienst, setzt **directory** in einer separaten Konfiguration auf ein leeres isoliertes Ziel und bindet den Schlüssel an die Zielidentität.

Belassen Sie das Passwort des laufenden Windows-Dienstkontos. Verwenden Sie unter Linux die geschützten Credential-Bindungen der Anleitung. Führen Sie den Beispielbefehl aus dem installierten Anwendungsverzeichnis mit der beschriebenen Identität aus.

Starten Sie nur den Testdienst. Öffnen Sie beide Versionen in Office, prüfen Sie Rollen und Kontingent und erfassen Sie Datum und Sicherungs-ID.

Erstellen Sie den **übergeordneten Ordner** des Wiederherstellungsziels und gewähren Sie dem Zieldienstkonto Schreibzugriff. Setzen Sie `directory` in der Konfigurationskopie auf einen **noch nicht vorhandenen** Unterordner. Der Wiederherstellungsbefehl legt ihn an. Wählen Sie bei `DESTINATION_EXISTS` einen neuen Namen und bewahren Sie das vorhandene Archiv auf. Unter Linux muss der übergeordnete Ordner in den beschreibbaren Pfaden unter `ReadWritePaths` der Wiederherstellungs-Unit stehen.

```text
node bin/library.cjs ABSOLUTE_RECOVERY_CONFIG_JSON restore ABSOLUTE_BACKUP_DIRECTORY
```

[![Sicherung des Dokumentenarchivs und Abschlussstatus](images/installation-handbook/04-backup-de.png)](images/installation-handbook/04-backup-de.png)

[![Nur das Dokumentenarchiv wiederherstellen](images/installation-handbook/06-recovery-de.png)](images/installation-handbook/06-recovery-de.png)

[![Wiederhergestelltes Dokument in Docs](images/installation-handbook/office-restored-de.png)](images/installation-handbook/office-restored-de.png)

**Windows-Dokumentenarchiv wiederherstellen**

Führen Sie die Wiederherstellung unter Windows mit der berechtigten Dienstidentität aus, die den Archivschlüssel öffnen kann. Halten Sie für einen Test auf demselben Host den Testdienst an und bewahren Sie das Originalarchiv auf. Verwenden Sie ein noch nicht vorhandenes Ziel unter einem separaten privaten NTFS-Ordner. Öffnen Sie **Wiederherstellung** und klappen Sie den Abschnitt für das reine Dokumentenarchiv auf. Sobald der Dienst das wiederhergestellte Archiv verwendet, öffnen Sie dasselbe Dokument in Office und prüfen Sie die vor der Sicherung hinzugefügte Zeile.

[![Windows-Archivsicherung abgeschlossen](images/installation-handbook/windows-backup-de.png)](images/installation-handbook/windows-backup-de.png)

[![Schritte zur Wiederherstellung des Windows-Archivs](images/installation-handbook/windows-recovery-de.png)](images/installation-handbook/windows-recovery-de.png)

[![Wiederhergestelltes Windows-Dokument in Docs](images/installation-handbook/windows-restored-de.png)](images/installation-handbook/windows-restored-de.png)
