# Working with Belge Secure Library

[Open the illustrated Library guide](STEP-BY-STEP.md) for saving, restoring, MFA, roles and separate document storage.

[Türkçe](#library-usage-tr) · [English](#library-usage-en) · [Français](#library-usage-fr) · [Nederlands (BE)](#library-usage-nl) · [Deutsch](#library-usage-de)

## Choose the server and keep local work available

Library is installed separately on a suitable Windows or Linux server. Office is the client; its Personal local and Business local modes remain available. Ask the server administrator for the HTTPS address, identity configuration and certificate-trust setup.

## Sign in and choose an area

Open the Library browser interface or choose Work in Library in Office. Sign in using the organisation's policy, select the organisation and choose an authorised personal or shared area. Sub-libraries can have separate permissions and managed keys.

## Open, change and save

Open supported documents in the relevant Office editor. Save and supported AutoSave return changes to the Library. Keep an eye on the save status before closing or disconnecting. Reader permission is not editor permission. If a revision conflict appears, preserve the necessary copy and review the conflict.

## Understand managed and personal protection

Managed documents are encrypted at rest using the family's Bsecure engine. The authorised server can decrypt them for an authorised editor over HTTPS. Space keys are managed by the service; they are not shared login passwords. Personal Bsecure files retain their own password-based protection and are handled separately.

## Administration

An authorised administrator manages users, roles, areas, quotas, storage, HTTPS trust, sign-in/MFA policy and the optional IP allowlist. Backups, retention, recovery, signed updates and activity controls belong in administration. Configure the required operating-system identities and protected keys before treating a deployment as ready for real documents.

## Set up access and encrypted storage

1. In Library administration, choose the sign-in policy. Options include TOTP at every sign-in, once daily, trusted-device access and password-only access. Review device trust and revocation under the organisation’s policy. With an organisation-hosted Keycloak deployment, user accounts stay with that identity service.
2. In the shared area, assign the appropriate **Owner**, **Editor** or **Reader** access. Editors can return document changes to the space. Readers can open documents where granted access. Review membership when responsibilities change.
3. Configure the document store for the area. Library can place Bsecure-encrypted document objects on a separate disk or administrator-mounted network storage. The catalog and protected service keys remain on the Library server. The authorised service uses its keys to serve permitted documents over HTTPS.

These controls support access, confidentiality and recoverability objectives under frameworks such as GDPR and NIS2. Include configuration, access review, retention and recovery in the organisation’s own procedures and assess the applicable obligations.

## Recovery and continuing operation

Keep independent recovery material for documents, keys, identity and deployment configuration. Store the backup separately and plan how to restore to an unused destination. Review security/service warnings and failed sign-ins in the available administration views. A backup or successful sign-in alone does not establish compliance or complete security.

Live simultaneous co-editing and direct cloud-storage API connectors are not included. Office and Encryptor installers do not install this server.

<a name="library-usage-tr"></a>

## Türkçe

İlk bağlantı için kurulum el kitabındaki Office adımlarını izleyin. [Office’i ilk kez bağlama](INSTALLATION-HANDBOOK.md#ilk-office-bağlantısı).

<a name="library-another-computer-tr"></a>

### Mevcut çalışan başka bir bilgisayardan bağlanır

Tek sunuculu kurulumda Library ve kimlik hizmeti aynı IP’yi kullanır. Library portu `9443`, kimlik hizmetinin portu `8443`. Bu IP yalnızca örnektir. Bağlanırken yöneticinizin verdiği gerçek adresleri kullanın.

`https://192.168.10.20:9443` · `https://192.168.10.20:8443/realms/belge-library`

1. Office bilgisayarında iki adrese de erişebildiğinizi ve HTTPS sertifikalarının güvenilir olduğunu kontrol edin. Yöneticinizin verdiği `BelgeSecure-Library-Connection.json` dosyasını Not Defteri’nde açıp beş değeri Office’e girin.
2. Aynı kurum hesabıyla giriş yapın. Mevcut kuruluş üyeliği ve alan rolleri hesabınıza bağlıdır. Giriş politikası yeni bilgisayarda MFA isteyebilir.
3. Office’e dönüp yetkili olduğunuz alanın göründüğünü kontrol edin. Görünmüyorsa yöneticiden etkin hesabınızı, kuruluş üyeliğinizi ve alan rolünü kontrol etmesini isteyin.

<a name="notes-pdf-autosave-tr"></a>

### Notes ve PDF’de Library’ye otomatik kayıt

Düzenleme yetkiniz olan bir Library alanından bir Notes notu ve bir PDF açın. İkisi aynı Office penceresinde ayrı sekmelerde çalışır.

1. **Her sekmede otomatik kaydı açın.** Önce Notes sekmesinde **Kütüphanede çalış** panelini açın. Kayıt aralığını seçin ve **Otomatik kaydı aç** düğmesine basın. PDF sekmesine geçip aynı işlemi tekrarlayın.

   [![Notes — Library panelinde otomatik kaydı açma](images/installation-handbook/autosave-guide-enable-notes-tr.png)](images/installation-handbook/autosave-guide-enable-notes-tr.png)

   [![PDF — Library panelinde otomatik kaydı açma](images/installation-handbook/autosave-guide-enable-pdf-tr.png)](images/installation-handbook/autosave-guide-enable-pdf-tr.png)

2. **Bağlantı kesilirse düzenlemeye devam edin.** Notes’ta not metnini düzenleyin. PDF’ye örneğin iki boş sayfa ekleyin. Otomatik kayıt sırası geldiğinde Office değişiklikleri bu bilgisayarda bekleyen kayıt olarak saklar. Bağlantı uyarısı varken panelin altındaki kayıt durumu, deneme sırasında **Kaydediliyor…** ve denemeler arasında yeniden deneme mesajını gösterebilir.

   [![Notes — Library bağlantısı kesildiğinde bekleyen otomatik kayıt](images/installation-handbook/autosave-guide-offline-notes-tr.png)](images/installation-handbook/autosave-guide-offline-notes-tr.png)

   [![PDF — Library bağlantısı kesildiğinde bekleyen otomatik kayıt](images/installation-handbook/autosave-guide-offline-pdf-tr.png)](images/installation-handbook/autosave-guide-offline-pdf-tr.png)

3. **Bağlantı döndüğünde Library’den doğrulayın.** Her iki sekmeyi açık tutun ve Library panelinde kaydın tamamlanmasını bekleyin. Ardından iki belgeyi kapatın. Library’de aynı alana dönüp her belgeyi listeden yeniden açın. Notes’ta eklediğiniz metni, PDF’de sayfa listesinde artık üç sayfa olduğunu kontrol edin.

   [![Notes — Library’den yeniden açılan belgede düzenlemeyi kontrol etme](images/installation-handbook/autosave-guide-reopened-notes-tr.png)](images/installation-handbook/autosave-guide-reopened-notes-tr.png)

   [![PDF — Library’den yeniden açılan belgede düzenlemeyi kontrol etme](images/installation-handbook/autosave-guide-reopened-pdf-tr.png)](images/installation-handbook/autosave-guide-reopened-pdf-tr.png)

<a name="library-remove-access-tr"></a>

### Açık oturumda alan yetkisini kaldırma

1. Yönetici Library’de ortak alanı açar. **Yetkileri yönet** altında çalışanın satırında **Yetkiyi değiştir → Yetkiyi kaldır** seçeneğini seçer ve uygular. Bu işlem yalnızca o alana verilen rolü kaldırır.

   [![Yöneticinin alan yetkisini kaldırma ekranı](images/installation-handbook/membership-live-remove-role-tr.png)](images/installation-handbook/membership-live-remove-role-tr.png)

2. Çalışanın başka bir bilgisayarda Office’te açık bıraktığı sekme, önceden yüklenen belgeyi göstermeye devam eder.

   [![Yetki kaldırıldıktan sonra açık Office sekmesi](images/installation-handbook/membership-live-revoked-open-tr.png)](images/installation-handbook/membership-live-revoked-open-tr.png)

3. Güncel Office’te, Library paneli açıkken ortak alan ve belgeleri listeden otomatik olarak kalkar. Çalışan oturumu açık tutarak Library’yi kullanmaya devam edebilir. Açık belge sekmesini kapattığında belgeyi Library’den yeniden açamaz.

   [![Aynı Office oturumu açıkken ortak alan ve belge listeden kaldırıldı](images/installation-handbook/membership-live-revoked-reopen-tr.png)](images/installation-handbook/membership-live-revoked-reopen-tr.png)

<a name="library-usage-en"></a>

## English

For the initial connection, follow the Office steps in the installation handbook. [Connect Office for the first time](INSTALLATION-HANDBOOK.md#connect-office-for-the-first-time).

<a name="library-another-computer-en"></a>

### An existing employee connects from another computer

In a single-server setup, Library and the identity service share an IP address. Library uses port `9443` and the identity service uses port `8443`. This IP address is an example. Use the actual addresses provided by your administrator.

`https://192.168.10.20:9443` · `https://192.168.10.20:8443/realms/belge-library`

1. On the Office computer, check that both addresses are reachable and their HTTPS certificates are trusted. Open the `BelgeSecure-Library-Connection.json` file from your administrator in Notepad and enter the five values in Office.
2. Sign in with the same account. Existing membership and area roles follow the account. The sign-in policy may ask for MFA on the new computer.
3. Back in Office, check that your area is listed. If it is missing, ask your administrator to check your active account, organisation membership and area role.

<a name="notes-pdf-autosave-en"></a>

### AutoSave Notes and PDF documents to Library

Open a Notes note and a PDF from a Library area where you can edit documents. Both open in separate tabs in the same Office window.

1. **Enable AutoSave in each tab.** In Notes, open **Work in Library**. Choose a save interval and select **Enable AutoSave**. Switch to the PDF tab and repeat.

   [![Notes — Enabling AutoSave in the Library panel](images/installation-handbook/autosave-guide-enable-notes-en.png)](images/installation-handbook/autosave-guide-enable-notes-en.png)

   [![PDF — Enabling AutoSave in the Library panel](images/installation-handbook/autosave-guide-enable-pdf-en.png)](images/installation-handbook/autosave-guide-enable-pdf-en.png)

2. **Keep editing if the connection drops.** Edit the note text in Notes and, for example, add two blank pages in PDF. When AutoSave is due, Office keeps the changes on this computer as pending saves. While the connection warning is visible, the status at the bottom of the panel may show **Saving…** during an attempt and a retry message between attempts.

   [![Notes — AutoSave pending while Library is unreachable](images/installation-handbook/autosave-guide-offline-notes-en.png)](images/installation-handbook/autosave-guide-offline-notes-en.png)

   [![PDF — AutoSave pending while Library is unreachable](images/installation-handbook/autosave-guide-offline-pdf-en.png)](images/installation-handbook/autosave-guide-offline-pdf-en.png)

3. **Verify the documents from Library after reconnecting.** Keep both tabs open and wait for the Library panel to confirm the saves. Then close both documents. Return to the same area in Library and open each document again from the list. Check the added text in Notes and check that the PDF page list now shows three pages.

   [![Notes — Checking the edit in the document reopened from Library](images/installation-handbook/autosave-guide-reopened-notes-en.png)](images/installation-handbook/autosave-guide-reopened-notes-en.png)

   [![PDF — Checking the edit in the document reopened from Library](images/installation-handbook/autosave-guide-reopened-pdf-en.png)](images/installation-handbook/autosave-guide-reopened-pdf-en.png)

<a name="library-remove-access-en"></a>

### Remove area access during an active session

1. The administrator opens the shared area in Library. In **Manage access**, they select **Change access → Remove access** on the employee’s row and apply the change. This removes the role granted in that area.

   [![The administrator’s area access removal screen](images/installation-handbook/membership-live-remove-role-en.png)](images/installation-handbook/membership-live-remove-role-en.png)

2. On the employee’s other computer, the open Office tab continues to display the document it already loaded.

   [![The Office tab after access was removed](images/installation-handbook/membership-live-revoked-open-en.png)](images/installation-handbook/membership-live-revoked-open-en.png)

3. In the current Office version, the shared area and its documents automatically disappear while the Library panel is open. The employee can continue using Library in the same session. Once they close the open document tab, they cannot reopen it from Library.

   [![The shared area and document disappear while the Office session stays signed in](images/installation-handbook/membership-live-revoked-reopen-en.png)](images/installation-handbook/membership-live-revoked-reopen-en.png)

<a name="library-usage-fr"></a>

## Français

Pour la première connexion, suivez les étapes Office du manuel d’installation. [Connecter Office pour la première fois](INSTALLATION-HANDBOOK.md#connecter-office-pour-la-première-fois).

<a name="library-another-computer-fr"></a>

### Un collaborateur se connecte depuis un autre poste

Avec un seul serveur, Library et le service d’identité partagent la même adresse IP. Library utilise le port `9443` et le service d’identité le port `8443`. Cette adresse IP est donnée à titre d’exemple. Utilisez les adresses réelles fournies par votre administrateur.

`https://192.168.10.20:9443` · `https://192.168.10.20:8443/realms/belge-library`

1. Depuis le poste Office, vérifiez que les deux adresses sont accessibles et que leurs certificats HTTPS sont approuvés. Ouvrez dans le Bloc-notes le fichier `BelgeSecure-Library-Connection.json` fourni par votre administrateur, puis saisissez ses cinq valeurs dans Office.
2. Connectez-vous avec le même compte. L’appartenance et les rôles restent associés au compte. La politique peut demander une MFA sur le nouveau poste.
3. Vérifiez que l’espace est visible. S’il manque, faites contrôler l’activation du compte, l’appartenance à l’organisation et le rôle dans cet espace.

<a name="notes-pdf-autosave-fr"></a>

### Enregistrer automatiquement les documents Notes et PDF dans Library

Ouvrez une note et un PDF depuis un espace Library où vous avez le droit de les modifier. Les deux documents s’ouvrent dans des onglets distincts de la même fenêtre Office.

1. **Activez l’enregistrement automatique dans chaque onglet.** Dans Notes, ouvrez **Travailler en bibliothèque**. Choisissez un intervalle, puis sélectionnez **Activer l’enregistrement automatique**. Passez à l’onglet PDF et répétez l’opération.

   [![Notes — Activation de l’enregistrement automatique dans le panneau Library](images/installation-handbook/autosave-guide-enable-notes-fr.png)](images/installation-handbook/autosave-guide-enable-notes-fr.png)

   [![PDF — Activation de l’enregistrement automatique dans le panneau Library](images/installation-handbook/autosave-guide-enable-pdf-fr.png)](images/installation-handbook/autosave-guide-enable-pdf-fr.png)

2. **Continuez à modifier les documents en cas de coupure.** Modifiez le texte de la note dans Notes et ajoutez, par exemple, deux pages vierges dans PDF. Lorsque l’enregistrement automatique se déclenche, Office conserve les modifications sur cet ordinateur en attendant leur envoi. Tant que l’avertissement de connexion est affiché, l’état en bas du panneau peut indiquer qu’un enregistrement est en cours ou qu’une nouvelle tentative est prévue.

   [![Notes — Enregistrement automatique en attente pendant la coupure de la connexion à Library](images/installation-handbook/autosave-guide-offline-notes-fr.png)](images/installation-handbook/autosave-guide-offline-notes-fr.png)

   [![PDF — Enregistrement automatique en attente pendant la coupure de la connexion à Library](images/installation-handbook/autosave-guide-offline-pdf-fr.png)](images/installation-handbook/autosave-guide-offline-pdf-fr.png)

3. **Vérifiez les documents depuis Library après la reconnexion.** Laissez les deux onglets ouverts jusqu’à ce que le panneau Library confirme les enregistrements. Fermez ensuite les deux documents. Revenez dans le même espace Library et rouvrez chaque document depuis la liste. Vérifiez le texte ajouté dans Notes, puis vérifiez que la liste des pages du PDF en contient désormais trois.

   [![Notes — Vérification de la modification dans le document rouvert depuis Library](images/installation-handbook/autosave-guide-reopened-notes-fr.png)](images/installation-handbook/autosave-guide-reopened-notes-fr.png)

   [![PDF — Vérification de la modification dans le document rouvert depuis Library](images/installation-handbook/autosave-guide-reopened-pdf-fr.png)](images/installation-handbook/autosave-guide-reopened-pdf-fr.png)

<a name="library-remove-access-fr"></a>

### Retirer l’accès à un espace pendant une session active

1. L’administrateur ouvre l’espace partagé dans Library. Dans **Gérer les accès**, il sélectionne **Modifier les accès → Retirer l’accès** sur la ligne de la personne concernée, puis applique la modification. Le rôle attribué dans cet espace est retiré.

   [![Écran de retrait de l’accès à l’espace](images/installation-handbook/membership-live-remove-role-fr.png)](images/installation-handbook/membership-live-remove-role-fr.png)

2. Sur l’autre ordinateur, l’onglet Office resté ouvert continue d’afficher le document déjà chargé.

   [![Onglet Office resté ouvert après le retrait de l’accès](images/installation-handbook/membership-live-revoked-open-fr.png)](images/installation-handbook/membership-live-revoked-open-fr.png)

3. Dans la version actuelle d’Office, l’espace partagé et ses documents disparaissent automatiquement de la liste quand le panneau Library est ouvert. La personne peut continuer à utiliser Library dans la même session. Après avoir fermé l’onglet du document, elle ne peut plus le rouvrir dans Library.

   [![L’espace partagé et le document disparaissent sans fermer la session Office](images/installation-handbook/membership-live-revoked-reopen-fr.png)](images/installation-handbook/membership-live-revoked-reopen-fr.png)

<a name="library-usage-nl"></a>

## Nederlands (BE)

Volg voor de eerste verbinding de Office-stappen in de installatiehandleiding. [Office voor het eerst verbinden](INSTALLATION-HANDBOOK.md#office-voor-het-eerst-verbinden).

<a name="library-another-computer-nl"></a>

### Een bestaande medewerker verbindt een andere computer

Bij een installatie op één server delen Library en de identiteitsdienst hetzelfde IP-adres. Library gebruikt poort `9443` en de identiteitsdienst poort `8443`. Dit IP-adres is een voorbeeld. Gebruik de werkelijke adressen die uw beheerder heeft opgegeven.

`https://192.168.10.20:9443` · `https://192.168.10.20:8443/realms/belge-library`

1. Controleer vanaf de Office-computer of beide adressen bereikbaar zijn en of hun HTTPS-certificaten worden vertrouwd. Open het bestand `BelgeSecure-Library-Connection.json` van uw beheerder in Kladblok en voer de vijf waarden in Office in.
2. Meld u aan met hetzelfde account. Het lidmaatschap en de ruimterollen blijven bij dat account. Het beleid kan op de nieuwe computer MFA vragen.
3. Controleer of uw ruimte zichtbaar is. Ontbreekt ze, laat dan het actieve account, lidmaatschap en uw ruimterol controleren.

<a name="notes-pdf-autosave-nl"></a>

### Notes- en PDF-documenten automatisch opslaan in Library

Open een notitie en een PDF uit een Library-ruimte waar u documenten mag bewerken. Beide documenten worden geopend in aparte tabbladen van hetzelfde Office-venster.

1. **Schakel automatisch opslaan in elk tabblad in.** Open in Notes **Werken in bibliotheek**. Kies een opslaginterval en selecteer **Automatisch opslaan inschakelen**. Ga naar het PDF-tabblad en herhaal dit.

   [![Notes — Automatisch opslaan inschakelen in het Library-paneel](images/installation-handbook/autosave-guide-enable-notes-nl.png)](images/installation-handbook/autosave-guide-enable-notes-nl.png)

   [![PDF — Automatisch opslaan inschakelen in het Library-paneel](images/installation-handbook/autosave-guide-enable-pdf-nl.png)](images/installation-handbook/autosave-guide-enable-pdf-nl.png)

2. **Werk verder als de verbinding wegvalt.** Bewerk de tekst van de notitie in Notes en voeg bijvoorbeeld twee lege pagina’s toe in PDF. Zodra automatisch opslaan aan de beurt is, bewaart Office de wijzigingen op deze computer om ze later door te sturen. Zolang de verbindingswaarschuwing zichtbaar is, kan onderaan het paneel **Opslaan…** staan tijdens een poging en een melding over een nieuwe poging tussen twee pogingen.

   [![Notes — Automatische opslag in afwachting tijdens de onderbreking van de Library-verbinding](images/installation-handbook/autosave-guide-offline-notes-nl.png)](images/installation-handbook/autosave-guide-offline-notes-nl.png)

   [![PDF — Automatische opslag in afwachting tijdens de onderbreking van de Library-verbinding](images/installation-handbook/autosave-guide-offline-pdf-nl.png)](images/installation-handbook/autosave-guide-offline-pdf-nl.png)

3. **Controleer de documenten na het herstellen van de verbinding.** Houd beide tabbladen open totdat het Library-paneel de opslag bevestigt. Sluit daarna beide documenten. Ga terug naar dezelfde ruimte in Library en open elk document opnieuw vanuit de lijst. Controleer de toegevoegde tekst in Notes en controleer of de paginalijst van de PDF nu drie pagina’s telt.

   [![Notes — De wijziging controleren in het opnieuw vanuit Library geopende document](images/installation-handbook/autosave-guide-reopened-notes-nl.png)](images/installation-handbook/autosave-guide-reopened-notes-nl.png)

   [![PDF — De wijziging controleren in het opnieuw vanuit Library geopende document](images/installation-handbook/autosave-guide-reopened-pdf-nl.png)](images/installation-handbook/autosave-guide-reopened-pdf-nl.png)

<a name="library-remove-access-nl"></a>

### Toegang tot een ruimte intrekken tijdens een actieve sessie

1. De beheerder opent de gedeelde ruimte in Library. Onder **Toegang beheren** kiest de beheerder op de rij van de medewerker **Toegang wijzigen → Toegang verwijderen** en past de wijziging toe. De toegekende rol in die ruimte vervalt.

   [![Scherm om toegang tot de ruimte in te trekken](images/installation-handbook/membership-live-remove-role-nl.png)](images/installation-handbook/membership-live-remove-role-nl.png)

2. Op de andere computer blijft het geopende Office-tabblad het eerder geladen document weergeven.

   [![Open Office-tabblad nadat de toegang is ingetrokken](images/installation-handbook/membership-live-revoked-open-nl.png)](images/installation-handbook/membership-live-revoked-open-nl.png)

3. In de huidige Office-versie verdwijnen de gedeelde ruimte en de documenten automatisch uit de lijst terwijl het Library-venster openstaat. De medewerker kan Library in dezelfde sessie blijven gebruiken. Na het sluiten van het documenttabblad kan de medewerker het document niet opnieuw openen vanuit Library.

   [![De gedeelde ruimte en het document verdwijnen terwijl de Office-sessie actief blijft](images/installation-handbook/membership-live-revoked-reopen-nl.png)](images/installation-handbook/membership-live-revoked-reopen-nl.png)

<a name="library-usage-de"></a>

## Deutsch

Folgen Sie für die erste Verbindung den Office-Schritten im Installationshandbuch. [Office zum ersten Mal verbinden](INSTALLATION-HANDBOOK.md#office-zum-ersten-mal-verbinden).

<a name="library-another-computer-de"></a>

### Ein vorhandener Mitarbeiter verbindet einen anderen Computer

Bei einer Installation auf einem Server nutzen Library und der Identitätsdienst dieselbe IP-Adresse. Library verwendet Port `9443` und der Identitätsdienst Port `8443`. Diese IP-Adresse ist ein Beispiel. Verwenden Sie die tatsächlichen Adressen, die Sie von Ihrer Administration erhalten haben.

`https://192.168.10.20:9443` · `https://192.168.10.20:8443/realms/belge-library`

1. Prüfen Sie vom Office-Rechner aus, ob beide Adressen erreichbar sind und ob ihren HTTPS-Zertifikaten vertraut wird. Öffnen Sie die von Ihrer Administration bereitgestellte Datei `BelgeSecure-Library-Connection.json` im Editor und tragen Sie die fünf Werte in Office ein.
2. Melden Sie sich mit demselben Konto an. Bestehende Mitgliedschaften und Bereichsrollen gelten für das Konto weiter. Die Richtlinie kann auf dem neuen Computer MFA verlangen.
3. Prüfen Sie, ob der Bereich angezeigt wird. Fehlt er, lassen Sie das aktive Konto, die Mitgliedschaft und die Bereichsrolle prüfen.

<a name="notes-pdf-autosave-de"></a>

### Notes- und PDF-Dokumente automatisch in Library speichern

Öffnen Sie eine Notiz und eine PDF-Datei aus einem Library-Bereich, in dem Sie Dokumente bearbeiten dürfen. Beide Dokumente erscheinen in eigenen Tabs desselben Office-Fensters.

1. **Aktivieren Sie das automatische Speichern in beiden Tabs.** Öffnen Sie in Notes **In Bibliothek arbeiten**. Wählen Sie ein Speicherintervall und dann **Automatisches Speichern aktivieren**. Wechseln Sie zum PDF-Tab und wiederholen Sie den Vorgang.

   [![Notes — Automatisches Speichern im Library-Bereich aktivieren](images/installation-handbook/autosave-guide-enable-notes-de.png)](images/installation-handbook/autosave-guide-enable-notes-de.png)

   [![PDF — Automatisches Speichern im Library-Bereich aktivieren](images/installation-handbook/autosave-guide-enable-pdf-de.png)](images/installation-handbook/autosave-guide-enable-pdf-de.png)

2. **Arbeiten Sie bei einem Verbindungsabbruch weiter.** Bearbeiten Sie den Notiztext in Notes und fügen Sie beispielsweise zwei leere Seiten in PDF hinzu. Sobald der automatische Speichervorgang fällig ist, hält Office die Änderungen auf diesem Computer zur späteren Übertragung bereit. Solange die Verbindungswarnung sichtbar ist, kann unten im Bereich während eines Versuchs **Wird gespeichert…** und zwischen den Versuchen ein Hinweis auf den nächsten Versuch angezeigt werden.

   [![Notes — Ausstehender Speichervorgang bei unterbrochener Verbindung zu Library](images/installation-handbook/autosave-guide-offline-notes-de.png)](images/installation-handbook/autosave-guide-offline-notes-de.png)

   [![PDF — Ausstehender Speichervorgang bei unterbrochener Verbindung zu Library](images/installation-handbook/autosave-guide-offline-pdf-de.png)](images/installation-handbook/autosave-guide-offline-pdf-de.png)

3. **Prüfen Sie die Dokumente nach Wiederherstellung der Verbindung.** Lassen Sie beide Tabs offen, bis der Library-Bereich das Speichern bestätigt. Schließen Sie dann beide Dokumente. Kehren Sie zum selben Bereich in Library zurück und öffnen Sie jedes Dokument erneut aus der Liste. Prüfen Sie den ergänzten Text in Notes. Kontrollieren Sie in PDF, ob die Seitenliste jetzt drei Seiten enthält.

   [![Notes — Änderung im erneut aus Library geöffneten Dokument prüfen](images/installation-handbook/autosave-guide-reopened-notes-de.png)](images/installation-handbook/autosave-guide-reopened-notes-de.png)

   [![PDF — Änderung im erneut aus Library geöffneten Dokument prüfen](images/installation-handbook/autosave-guide-reopened-pdf-de.png)](images/installation-handbook/autosave-guide-reopened-pdf-de.png)

<a name="library-remove-access-de"></a>

### Bereichszugriff während einer aktiven Sitzung entziehen

1. Die Verwaltung öffnet den gemeinsamen Bereich in Library. Unter **Zugriff verwalten** wählt sie in der Zeile der betreffenden Person **Zugriff ändern → Zugriff entfernen** und übernimmt die Änderung. Damit entfällt die für diesen Bereich vergebene Rolle.

   [![Maske zum Entziehen des Bereichszugriffs](images/installation-handbook/membership-live-remove-role-de.png)](images/installation-handbook/membership-live-remove-role-de.png)

2. Auf dem anderen Computer zeigt der geöffnete Office-Tab weiterhin das bereits geladene Dokument an.

   [![Geöffneter Office-Tab nach dem Entzug des Zugriffs](images/installation-handbook/membership-live-revoked-open-de.png)](images/installation-handbook/membership-live-revoked-open-de.png)

3. In der aktuellen Office-Version verschwinden der gemeinsame Bereich und seine Dokumente automatisch aus der Liste, während die Library-Ansicht geöffnet ist. Die Person kann Library in derselben Sitzung weiterverwenden. Nach dem Schließen des Dokument-Tabs lässt sich das Dokument in Library nicht erneut öffnen.

   [![Der gemeinsame Bereich und das Dokument verschwinden bei weiterhin aktiver Office-Sitzung](images/installation-handbook/membership-live-revoked-reopen-de.png)](images/installation-handbook/membership-live-revoked-reopen-de.png)

[Back to Library](../README.md) · [Office connection guide](https://github.com/OnayGencturk/belge-secure-office/blob/main/docs/LIBRARY.md)
