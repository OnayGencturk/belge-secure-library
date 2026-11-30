# Belge Secure Library

[English](#en) · [Türkçe](#tr) · [Français](#fr) · [Nederlands (BE)](#nl-be) · [Deutsch](#de)

<a name="en"></a>

## English

### Save and restore in Library

Follow an editor saving from Office to an authorized team space. Then see how an administrator restores an encrypted repository backup to a separate destination.

#### 1. Save to an approved area

Open the document from an approved Library area in Office. Save your changes with edit permission. For local copies, use the save location and protection rule approved by your organisation in Business.

![Library-linked document saved in the Docs tab in Office](images/step-by-step/en-save.webp)

#### 2. Check the encrypted revision

Return to the same area in Library. Check the new revision number and Library encryption. Your organisation sets the version retention policy.

![New document revision and encryption status in the Library area](images/step-by-step/en-storage.webp)

#### 3. Create an encrypted backup

In Library Administration, start a repository backup in Backups. Check that the backup you intend to restore has completed.

![Completed encrypted repository backup in Library Administration](images/step-by-step/en-backup.webp)

#### 4. Restore to a new location

Open the Library recovery guide. An authorised administrator uses the encrypted backup and required keys to restore to a separate new destination on the server. Check the restored document and its revision.

The restoration runs on the server. This screen shows the recovery instructions.

![Library recovery guide explaining how to restore](images/step-by-step/en-recovery.webp)

### MFA, roles and encrypted storage

Set the sign-in policy in Administration, then choose access roles and encrypted document storage for a shared area.

#### 1. Set the MFA policy

Open Administration → Sign-in security. Choose verification at every sign-in, once per calendar day or on a new device. For the daily option, select its time zone. Select Apply and sign in again.

Once MFA is enabled, users without an authenticator enroll one at their next sign-in.

![Library Administration shows four sign-in options with MFA at every sign-in selected.](images/step-by-step/en-mfa.webp)

#### 2. Assign an area role

In Libraries, open the shared area and select Manage access. Choose Add member to add an existing organisation user to this area, or Change access for an existing area member. Select the user and the Owner, Editor or Reader role, then apply.

Readers can open documents. Saving changes back to Library requires editing permission.

![The Library shared-area access table shows owner, editor and reader roles.](images/step-by-step/en-roles.webp)

#### 3. Choose a separate encrypted document store

As the area owner, open the shared area and select Document storage. Choose a disk or mounted network store already registered by your administrator, then select Apply.

The choice affects new saves. Existing versions stay in their original locations. Bsecure-encrypted documents are written to the store while the local catalogue and protected keys stay on the Library server.

![A separate encrypted document disk is selected in the Library Document storage dialog.](images/step-by-step/en-separate-storage.webp)

<a name="tr"></a>

## Türkçe

### Library’de kaydedin ve geri yükleyin

Bir düzenleyicinin Office’ten yetkili ekip alanına kaydetmesini izleyin. Ardından yöneticinin şifreli depo yedeğini ayrı bir hedefe nasıl geri yüklediğini görün.

#### 1. Yetkili alana kaydedin

Kurumun izin verdiği Library alanındaki belgeyi Office’te açın. Düzenleme yetkinizle değişiklikleri kaydedin. Yerel çıktı gerekiyorsa Business’ta kurumun izin verdiği kayıt konumunu ve koruma kuralını kullanın.

![Library bağlantılı belge Office’in Docs sekmesinde kaydedildi](images/step-by-step/tr-save.webp)

#### 2. Şifreli sürümü kontrol edin

Library’de aynı alana dönün. Yeni sürüm numarasını ve kütüphane şifrelemesini kontrol edin. Sürüm saklama sürelerini kurum politikası belirler.

![Library ortak alanında yeni belge sürümü ve şifreleme durumu](images/step-by-step/tr-storage.webp)

#### 3. Şifreli yedeği oluşturun

Library yönetiminde Yedekler bölümünden depo yedeğini başlatın. Kurtarmada kullanacağınız yedeğin tamamlandığını kontrol edin.

![Library yönetiminde tamamlanmış şifreli depo yedeği](images/step-by-step/tr-backup.webp)

#### 4. Yeni bir konuma geri yükleyin

Library’nin Kurtarma kılavuzunu açın. Yetkili yönetici, şifreli yedeği ve gerekli anahtarları kullanarak sunucuda ayrı, yeni bir hedefe geri yükler. Kurtarılan belgeyi ve sürümünü kontrol edin.

Geri yükleme işlemi sunucuda yapılır. Bu ekran kurtarma talimatlarını gösterir.

![Library’nin geri yükleme işlemini açıklayan Kurtarma kılavuzu](images/step-by-step/tr-recovery.webp)

### MFA, roller ve şifreli depo

Yönetimden oturum açma politikasını ayarlayın. Ardından ortak alanın erişim rollerini ve şifreli belge deposunu seçin.

#### 1. MFA politikasını ayarlayın

Yönetim → Giriş güvenliği’ni açın. Her girişte, takvim gününde bir kez veya yeni cihazda doğrulamayı seçin. Günlük yöntemde saat dilimini belirleyin. Uygula ve yeniden giriş yap’a tıklayın.

MFA açıkken doğrulayıcı kaydı olmayan kullanıcılar sonraki girişte bir doğrulayıcı kurar.

![Library yönetiminde dört giriş seçeneği ve seçili Her girişte MFA politikası.](images/step-by-step/tr-mfa.webp)

#### 2. Kullanıcıya alan rolü verin

Kütüphaneler’den ilgili ortak alanı açın ve Erişimi yönet’e gidin. Kurumda kayıtlı bir kullanıcıyı alana almak için Üye ekle’yi, mevcut alan üyesi için Erişimi değiştir’i seçin. Kullanıcıyı ve Sahip, Düzenleyici veya Okuyucu rolünü seçip uygulayın.

Okuyucu belgeyi açabilir. Değişiklikleri Library’ye kaydetmek için düzenleme yetkisi gerekir.

![Library ortak alanının erişim tablosunda sahip, düzenleyici ve okuyucu rolleri.](images/step-by-step/tr-roles.webp)

#### 3. Ayrı şifreli belge deposunu seçin

Alan sahibi olarak ortak alanı açıp Belge depolama’ya gidin. Yöneticinin önceden tanımladığı disk veya bağlı ağ deposunu seçin ve Uygula’ya tıklayın.

Seçim yeni kayıtları etkiler. Eski sürümler önceki konumlarında kalır. Bsecure ile şifreli belgeler depoya yazılırken yerel katalog ve korumalı anahtarlar Library sunucusunda kalır.

![Library’nin Belge depolama penceresinde ayrı şifreli belge diski seçili.](images/step-by-step/tr-separate-storage.webp)

<a name="fr"></a>

## Français

### Enregistrer et restaurer dans Library

Suivez un éditeur qui enregistre depuis Office dans un espace d’équipe autorisé. Voyez ensuite comment l’administrateur restaure une sauvegarde chiffrée du dépôt vers une destination distincte.

#### 1. Enregistrer dans un espace autorisé

Ouvrez dans Office le document de l’espace Library autorisé. Enregistrez vos modifications avec le droit d’édition. Pour une copie locale, utilisez l’emplacement et la règle de protection validés dans Business par votre organisation.

![Document lié à Library enregistré dans l’onglet Docs d’Office](images/step-by-step/fr-save.webp)

#### 2. Vérifier la version chiffrée

Revenez au même espace dans Library. Vérifiez le nouveau numéro de version et le chiffrement Library. L’organisation fixe la durée de conservation des versions.

![Nouvelle version du document et état du chiffrement dans Library](images/step-by-step/fr-storage.webp)

#### 3. Créer une sauvegarde chiffrée

Dans l’administration de Library, lancez une sauvegarde du dépôt depuis la rubrique Sauvegardes. Vérifiez que la sauvegarde à restaurer est terminée.

![Sauvegarde chiffrée du dépôt terminée dans l’administration de Library](images/step-by-step/fr-backup.webp)

#### 4. Restaurer vers un nouvel emplacement

Ouvrez le guide de restauration Library. Un administrateur autorisé restaure la sauvegarde chiffrée sur le serveur vers un nouvel emplacement dédié, avec les clés requises. Vérifiez le document restauré et sa version.

La restauration s’effectue sur le serveur. Cet écran présente les instructions.

![Guide de restauration Library](images/step-by-step/fr-recovery.webp)

### MFA, rôles et stockage chiffré

Réglez la politique de connexion dans Administration, puis définissez les rôles d’accès et le stockage chiffré d’un espace partagé.

#### 1. Régler la politique MFA

Ouvrez Administration → Sécurité de connexion. Choisissez la vérification à chaque connexion, une fois par jour calendaire ou sur un nouvel appareil. Pour l’option quotidienne, choisissez le fuseau horaire. Sélectionnez Appliquer et se reconnecter.

Une fois la MFA activée, les utilisateurs sans authentificateur en configurent un à leur prochaine connexion.

![L’administration de Library présente quatre options de connexion, avec la MFA à chaque connexion sélectionnée.](images/step-by-step/fr-mfa.webp)

#### 2. Attribuer un rôle dans un espace

Dans Bibliothèques, ouvrez l’espace partagé et choisissez Gérer les accès. Sélectionnez Ajouter un membre pour ajouter à l’espace un compte de l’organisation, ou Modifier l’accès pour un membre de l’espace. Choisissez le compte et le rôle de propriétaire, éditeur ou lecteur, puis appliquez.

Les lecteurs peuvent ouvrir les documents. L’enregistrement des modifications dans Library requiert le droit de modification.

![Le tableau des accès Library présente les rôles de propriétaire, d’éditeur et de lecteur.](images/step-by-step/fr-roles.webp)

#### 3. Choisir un stockage chiffré distinct

En tant que propriétaire, ouvrez l’espace partagé et sélectionnez Stockage des documents. Choisissez un disque ou un partage réseau monté, déjà enregistré par l’administrateur, puis sélectionnez Appliquer.

Le choix concerne les nouveaux enregistrements. Les versions existantes restent à leur emplacement d’origine. Les documents chiffrés par Bsecure sont enregistrés dans le stockage et le catalogue local ainsi que les clés protégées restent sur le serveur Library.

![Un disque distinct de documents chiffrés est sélectionné dans la fenêtre de stockage de Library.](images/step-by-step/fr-separate-storage.webp)

<a name="nl-be"></a>

## Nederlands (BE)

### Opslaan en herstellen in Library

Volg hoe een bewerker vanuit Office opslaat in een teamruimte waarvoor toegang is verleend. Bekijk daarna hoe een beheerder een versleutelde back-up naar een aparte bestemming terugzet.

#### 1. Sla op in een toegestane ruimte

Open het document uit een goedgekeurde Library-ruimte in Office. Sla met bewerkrechten uw wijzigingen op. Gebruik voor lokale kopieën de door uw organisatie goedgekeurde opslaglocatie en beschermingsregel in Business.

![Aan Library gekoppeld document opgeslagen in het Docs-tabblad van Office](images/step-by-step/nl-BE-save.webp)

#### 2. Controleer de versleutelde versie

Ga terug naar dezelfde ruimte in Library. Controleer het nieuwe versienummer en de bibliotheekversleuteling. Uw organisatie bepaalt het beleid voor versiebehoud.

![Nieuwe documentversie en versleutelingsstatus in Library](images/step-by-step/nl-BE-storage.webp)

#### 3. Maak een versleutelde back-up

Start in Library-beheer bij Back-ups een back-up van de documentopslag. Controleer dat de back-up die u wilt herstellen voltooid is.

![Voltooide versleutelde back-up in Library-beheer](images/step-by-step/nl-BE-backup.webp)

#### 4. Herstel naar een nieuwe locatie

Open de herstelgids van Library. Een bevoegde beheerder herstelt op de server naar een nieuwe, afzonderlijke bestemming met de versleutelde back-up en de vereiste sleutels. Controleer het herstelde document en de versie.

Het herstel gebeurt op de server. Dit scherm toont de herstelinstructies.

![Herstelgids van Library](images/step-by-step/nl-BE-recovery.webp)

### MFA, rollen en versleutelde opslag

Stel het aanmeldbeleid in via Beheer. Kies daarna de toegangsrollen en de versleutelde documentopslag voor een gedeelde ruimte.

#### 1. Stel het MFA-beleid in

Open Beheer → Aanmeldbeveiliging. Kies verificatie bij elke aanmelding, eenmaal per kalenderdag of op een nieuw toestel. Kies bij dagelijkse verificatie de tijdzone. Pas het beleid toe en meld u opnieuw aan.

Na het inschakelen van MFA stellen gebruikers zonder authenticator die bij de volgende aanmelding in.

![Library Beheer toont vier aanmeldopties, met MFA bij elke aanmelding geselecteerd.](images/step-by-step/nl-BE-mfa.webp)

#### 2. Wijs een gebruiker een rol toe

Open de gedeelde ruimte onder Bibliotheken en kies Toegang beheren. Kies Lid toevoegen om een bestaande gebruiker van de organisatie toe te voegen, of Toegang wijzigen voor een bestaand lid van de ruimte. Selecteer de gebruiker en de rol Eigenaar, Bewerker of Lezer en pas de wijziging toe.

Een lezer kan documenten openen. Om wijzigingen in Library op te slaan, hebt u bewerkingsrechten nodig.

![De toegangstabel van een gedeelde Library-ruimte toont de rollen Eigenaar, Bewerker en Lezer.](images/step-by-step/nl-BE-roles.webp)

#### 3. Kies een aparte versleutelde documentopslag

Open als eigenaar de gedeelde ruimte en kies Documentopslag. Selecteer een schijf of gekoppelde netwerklocatie die de beheerder vooraf heeft geregistreerd en kies Toepassen.

De keuze geldt voor nieuwe opslagacties. Bestaande versies blijven op hun oorspronkelijke locatie. Bsecure-versleutelde documenten gaan naar de opslag, terwijl de lokale catalogus en beschermde sleutels op de Library-server blijven.

![In het Library-venster voor documentopslag is een aparte schijf voor versleutelde documenten geselecteerd.](images/step-by-step/nl-BE-separate-storage.webp)

<a name="de"></a>

## Deutsch

### In Library speichern und wiederherstellen

Sehen Sie, wie ein Bearbeiter aus Office in einem freigegebenen Teambereich speichert. Danach stellt ein Administrator eine verschlüsselte Repository-Sicherung an einem separaten Ziel wieder her.

#### 1. Im zugelassenen Bereich speichern

Öffnen Sie das Dokument aus einem zugelassenen Library-Bereich in Office. Speichern Sie Ihre Änderungen mit Bearbeitungsrechten. Nutzen Sie für lokale Kopien den in Business genehmigten Speicherort und die Schutzregel Ihrer Organisation.

![Mit Library verknüpftes Dokument in der Docs-Registerkarte von Office gespeichert](images/step-by-step/de-save.webp)

#### 2. Verschlüsselte Version prüfen

Kehren Sie zum selben Library-Bereich zurück. Prüfen Sie die neue Versionsnummer und die Bibliotheksverschlüsselung. Ihre Organisation legt die Aufbewahrungsregeln für Versionen fest.

![Neue Dokumentversion und Verschlüsselungsstatus in Library](images/step-by-step/de-storage.webp)

#### 3. Verschlüsselte Sicherung erstellen

Starten Sie in der Library-Verwaltung unter Sicherungen eine Sicherung des Dokumentenspeichers. Prüfen Sie, ob die gewünschte Sicherung abgeschlossen ist.

![Abgeschlossene verschlüsselte Sicherung in der Library-Verwaltung](images/step-by-step/de-backup.webp)

#### 4. An einem neuen Ort wiederherstellen

Öffnen Sie die Wiederherstellungsanleitung in Library. Eine berechtigte Person stellt die verschlüsselte Sicherung mit den erforderlichen Schlüsseln auf dem Server an einem separaten neuen Ziel wieder her. Prüfen Sie das Dokument und seine Version.

Die Wiederherstellung erfolgt auf dem Server. Diese Ansicht zeigt die Anleitung.

![Wiederherstellungsanleitung in Library](images/step-by-step/de-recovery.webp)

### MFA, Rollen und verschlüsselter Speicher

Legen Sie die Anmelderichtlinie in der Verwaltung fest. Wählen Sie anschließend Zugriffsrollen und den verschlüsselten Dokumentenspeicher für einen gemeinsamen Bereich.

#### 1. MFA-Richtlinie festlegen

Öffnen Sie Verwaltung → Anmeldesicherheit. Wählen Sie die Bestätigung bei jeder Anmeldung, einmal pro Kalendertag oder auf einem neuen Gerät. Legen Sie für die tägliche Prüfung die Zeitzone fest. Übernehmen Sie die Einstellung und melden Sie sich erneut an.

Nach der Aktivierung richten Benutzer ohne Authenticator diesen bei der nächsten Anmeldung ein.

![Die Library-Verwaltung zeigt vier Anmeldeoptionen. MFA bei jeder Anmeldung ist ausgewählt.](images/step-by-step/de-mfa.webp)

#### 2. Eine Bereichsrolle vergeben

Öffnen Sie unter Bibliotheken den gemeinsamen Bereich und wählen Sie Zugriff verwalten. Wählen Sie Mitglied hinzufügen, um ein bestehendes Organisationskonto aufzunehmen, oder Zugriff ändern für ein vorhandenes Bereichsmitglied. Wählen Sie das Konto und die Rolle Eigentümer, Bearbeiter oder Leser und übernehmen Sie die Änderung.

Leser können Dokumente öffnen. Zum Zurückspeichern von Änderungen in Library sind Bearbeitungsrechte nötig.

![Die Zugriffstabelle des gemeinsamen Bereichs in Library zeigt Eigentümer, Bearbeiter und Leser.](images/step-by-step/de-roles.webp)

#### 3. Separaten verschlüsselten Dokumentenspeicher wählen

Öffnen Sie als Eigentümer den gemeinsamen Bereich und wählen Sie Dokumentenspeicher. Wählen Sie einen zuvor registrierten Datenträger oder eine eingebundene Netzwerkfreigabe und übernehmen Sie die Auswahl.

Die Auswahl gilt für neue Speichervorgänge. Frühere Versionen bleiben am ursprünglichen Ort. Bsecure-verschlüsselte Dokumente landen im gewählten Speicher. Der lokale Katalog und die geschützten Schlüssel bleiben auf dem Library-Server.

![Im Library-Dialog für den Dokumentenspeicher ist ein separater verschlüsselter Dokumentendatenträger ausgewählt.](images/step-by-step/de-separate-storage.webp)
