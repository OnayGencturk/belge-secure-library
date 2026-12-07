# Deploy Belge Secure Library

[English](#english) · [Türkçe](#türkçe) · [Français](#français) · [Nederlands (BE)](#nederlands-be) · [Deutsch](#deutsch)

## English

Library is a separate, self-hosted server for team documents and is currently a development preview. The [Alpha 1 packages](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1) are available for Windows and Linux x64. Installing Office or Encryptor does not install Library. Read the [licence and preview terms](../LICENSE) and check [Library Releases](https://github.com/OnayGencturk/belge-secure-library/releases) for availability.

1. **Choose the host.** Prepare a Windows server with local NTFS storage for the application, configuration, local catalogue and keys, or a Linux server with systemd. The administrator prepares the service to run under a dedicated, unprivileged identity. Windows service accounts and Library user accounts are separate.
2. **Prepare the connection and sign-in.** Choose a stable address, either a local IP or a DNS name, and a matching HTTPS certificate trusted by the clients. Prepare your organisation’s Keycloak service and the initial administrator’s identity there. Prepare the identity service and its database separately. Configure the MFA policy for the deployment.
3. **Choose encrypted storage.** Keep the catalogue and keys on the Library server. The encrypted documents can live on that server or on a separate disk or approved network share accessible to the service identities. On Windows, use a UNC path for an SMB share and grant access to the relevant service accounts.
4. **Install the package for your platform.** Follow the platform instructions in the release. For a new installation, use new application and configuration directories. For migration, verify a full backup and use the migration procedure for that release.
5. **Commission the service.** From a client, confirm HTTPS trust, sign in with the intended policy, grant a user a role in a test area and connect Office to the Library. Open and save a test document, then confirm that the user can access only their assigned areas.
6. **Plan recovery before storing important documents.** Keep independent backups of encrypted documents, catalogue, configuration, keys and identity data. Store recovery credentials separately and verify a restore in an isolated environment.

[Server, access and recovery guide](USER-GUIDE.md) · [Illustrated workflows](STEP-BY-STEP.md#english) · [Connect Office](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)

## Türkçe

Library, ekip belgeleri için kendi altyapınızda çalışan ayrı bir sunucudur ve geliştirme önizlemesi aşamasındadır. [Alpha 1 paketleri](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1) Windows ve Linux x64 için indirilebilir. Office veya Encryptor kurulduğunda Library sunucusu kurulmaz. [Lisans ve önizleme koşullarını](../LICENSE) okuyun ve paket durumunu [Library Sürümleri](https://github.com/OnayGencturk/belge-secure-library/releases) sayfasından takip edin.

1. **Sunucuyu seçin.** Uygulama, yapılandırma, yerel katalog ve anahtarlar için yerel NTFS depolaması olan bir Windows sunucusu veya systemd bulunan bir Linux sunucusu hazırlayın. Yönetici, hizmeti bu işe ayrılmış kısıtlı yetkili bir hesapla çalışacak şekilde hazırlar. Windows hizmet hesapları ile Library kullanıcı hesapları ayrıdır.
2. **Bağlantıyı ve oturum açmayı hazırlayın.** Sabit bir yerel IP veya DNS adı ve istemcilerin güvendiği, adresle eşleşen bir HTTPS sertifikası seçin. Kurumun Keycloak hizmetini ve ilk yönetici kimliğini hazırlayın. Kimlik hizmeti ve veritabanı ayrı hazırlanır. Oturum açma için MFA politikasını belirleyin.
3. **Şifreli depoyu seçin.** Katalog ve anahtarlar Library sunucusunda kalır. Şifreli belgeler aynı sunucuda, ayrı bir diskte veya hizmet hesaplarının ulaşabildiği onaylı bir ağ deposunda tutulabilir. Windows’ta SMB paylaşımı için UNC yolu kullanın ve gerekli erişimi ilgili hizmet hesaplarına verin.
4. **Platformunuza uygun paketi kurun.** Sürümün platforma özgü yönergelerini izleyin. Yeni kurulumda yeni uygulama ve yapılandırma klasörleri kullanın. Mevcut sunucuyu taşımadan önce tam yedeği doğrulayın ve o sürümün taşıma adımlarını izleyin.
5. **İlk bağlantıyı doğrulayın.** İstemciden HTTPS güvenini ve seçilen politikayla oturum açmayı doğrulayın. Deneme alanında kullanıcıya bir rol verin ve Office’i Library’ye bağlayın. Bir deneme belgesini açıp kaydedin, ardından kullanıcının yalnız yetkili alanlarına erişebildiğini kontrol edin.
6. **Önemli belgelerden önce kurtarmayı hazırlayın.** Şifreli belgeler, katalog, yapılandırma, anahtarlar ve kimlik verileri için bağımsız yedekler alın. Kurtarma bilgilerini ayrı saklayın ve yalıtılmış bir ortamda geri yüklemeyi doğrulayın.

[Sunucu, erişim ve kurtarma kılavuzu](USER-GUIDE.md) · [Görselli iş akışları](STEP-BY-STEP.md#türkçe) · [Office bağlantısı](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)

## Français

Library est un serveur auto-hébergé distinct pour les documents d’équipe, actuellement en préversion de développement. Les [paquets Alpha 1](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1) sont disponibles pour Windows et Linux x64. L’installation d’Office ou d’Encryptor n’installe pas le serveur Library. Consultez la [licence et les conditions](../LICENSE) ainsi que la [page des versions](https://github.com/OnayGencturk/belge-secure-library/releases).

1. **Choisir le serveur.** Préparez un serveur Windows avec un stockage NTFS local pour l’application, sa configuration, le catalogue local et les clés, ou un serveur Linux avec systemd. L’administrateur configure le service avec une identité dédiée sans privilèges élevés. Les comptes de service Windows sont distincts des comptes Library.
2. **Préparer la connexion et l’authentification.** Choisissez une adresse stable, IP locale ou nom DNS, et un certificat HTTPS correspondant auquel les clients font confiance. Préparez le service Keycloak de votre organisation et l’identité du premier administrateur. Le service d’identité et sa base de données se préparent séparément. Configurez la politique d’authentification multifacteur (MFA).
3. **Choisir le stockage chiffré.** Le catalogue et les clés restent sur le serveur Library. Les documents chiffrés peuvent être stockés sur ce serveur, sur un disque séparé ou sur un partage réseau approuvé accessible aux identités de service. Sous Windows, utilisez un chemin UNC pour un partage SMB et accordez les accès nécessaires aux comptes de service concernés.
4. **Installer le paquet correspondant à votre plateforme.** Suivez les instructions de la version pour votre plateforme. Pour une nouvelle installation, utilisez de nouveaux dossiers pour l’application et la configuration. Avant une migration, vérifiez une sauvegarde complète et suivez la procédure de migration de la version.
5. **Vérifier la mise en service.** Depuis un client, vérifiez la confiance HTTPS et la connexion avec la politique prévue. Attribuez un rôle à un utilisateur dans un espace d’essai, puis connectez Office à Library. Ouvrez et enregistrez un document d’essai et vérifiez les limites d’accès de l’utilisateur.
6. **Préparer la restauration.** Avant de stocker des documents importants, sauvegardez séparément les documents chiffrés, le catalogue, la configuration, les clés et les données d’identité. Conservez les secrets de récupération à part et vérifiez une restauration dans un environnement isolé.

[Guide du serveur, des accès et de la restauration](USER-GUIDE.md) · [Parcours illustrés](STEP-BY-STEP.md#français) · [Connecter Office](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)

## Nederlands (BE)

Library is een afzonderlijke server voor teamdocumenten die u zelf beheert. Het product is in ontwikkelpreview. De [Alpha 1-pakketten](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1) zijn beschikbaar voor Windows en Linux x64. Bij de installatie van Office of Encryptor wordt de Library-server niet geïnstalleerd. Lees de [licentie en voorwaarden](../LICENSE) en volg de beschikbaarheid via [Library Releases](https://github.com/OnayGencturk/belge-secure-library/releases).

1. **Kies de server.** Gebruik een Windows-server met lokale NTFS-opslag voor de applicatie, configuratie, lokale catalogus en sleutels, of een Linux-server met systemd. De beheerder stelt een aparte, beperkt bevoegde service-identiteit in. Windows-serviceaccounts staan los van Library-gebruikersaccounts.
2. **Bereid de verbinding en aanmelding voor.** Kies een vast lokaal IP-adres of DNS-naam en een passend HTTPS-certificaat dat de clients vertrouwen. Bereid de Keycloak-service van uw organisatie en de identiteit van de eerste beheerder voor. Richt de identiteitsservice en databank afzonderlijk in. Stel het MFA-beleid in.
3. **Kies versleutelde opslag.** De catalogus en sleutels blijven op de Library-server. Versleutelde documenten kunnen op die server, op een aparte schijf of op een goedgekeurde netwerklocatie staan die de serviceaccounts kunnen bereiken. Gebruik op Windows een UNC-pad voor een SMB-share en geef de betrokken serviceaccounts de vereiste toegang.
4. **Installeer het pakket voor uw platform.** Volg de instructies voor uw platform bij die release. Gebruik voor een nieuwe installatie nieuwe mappen voor de toepassing en configuratie. Controleer vóór een migratie een volledige back-up en volg de migratieprocedure van die versie.
5. **Controleer de ingebruikname.** Test vanaf een client het HTTPS-vertrouwen en aanmelden volgens het gekozen beleid. Ken een gebruiker een rol toe in een testruimte en verbind Office met Library. Open en bewaar een testdocument en controleer de toegangsgrenzen van de gebruiker.
6. **Bereid herstel voor.** Maak onafhankelijke back-ups van versleutelde documenten, catalogus, configuratie, sleutels en identiteitsgegevens voordat u belangrijke documenten opslaat. Bewaar herstelgegevens apart en verifieer herstel in een geïsoleerde omgeving.

[Server-, toegangs- en herstelhandleiding](USER-GUIDE.md) · [Geïllustreerde werkwijzen](STEP-BY-STEP.md#nederlands-be) · [Office verbinden](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)

## Deutsch

Library ist ein separat selbst betriebener Server für Teamdokumente und derzeit eine Entwicklungsvorschau. Die [Alpha-1-Pakete](https://github.com/OnayGencturk/belge-secure-library/releases/tag/v0.1.0-alpha.1) sind für Windows und Linux x64 verfügbar. Office und Encryptor installieren keinen Library-Server mit. Lesen Sie die [Lizenz- und Vorschaubedingungen](../LICENSE) und prüfen Sie die [Library-Releases](https://github.com/OnayGencturk/belge-secure-library/releases) auf Verfügbarkeit.

1. **Server wählen.** Verwenden Sie einen Windows-Server mit lokalem NTFS-Speicher für Anwendung, Konfiguration, lokalen Katalog und Schlüssel oder einen Linux-Server mit systemd. Die Administration richtet den Dienst mit einer eigenen Identität und eingeschränkten Rechten ein. Windows-Dienstkonten sind von Library-Benutzerkonten getrennt.
2. **Verbindung und Anmeldung vorbereiten.** Wählen Sie eine feste lokale IP-Adresse oder einen DNS-Namen und ein passendes HTTPS-Zertifikat, dem die Clients vertrauen. Bereiten Sie den Keycloak-Dienst Ihrer Organisation und die Identität des ersten Administrators vor. Identitätsdienst und Datenbank werden getrennt bereitgestellt. Legen Sie die MFA-Richtlinie fest.
3. **Verschlüsselten Speicher wählen.** Katalog und Schlüssel bleiben auf dem Library-Server. Verschlüsselte Dokumente können auf diesem Server, einem separaten Laufwerk oder einer zugelassenen Netzwerkfreigabe liegen, auf die die Dienstkonten zugreifen können. Verwenden Sie für SMB unter Windows einen UNC-Pfad und gewähren Sie den betroffenen Dienstkonten die nötigen Rechte.
4. **Das Paket für die jeweilige Plattform installieren.** Folgen Sie den plattformspezifischen Anweisungen zur Version. Verwenden Sie für eine Neuinstallation neue Anwendungs- und Konfigurationsordner. Prüfen Sie vor einer Migration eine vollständige Sicherung und folgen Sie der Migrationsanleitung der Version.
5. **Inbetriebnahme prüfen.** Prüfen Sie von einem Client aus das HTTPS-Vertrauen und die Anmeldung nach der vorgesehenen Richtlinie. Weisen Sie einer Person eine Rolle in einem Testbereich zu und verbinden Sie Office mit Library. Öffnen und speichern Sie ein Testdokument und prüfen Sie die Zugriffsgrenzen.
6. **Wiederherstellung vorbereiten.** Sichern Sie verschlüsselte Dokumente, Katalog, Konfiguration, Schlüssel und Identitätsdaten unabhängig, bevor Sie wichtige Dokumente ablegen. Bewahren Sie Wiederherstellungsdaten getrennt auf und prüfen Sie eine Wiederherstellung in einer isolierten Umgebung.

[Server-, Zugriffs- und Wiederherstellungsanleitung](USER-GUIDE.md) · [Illustrierte Abläufe](STEP-BY-STEP.md#deutsch) · [Office verbinden](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)
