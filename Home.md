# Installation
## Webserver und Datenbank einrichten
Der Domainname, unter dem die PHP-Webanwendung im Netzwerk ansprechbar ist, kann frei konfiguriert werden. In den weiteren Beispielen wird zur Veranschaulichung der Domainname https://datenschutz.meinname.intern genutzt. Die DNS-Einrichtung zwecks Bekanntmachung dieses Namens im Netzwerk ist nicht Gegenstand dieses Handbuches. Auch die Einrichtung des Webservers mit PHP und MySQL ist nicht Gegenstand dieses Handbuchs; es kann ein beliebiges System als Webserver benutzt werden. Die Kombination Linux, Apache, MySQL und PHP haben sich in der praxis bewährt.  
Um die Funktionsfähigkeit des Servers für die nächsten Arbeitsschritte zu prüfen, kann kurzzeitig auf dem Webserver im „Document-Root“-Verzeichnis eine PHP-Datei namens „test.php“ mit folgendem Inhalt angelegt werden:

`<?php`

`phpinfo();`

`?>`

Werden jetzt im Browser beim Aufruf der URL https://datenschutz.meinname.intern/test.php  die Infos zur vorhandenen PHP-Umgebung eingeblendet, ist der Webserver für die nächsten Arbeitsschritte vorbereitet. 
ACHTUNG: Bitte nicht vergessen die Datei „test.php“ jetzt wieder zu löschen!
Die Installation der MySQL-Datenbank auf dem Server ist ebenfalls nicht Bestandteil dieser Dokumentation. Eine Datenbank muss vorhanden sein. Der Datenbankname kann frei gewählt werden. Die Zugangsdaten zur MySQL-Datenbank werden im weieren Arbeitsschritt benötigt.

## PHP-Webanwendung herunterladen und einrichten 

Um die Webanwendung zu installieren, sind serverseitig keine besonderen technischen Voraussetzungen nötig.
### INSTALLATION
SSH-Login auf dem Webserver, Software herunterladen, einige Verzeichnisse anlegen sowie die passenden Berechtigungen setzen:

`cd /var/www/html/`

`git  clone  https://github.com/lkdh/dsgvo-webanwendung.git  .`

`mv config-dist.php.txt /var/www/config.php`

`mkdir /var/www/release`

`mkdir /var/www/uploads`

`mkdir /var/www/ftpconfig`

`chown www-data: /var/www/release`

`chown www-data: /var/www/uploads`

### ZUGANG FÜR DIE DATENBANK EINRICHTEN
Bitte die Datei /var/www/config_system.php mit beliebigen Editor aufrufen und die MySQL-Zugangsdaten hinterlegen:

`define("MYSQL_PASSWORT","HierDeinDatenbankPasswort");`

`define("MYSQL_USER","datenschutz");`

`define("MYSQL_DATENBANK","datenschutz");`

`define("MYSQL_SERVER","localhost");`

### DEBUG-MODUS EIN-/AUSSCHALTEN
Die Konfigurationsdatei / var/www/config_system.php enthält noch einige zusätzliche Einstellungen,  die zum jetzigen Zeitpunkt der Installation aber noch nicht relevant sind. Die Details werden später erläutert. Ein Konfigurationseintrag soll an diese Stelle aber nicht unerwähnt bleiben. Tritt zu irgendeinem Installationszeitpunkt oder auch später im laufenden Betrieb ein Problem auf, kann die Ursache leicht erforscht werden, indem der Debug-Modus eingeschaltet wird. Details zur möglichen Ursache oder zu den Fehlern werden dann im Browser zusätzlich eingeblendet. Der Debug-Modus kann mithilfe der folgender Konfigurationszeile angepasst werden:

`ini_set("display_errors","0");`

Bedeutung:  Wert 0=Debug-Modus aus (Standard)  / Wert 1=Debug-Modus einschalten

### SPEICHERORT FÜR DATEIEN FESTLEGEN
In der Konfigurationsdatei / var/www/config_system.php müssen die folgenden beiden Verzeichnisse, die bereits unter Schritt a) erzeugt wurden, jetzt der Webanwendung bekanntgegeben werden:

`define("PDF_FOLDER","/var/www/release/");`

`define("UPLOAD_FOLDER","/var/www/uploads/");`

Im Verzeichnis PDF_FOLDER legt die Webanwendung später ihre PDF-Dokumente ab, die von ihr selbst automatisch generiert werden. Das Verzeichnis UPLOAD_FOLDER hingegen hält alle von Nutzern hochgeladenen Dateien aus externer Quelle vor. Dies sind alle Logos sowie fremde PDF-Dateien.  Es spielt keine Rolle, ob die Webanwendung mit einem oder mit mehreren Mandanten betrieben wird, serverseitig werden alle Dateien in diesen beiden Storage-Verzeichnissen abgelegt.   

Die Webanwendung kann unter dem gewünschten Domainnamen, der auf dem Webserver eingerichtet wurde,  bereits zu diesem Zeitpunkt im Browser aufgerufen werden:
https://datenschutz.meinname.intern  

**Hinweis:**
**Das Login ist zwar zu diesem Zeitpunkt jetzt noch nicht möglich, es sollte jedoch **
**bereits die Begrüßungsseite der Webanwendung angezeigt werden.**

Das SQL Schema kann hier bezogen werden: https://github.com/lkdh/dsgvo-webanwendung/blob/master/schema.sql
Dort sind die nötigen Informationen enthalten, um die Datenbanktabellen zu erzeugen. Diese Infos sind in Form von SQL-Kommandos vorhandenen und können mithilfe einer zusätzlichen Weboberfläche (z.B. PhpMyAdmin) in die Datenbank eingespielt werden,  sofern ein solches Tool auf dem Webserver installiert ist. Ansonsten können die SQL-Kommandos auf der Command-Line mithilfe des mysql-Kommandos in die Datenbank eingelesen werden - z.B. hätte hier die Datenbank den Namen „datenschutz“:

`mysql –u MYSQLBENUTZERNAME –p –D datenschutz < schema.sql`

### Webanwendung mit dem LDAP/AD verbinden
Alle Benutzergruppen im Windows Active-Directory, mit denen die DSGVO-Webanwendung sprechen soll, werden in einer eigens dafür angelegten OU abgelegt. Die OU ist das Verbindungsglied zwischen der Webanwendung und dem AD. Welchen Namen diese OU im Active Directory bekommt, spielt keine Rolle. Der Name der OU muss in der Konfigurationsdatei / var/www/config_system.php im Feld AD_GROUPBASE_DN benannt werden. Als OU könnte beispielsweise die Bezeichnung sync-dsgvo benutzt werden. 
Die OU muss nicht im Stammverzeichnis des AD liegen. Die OU kann an beliebiger Stelle im AD verortet sein. Der Pfad zur OU wird der Webanwendung in der Konfigurationsdatei /var/www/config_system.php über das Feld AD_BASEDN bekanntgemacht. 
Da das Active Directory nicht ohne weiteres frei zugänglich ist, ist ein Windows-Nutzerkonto nötig, mithilfe dessen auf das AD zugegriffen wird. Die DSGVO-Webanwendung nutzt diesen Account, um den ständigen Abgleich/Sync mit dem Verzeichnisdienst durchzuführen. Das Windows-Nutzerkonto und das Passwort werden in der Konfigurationsdatei /var/www/ config_system.php in den beiden Feldern AD_BINDUSER und AD_BINDPASSWORD hinterlegt werden. Besondere Berechtigungen benötigt dieser Benutzer nicht, auf die OU sync-dsgvo wird findet lediglich ein lesender Zugriff statt. 
Die Nutzergruppen, die in der OU sync-dsgvo erzeugt werden, müssen im Gruppennamen mit einer einheitlichen kurzen Bezeichnung beginnen. Diese Bezeichnung wird in der Konfigurationsdatei /var/www/config_system.php im Feld AD_GROUP_PREFIX hinterlegt.
Hier ein Beispiel, wie die Einrichtung des AD-Zugriffs mithilfe der Konfigurationsdatei /var/www/config_system.php exemplarisch geschehen könnte. Die IP-Adresse 192.168.0.1 ist in diesem Beispiel der Windows-Server, der für die AD-Kommunikation angesprochen wird:

`define("AD_HOST "192.168.0.1");`

`define("AD_BINDUSER "HierDeinWindowsBenutzername");`

`define("AD_BINDPASSWORD, "12345");`

`define("AD_BASEDN, "DC=lkdh,DC=local");`

`define("AD_GROUPBASE_DN, "sync-dsgvo");`

`define("AD_GROUP_PREFIX,"dsgvo");`

Sobald die o.a. Einträge in der Konfigurationsdatei /var/www/config.php gespeichert sind, kann die Webanwendung im Browser über die URL https://datenschutz.meinname.intern aufgerufen. Zu diesem Zeitpunkt ist der Loginversuch mit einem Windows-Benutzerkonto bereits möglich. Die Webanwendung wird diesen Versuch zunächst natürlich noch abweisen, da nirgendwo Gruppen existieren und dementsprechend noch keine Gruppenmitglieder bestimmt sind, die sich anmelden dürfen. 
Wichtig, die Verbindung testen!

Der Loginversuch ist zu diesem Zeitpunkt möglich! Es kann noch keine Anmeldung vollzogen werden, weil noch keine Gruppen in der OU vorhanden sind. Erscheint beim ersten Loginversuch jetzt die Meldung „Sie wurden noch keiner Organisation zugewiesen!“, ist alles im grünen Bereich. Dann ist zu diesem Zeitpunkt bereits sichergestellt, dass die Webanwendung erfolgreich mit dem AD kommunizieren kann. Die Verbindung funktioniert dann also wie erwartet. Erscheint hingegen eine andere Fehlermeldung, dann müssen die Einstellungen in der Konfigurationsdatei /var/www/ config_system.php kontrolliert werden oder eine Firewall verhindert möglicherweise auf Netzwerkebene den Zugriff auf das AD. Sollte das der Fall sein,  hilft das Einschalten des unter Schritt 2c) genannten Debug-Modus. Das echte Login wird erst zu einem späteren Zeitpunkt möglich werden, sobald die AD-Gruppen eingerichtet werden. Das erfolgt in den weiteren Arbeitsschritten.

### Wichtige Info zum Gruppennamen (AD-Anbindung) 
Um Benutzern ein Login für die Webanwendung einzurichten, müssen in der OU sync-dsgvo 
AD-Gruppen angelegt werden. Der Name jeder AD-Gruppe spielt dabei eine sehr wichtige Rolle. Mithilfe der richtigen Bezeichnung für die AD-Gruppe wird der Zugriff auf die Webanwendung gesteuert. Der Name einer AD-Gruppe besteht aus folgenden Bestandteilen:

#### GRUPPENNAME TEIL 1 
Alle AD-Gruppen beginnen im Namen zunächst immer mit einem Bezeichner (Prefix). Wie das Prefix heißt, wird beim Installieren der Webanwendung in der Konfigurationsdatei vermerkt (vgl.  Feld AD_GROUP_PREFIX). Das Prefix sollte nach Möglichkeit kurz und knapp gehalten werden und im Active Directory nicht für andere Dinge verwendet werden. Als Prefix kann eine beliebige Zeichenfolge benutzt werden. In den nachfolgenden Beispielen wird als Prefix dsgvo benutzt. Nach dem Prefix folgt immer ein Minuszeichen.
#### GRUPPENNAME TEIL 2 
Hinter dem Prefix erscheint im AD-Gruppennamen immer die Bezeichnung des Mandanten. Das ist jetzt die Festlegung des Mandantennamens. Hinter dem Mandantennamen folgt erneut ein Minuszeichen. ACHTUNG: Selbst wenn die DSGVO-Webanwendung nur aus einem einzigen Mandanten besteht, muss als Mandant eine kurze Dummybezeichnung benutzt werden! Der Begriff „Mandant“ darf nicht mit dem Begriff „Abteilung/Fachdienst“ verwechselt werden. Eine Abteilung ist kein Mandant. Ein Mandant ist stets eine Behörde, Verein, Firma, Verband oder sonstige Einrichtung, für die jeweils ein getrenntes Verzeichnis mit Verarbeitungstätigkeiten gepflegt werden soll.

#### GRUPPENNAME TEIL 3 
Nach dem Mandanten folgt im AD-Gruppennamen dann die Abteilung. Ein Mandant besteht üblicherweise aus mehreren AD-Gruppen. Aus betrieblicher Sicht werden in unterschiedlichen Fachabteilungen personenbezogene Daten verarbeitet. Die Benutzer dieser Abteilungen, die im AD den Gruppen zugeordnet werden, sind anschl. in der Lage mit der Webanwendung zu arbeiten. Diese Nutzer können für ihre Abteilung/Fachdienst die eigenen Verarbeitungstätigkeiten einpflegen, ändern, löschen. Alle einzelnen  Verarbeitungstätigkeiten der Abteilungen  werden zu einem späteren Zeitpunkt seitens der Webanwendung automatisiert in einem gemeinsamen Verzeichnis aller Verarbeitungstätigkeiten in Form von PDF-Dokumenten zusammengeführt. Jeder Administrator eines Mandanten (vgl. Gruppenname Teil 4) hat die Möglichkeit, diese PDF-Dokumente abzurufen.

#### FAZIT
Das Muster für den AD-Gruppennamen lautet wie folgt:   dsgvo-mandant-abbteilung
BEISPIELE FÜR MÖGLICHE AD-GRUPPEN
dsgvo-lkdh-orga10
dsgvo-lkdh-orga12       # Tipp: die intern für alle Abteilungen vorhandenen
dsgvo-lkdh-orga14       # Organisationsziffern bieten sich prima an…
dsgvo-lkdh-orga16
usw.
Ob AD-Gruppennamen aus Klein- und/oder Großbuchstaben bestehen, spielt keine Rolle. Das Prefix ist wichtig, um die Webanwendung in die Lage zu versetzen, die richtigen Gruppen zu adressieren, die aus dem AD ausgelesen werden sollen. Alle Bestandteile im AD-Gruppennamen sollten nach Möglichkeit kurz und knapp gehalten werden, damit die Gruppennamen nicht unnötig in die Länge gezogen werden. Der Volltext für eine Mandantenbezeichnung und der Volltext für eine Abteilungsbezeichnung gehört zur Stammdatenpflege. Diese Infos kann der Administrator jederzeit nach Belieben in der Webanwendung editieren. Der AD-Gruppenname ist also das Bindeglied zwischen dem AD und den weiteren Zugriffsmöglichkeiten in der DSGVO-Webanwendung.
#### GRUPPENNAME FÜR ADMINISTRATOREN
Neben den Fachabteilungen sind bei jeden Mandanten bestimmte Personen dafür zuständig, in der DSGVO-Webanwendung als Poweruser zu fungieren. Um diese Personen bestimmen zu können, muss im AD-Gruppennamen nach dem Mandantennamen die Bezeichnung admin anstatt der Abteilungsbezeichnung angegeben werden. Dieser Gruppe können im AD nach Belieben auch mehrere Personen zugewiesen werden:
dsgvo-mandant-admin
#### BEISPIEL FÜR EINE ADMINGRUPPE:
dsgvo-lkdh-admin

#### GRUPPENNAME FÜR SUPERADMIN
Zu guter Letzt gibt es noch als Bezeichner das Wort superadmin. Es ist nicht zwangsläufig erforderlich einen Superuser vorzuhalten. Soll es einen Superadmin geben, besteht der AD-Gruppenname hinter dem Prefix nur noch aus der Zusatzbezeichnung „superadmin“. Die Windows-Benutzerkonten, die dieser AD-Gruppe angehören werden, sind in der Webanwendung für alle Mandanten gleichermaßen Mitglied und können auf dort alle Informationen editieren, um administrative Tätigkeiten zu verrichten.
dsgvo-superadmin

#### EMPFEHLUNG
Eine solche Gruppe im AD sollte nach Möglichkeit nur ein oder zwei Mitglieder beinhalten 

#### FAZIT ZUM AD-GRUPPENNAMEN
Der Abgleich zwischen der DSGVO-Webanwendung und dem Active-Directory („Sync“) geschieht zu im laufenden Betrieb per conjob. Die AD-Infos holt die Webanwendung sich aus der OU sync-dsgvo. Die Mandanten und die Abteilungen, die in Form der AD-Gruppen erzeugt werden, werden vollautomatisch in die Webanwendung eingelesen. Die Volltextbezeichnung zu den AD-Gruppen kann im Nachgang in der Webanwendung jederzeit nach Belieben angepasst werden. Die Benutzer- und Gruppenverwaltung in der Webanwendung entfällt durch die AD-Anbindung gänzlich. Alle Nutzer, die im Active-Directory einer bestimmten AD-Gruppe zugeordnet werden, können sich anschl. ohne weitere Vorkehrungen umgehend mit ihrem gewohnten Windows-Kennwort in die Webanwendung einloggen und dort die Verarbeitungstätigkeiten für ihre Abteilung editieren. Aus Sicht der Nutzerverwaltung beschränkt sich also die administrative Tätigkeit lediglich auf das Zuordnen von Mitarbeitern in die entsprechenden AD-Gruppen. Nutzer können dabei problemlos auch mehreren Abteilungen gleichzeitig zugewiesen sein.  
Erste Schritte bevor es losgeht, Login Superadmin

Der technische Funktionstest zur Erreichbarkeit des LDAP bzw. des Windes-Domaincontrollers hat bereits in den bisherigen Arbeitsschritten im Zuge der Serverherrichtung stattgefunden (siehe oben). Die genannte AD-Gruppe  dsgvo-superadmin  sollte aus organisatorischer Sicht als erster Aspekt betrachtet werden. Das ist zwar keine Pflicht, aber insbesondere wenn die Webanwendung aus mehreren Mandanten bestehen soll, ist die Bereitstellung eines Superadmin empfehlenswert.

Findet im laufenden Betrieb ein Loginvorgang statt, wird die Authentifizierung in Echtzeit durchgeführt.
Der Superadmin könnte sich auch ohne einen Mandanten im AD bereits in die  Webanwendung mit seinem Windows-Account mittels SSO einloggen. Der Superadmin kann dabei zunächst natürlich noch nicht viel ausrichten. Dazu ist es erforderlich, dass erst einmal ein Mandant im AD erzeugt wird (siehe unten). Der Loginvorgang des Superadmin sollte zu diesem Zeitpunkt als Funktionstest verstanden werden. Wenn dieser Loginvorgang korrekt vonstattengeht, funktionieren auch die übrigen Arbeitsschritte. 

### Sync zwischen Webanwendung und AD 

Der Datenabgleich zwischen der Webanwendung und dem AD findet per Cronjob statt. Dazu wird  das Script /var/www/html/cron.php mithilfe von PHP aufgerufen. Selbst wenn ein großes AD vorhanden ist, tritt kein Timeout zutage. Möglichkeiten zur Einrichtung von Cronjobs können unter der URL https://wiki.ubuntuusers.de/Cron nachgeschlagen werden.

BEISPIEL:
`0 * * * * cd /var/www/html/ && php /var/www/html/cron.php > /dev/null 2>&1`

Werden im laufenden Alltag im AD Veränderungen durchgeführt, die sofort mit der Webanwendung abgeglichen werden sollen, könnte das o.g. Script im Browser mittels Eingabe der URL https://datenschutz.meinname.intern/cron.php  direkt gestartet werden. Abhängig von der Größe eines AD könnte u.U. dabei ein Timeout eintreten sofern das Script im Browser aufgerufen wird. Der verlässlichere Weg für einen solchen Fall wäre dann der PHP-Aufruf des Skriptes über den Cronjob oder der Aufruf über eine händische Eingabe per SSH-Login.

### Mandanten anlegen
Um in der Webanwendung einen neuen Mandanten hinzuzufügen, muss im AD nur eine Gruppe mit dem richtigen Namensschema angelegt werden (vgl. Ausführungen unter Installation Schritt 4). Das ist schon alles.
Es bietet sich an, für einen neuen Mandanten zunächst die Admin-Gruppe anzulegen, obwohl die Reihenfolge beim Anlegen von Gruppen technisch keine Rolle spielt. Alleine das Anlegen der Gruppe sorgt dafür, dass der Mandant in der Webanwendung bereitgestellt ist. Mehr ist nicht zu veranlassen. Die Mitarbeiter, deren Accounts dann der passenden AD-Gruppe zugewiesen werden, haben umgehend  die Möglichkeit, sich in die Webanwendung einzuloggen. Sie können direkt nach dem Anlegen der AD-Gruppe beginnen, inhaltliche/fachliche Tätigkeiten in der Webanwendung zu verrichten. 
Der Loginversuch eines Benutzers löst die Routine aus, die überprüft, ob der Mandant existiert oder nicht. Ist der Mandant noch nicht vorhanden, wird nicht auf den cronjob gewartet, sondern der Mandant wird  adhoc in die Webanwendung eingepflegt sobald entsprechende AD-Gruppen gefunden werden.  Der Vorteil dieses Prinzips ist, dass ohne nennenswerte administrative Tätigkeiten das Anlegen von Mandanten, Abteilungen und Nutzern alleine dadurch realisiert ist, das im AD gearbeitet wird und dort Routinetätigkeiten verrichtet werden.
Soll im folgenden Beispiel ein neuer Mandant mit der Bezeichnung „lkdh“ angelegt werden, müsste im AD nur folgende Gruppe hinzugefügt werden, um diesen Mandanten zu erzeugen. Die Bezeichnung „lkdh“ ist fortan der Name des Mandanten:
dsgvo-lkdh-admin
Ist die Gruppe im AD eingerichtet und ist dort ein Benutzer zugewiesen, kann dieser Nutzer sich in die Webanwendung einloggen und die Stammdaten der Behörde, Firma, Einrichtung oder des Vereins editieren (z.B. Anschrift, Logo, Kontakt Datenschutzbeauftragter, Softwareliste, Verträge, etc.). 
Existiert auch ein Superadmin (vgl. Ausführungen unter Installation Schritt 4), könnte theoretisch auf eine Admin-Gruppen der einzelnen Mandanten verzichtet werden. Ein Superadmin könnte administrativ ebenfalls die Stammdatenpflege für alle Mandanten wahrnehmen könnte. In der täglichen Praxis dürfte das aber nicht zielführend sein. Es ist organisatorisch wenig sinnvoll, dass ein Superadmin sich um solche inhaltlichen Details kümmert. In einer Mehr-Mandanten-Umgebung übernehmen das sinnvollerweise die Administratoren der Mandanten. Der Superadmin betrachtet hingegen für den Support nur bestimmte technischen Einstellungen an, und prüft bzw. korrigiert diese möglicherweise. 
Eine Fragestellung könnte noch sein, ob es überhaupt sinnvoll ist, mehrere Mandanten innerhalb der Webanwendung einzurichten? Dies ist keine technische Frage, sondern eine rein organisatorische Fragestellung. Die Einrichtung mehrerer Mandanten ist im Rahmen einer Interkommunalen Zusammenarbeit sinnvoll. Die Nutzer sehen dann gegenseitig die Verarbeitungstätigkeiten der übrigen Mandanten und können diese als Anregung, Beispiel und Muster heranziehen.
Jeder Mandant besitzt ein eigenes separates Verzeichnis mit Verarbeitungstätigkeiten. Über den Menüpunkt „DSB-Paket“  kann jeder Mandant tagesaktuell die PDF-Dokumente generieren, um die kumulierten Unterlagen berechtigten Dritten (z.B. zwecks Überprüfungen) zukommen zu lassen.
Sollen mehrere Mandanten eingerichtet werden, ist zu berücksichtigen, dass als dazugehöriger Administrator jeweils auch ein Windows-Account besitzen muss, damit ein Login durchgeführt werden kann. 
Auch der Datenschutzbeauftrage kann als „Administrator“ Zugang zur Webanwendung erhalten, falls dieser alle Unterlagen einsehen soll.
In der Praxis kann es vorkommen, dass als Abteilung zunächst möglicherweise eine betriebsnahe Einrichtung oder Organisation (z.B. ein Verein) eingerichtet wird, bei dem zu einem späteren Zeitpunkt allerdings entschieden wird, dass ein eigenes separates Verzeichnis mit eigenen Verarbeitungstätigkeiten zu führen ist (eigenes Logo, eigene Stammdaten, eigene Rechtsform, etc.). Das Szenario kann problemlos abgebildet werden. Dann wird lediglich im Nachhinein ein zusätzlicher neuer Mandant hinzugefügt. Die schon erfassten Daten sind natürlich nicht verloren. Die Mitarbeiter bzw. die Windows-Accounts, die die Verarbeitungstätigkeiten editieren, werden nur von einer AD-Gruppe in die andere neue AD-Gruppe des neuen Mandanten verschoben. Ein Superadmin ist für diesen Fall dann nötig, weil die schon erfassten Verarbeitungstätigkeiten zu markieren sind und dann in den anderen Mandanten rübergeschoben werden.
Abteilungen anlegen

Für jeder Fachabteilung muss im AD immer eine eigene Gruppe als Grundlage angelegt werden (vgl. Ausführungen unter Installation Schritt 4).
In diesem Handbuch wird die Bezeichnung „Abteilung“ benutzt. Ob stattdessen in der Praxis die Bezeichnung Fachdienst, Fachbereich, Organisationsabteilung, Organisationseinheit oder Arbeitsgruppe lautet, spielt keine Rolle. Die zugehörige Volltextbeschreibung einer Abteilung kann in der Webanwendung mithilfe der Stammdaten gepflegt werden. 
Um eine Abteilung anzulegen, ist es erforderlich im AD in die OU „sync-dsgvo“ zu wechseln. Dort befinden sich alle AD-Gruppen, die für die DSGVO-Webanwendung von Bedeutung sind. Hier wird die neue AD-Gruppe für die weitere Abteilung gemäß des bereits bekannten Namensschemas angelegt.  
Die Abteilungen dienen aus Sicht der Webanwendung nicht nur dazu den Windows-Benutzern ein Login mithilfe von SSO zu gewähren. Die eingerichteten Abteilungen bilden darüber hinaus auch das Rückgrat für die spätere Gliederung des automatisch erzeugten Inhaltsverzeichnisses („Verzeichnis aller Verarbeitungstätigkeiten“) im PDF-Dokument. In den generierten PDF-Dateien wird außer einem Deckblatt auf der Seite 2 das Inhaltsverzeichnis mit den textlichen Volltextbezeichnungen der Abteilungen inkl. der ermittelten Seitenzahl aufgelistet. Die Seitenzahl wird anhand einer automatischen Paginierung aller Verarbeitungstätigkeiten erzeugt. Es ist anzumerken, dass im Inhaltsverzeichnis jedoch nur Abteilungen auftauchen, für die in der Webanwendung tatsächlich Verarbeitungstätigkeiten erfasst sind, für die mindestens eine Verarbeitungstätigkeit vollständig erfasst vorliegt und wenn diese eine Verarbeitungstätigkeit freigegeben ist. Dann wird die Abteilung automatisch im Inhaltsverzeichnis berücksichtigt. 
Ob eine Verarbeitungstätigkeit vollständig erfasst und freigegeben ist, ist am Status zu erkennen. Der Status wird visuell in der Übersicht aller Verarbeitungstätigkeiten sofort sehr deutlich eingeblendet. D.h. mindestens eine Verarbeitungstätigkeit einer Abteilung muss in der Farbe „grün“ vorhanden sein. Alle Verarbeitungstätigkeiten, die sich im Entwurfsstatus (Farbe „rot“) befinden oder die trotz der Freigabe immer noch „unvollständig“ erfasst sind (Farbe „orange“) werden nicht im generierten PDF-Dokument eingebunden und somit würde für eine solche „leere“ Abteilung keine Seitenzahl im Inhaltsverzeichnis erscheinen. 

HIER EINIGE BEISPIELE, WIE AD-GRUPPEN MÖGLICHERWRISE LAUTEN KÖNNTEN:

`dsgvo-lkdh-abteilung1`
`dsgvo-lkdh-abteilung2`
`dsgvo-lkdh-abteilung3`

ODER:

`dsgvo-lkdh-orga10`
`dsgvo-lkdh-orga12`
`dsgvo-lkdh-orga14`

Die Verarbeitungstätigkeiten in den o.a. Abteilungen spiegeln zusammen in Summe später das vollständige Verzeichnis wieder.

### Wer ist eigentlich Eigentümer einer Verarbeitungstätigkeit?

Es gibt grundsätzlich keine persönlichen Einträge im Verzeichnis der Verarbeitungstätigkeiten. Keine Verarbeitungstätigkeit ist aus Eigentümersicht an einen einzelnen Benutzer gebunden, sondern die Verarbeitungstätigkeit gehört immer einer Gruppe (sprich der Abteilung). Alle Benutzer innerhalb der Gruppe sind gleichberechtigt die Verarbeitungstätigkeiten für ihre Gruppe anzulegen, ändern und  löschen zu können. Die Anzahl der Mitarbeiter in einer Abteilung (AD-Gruppe), die für die Datenpflege zuständig sind, spielt keine Rolle.
Ein Mitarbeiter kann durchaus in mehreren Abteilungen beschäftigt sein und dort jeweils auch für die Datenpflege verantwortlich sein. Tritt diese Situation ein, wird ein Windows-Account im AD lediglich mehreren AD-Gruppen (Abteilungen) zugewiesen. Erfasst der betreffende Mitarbeiter in der Webanwendung dann eine neue Verarbeitungstätigkeit, wird er zunächst mithilfe einer DropDown-Auswahl (Pflichtfeld) gefragt, für welche Abteilung die neue Verarbeitungstätigkeit eigentlich erfasst wird. Der Mitarbeiter muss sich also entscheiden, welcher Abteilung die Verarbeitungstätigkeit gehören soll. 
Ist ein Mitarbeiter nur einer Abteilung beschäftigt, bekommt er beim Bearbeiten einer Verarbeitungstätigkeit die o.a. DropDown-Auswahl überhaupt nicht zu sehen, da die „Eigentumsverhältnisse“ dann klar sind. 

## Administrative Dinge
### Stammdaten des Mandanten pflegen
Der Administrator eines Mandanten pflegt in der Webanwendung die Stammdaten. Die Stammdaten müssen nicht befüllt werden um technisch mit der Webanwendung arbeiten zu können. Es wird natürlich unbedingt empfohlen die Stammdaten zu pflegen, damit später der Output hübsch aussieht. Zu den Details in den Stammdaten eines Mandanten gehören neben der Adresse beispielsweise auch die Nennung des Datenschutzbeauftragten sowie die Kontaktdaten des Chefs („Verantwortliche Person des Mandanten“). 

### PNG-Grafikdatei für Logo vorbereiten
Das Einstellen eines Logo ist Gegenstand der Stammdatenverwaltung. Allerdings muss beim Logo eine kleine Besonderheit berücksichtigt werden. Bevor die Grafikdatei hochgeladen wird, wird empfohlen, diese Grafik im Vorfeld mit einem Bildbearbeitungsprogramm vorzubereiten. Die Grafikdatei für das Logo sollte exakt den Abmessungen BREITE 1000 PIXEL und  HÖHE 600 PIXEL entsprechen. Ist das nicht der Fall, werden die Abbildungen in den späteren PDF-Dateien nicht vernünftig aussehen. Die DSGVO-Webanwendung benutzt eine freie PDF-Library im Hintergrund. Diese kann leider nicht so sauber skalieren wie gewünscht. Deshalb ist eine kleine grafische Vorbereitung sinnvoll, damit die spätere Darstellung des Logos nicht „verwaschen/verschwommen/matschig“ aussieht.

Das vorhandene Logo wird sicherlich in den wenigsten Fällen exakt den Abmessungen von 1000x600 Pixel entsprechen. Deshalb kann das Logo in einem Bild der Größe 1000x600 Pixel so zentriert werden, so dass links und rechts leerer Raum entsteht. Es gibt auch kein Hoch oder Querformat. Die Grafikdatei, die hochgeladen wird, sollte immer 1000 Pixel breit und 600 Pixel hoch sein, egal welcher Bildinhalt darin enthalten ist. Soll darin anstatt einer Querformat-Grafik ein Wappen im Hochformat eingebracht werden, heißt das, dass dieses Wappen max. 600 Pixel hoch sein. Das Hochformat-Wappen wird dann einfach in der Mitte des 1000px breiten Bildes positioniert. Der leere Platz links und rechts spielt keine Rolle.
Die erstellte Grafikdatei sollte anschl. im PNG-Format ohne Hintergrundfarbe gespeichert werden (PNG24 + transparent). Beim Erstellen der PNG-Datei sollte die Farbtiefe von 24 Bit und nicht 8 Bit benutzt werden, weil das Logo sonst verwischt und unscharf dargestellt wird. Der Hinweis stammt aus einem Forumseintrag der PDF-Library (ein registrierter User hat dort die Ursache für „verschwommener Bilder“ angefragt/erörtert).

### Softwareliste für alle Fachabteilungen bereitstellen
Die Benutzer, die für ihre Abteilung Einträge im Verzeichnis der Verarbeitungstätigkeiten einstellen, führen beim Erfassungsprozesses „EDV-Programme“ (Softwareprodukte) auf, die seitens der Fachabteilung benutzt werden, um die personenbezogene Daten  zu verarbeiten. Die Benutzer erhalten die Eingabemaske unterhalb des Menüpunktes „EDV-Unterstützung“. Es wird dabei für die Verarbeitungstätigkeit aus fachlicher Sicht vermerkt wird, ob die Datenverarbeitung mithilfe von IT-Technik wahrgenommen wird oder nicht. Obwohl es Letzteres heutzutage fast nicht mehr gibt, können in der Webanwendung formal auch solche Verarbeitungstätigkeiten erfasst werden. Im Menüpunkt „EDV-Unterstützung“ müsste der Benutzer dann lediglich den entsprechenden Haken rausnehmen und damit kundtun, dass die betreffende Verarbeitungstätigkeit konventionell in Papierform wahrgenommen wird.
Wird im Menüpunkt „EDV-Unterstützung“ hingegen der Haken gesetzt, wird eine Eingabemöglichkeit sichtbar. Darin können die Benutzer als Freitextfeld einen beliebigen Inhalt vermerken. Dort wird die Bezeichnung eines Softwareproduktes notiert. 
Neben dem Freitextfeld steht wahlweise auch ein DropDown-Feld zur Verfügung. Genau an diesem Punkt wird dringend empfohlen, dass die IT-Abteilung als zentrale Dienststelle eine Auswahlliste mit allen Softwareprodukten einpflegt und damit die Fachabteilungen aktiv unterstützt. Unterstützung heißt konkret, dass die Benutzer während des Erfassungsprozesses eine Auswahlliste alle Softwareprodukte erhalten, die seitens der IT-Abteilung einspielt worden ist. Die Softwareprodukte, die ein Benutzer innerhalb dieser DropDown-Liste sieht, kann der Administrator speziell einer Abteilung oder gleichzeitig mehreren Abteilungen oder auch hausweit allen Abteilungen sichtbar schalten. Die Bedienung dieser DropDown-Liste ist viel schneller und einfacher als einen Freitext einzutippen. Der Benutzer wird dabei keinesfalls mit einer ewig langen Liste aller Softwareprodukten konfrontiert. Im Gegenteil, seine Auswahl ist schneller und unkomplizierter, weil die Auswahlliste sehr kompakt ist. Sie enthält lediglich die (wenigen) Softwareprodukte, die der Abteilung tatsächlich freigeschaltet sind. Selbst ein simpler Eintrag wie „MS-Office mit Excel/Word“ kann zentral in die DropDown-Liste für alle Benutzer zwecks Auswahl bereitgestellt werden. 
Die Bereitstellung der Softwareliste, welche zudem individuell auf die einzelnen Abteilungen zugeschnitten wird, bedeutet anfangs für die IT-Abteilung geringfügig Mehrarbeit. Das macht jedoch die Sache später deutlich benutzerfreundlicher. Freitexteinträge sind trotzdem erlaubt.

### WICHTIGE ORGANISATORISCHE REGELUNG:
Die unkomplizierte Auswahl von „EDV-Programmen“ mittels einer knapp gehaltenen DropDown-Liste hat nicht nur kosmetischen Charakter. Obwohl das schon einen gewissen Mehrwert für Nutzer bietet, steckt hinter der DropDown-Liste eine weitaus wichtigere Funktion. Um den Ansatz zu verstehen, muss man die TOM’s betrachten. Vorrangiges Ziel ist es, den Personalaufwand für ein professionelles „Verzeichnisse der Verarbeitungstätigkeiten“ an allen Stellen deutlich zu minimieren. 
Es ist datenschutzrechtlich nötig, für Verarbeitungstätigkeiten TOM’s (Technische und Organisatorische Maßnahmen) zu benennen. TOM’s sollen Regelungen dokumentieren, die zum Schutze der Verarbeitung der personenbezogenen Daten im Hause getroffen worden sind. Ist hausintern den einzelnen Fachabteilungen die Mitwirkung bei der Erfassung von Verarbeitungstätigkeiten auferlegt,  sollte die Dienststelle im Gegenzug  die Fachabteilungen intensiv unterstützen. Dies fängt genau damit an, dass die IT-Abteilung die „EDV-Programme“ als Softwareliste importiert und zentral allen Nutzern bereitstellt.

### WELCHES WICHTIGE ZIEL WIRD DAMIT ERREICHT?
Wählen die Benutzer im Menüpunkt „EDV-Unterstützung“ anstelle eines  Freitexteintrages jetzt ein „EDV-Programm“ aus ihrer Liste, bewirkt das, dass die zentral seitens der Dienststelle erfasste TOM’s, automatisch an all jene Verarbeitungstätigkeit gebunden werden, die dezentral in den Abteilungen erfasst werden. Die seitens der Dienststelle erfassten TOM’s gelangen dann ohne personelles Zutun der Fachabteilung in alle Verarbeitungstätigkeiten. Aus funktionaler Sicht koppelt die DSGVO-Webanwendung die TOM’s an die „EDV-Programme“. Und diese wiederum sehen die Nutzer in Ihren Softwarelisten. Die Verknüpfung läuft vollends im Hintergrund und nimmt den Beteiligten viel Arbeit ab! Es wird empfohlen, das Erstellen der TOM’s als zentrale Aufgabe wahrzunehmen. Der beschriebene Mechanismus ist ein sehr wichtiger Baustein im Zusammenspiel zwischen Dienststelle und Fachabteilungen, welche dezentral ihre Verarbeitungstätigkeiten beibringen. Wie umfangreich oder detailliert  die TOM’s jetzt beschrieben werden, ist, ist eine rein organisatorische Frage. Das hat nichts mit der DSGVO-Webanwendung zu tun. TOM’s können Dienstanweisungen, AGA’s, Netzwerkpläne, Sicherheitskonzepte oder was auch immer sein. Das können ebenso Verweise auf bestimmte Unterlagen sein sein.
Die Abteilungen spüren die Unterstützung der Dienststelle. Wie sie das wahrnehmen, ist in den folgenden Erläuterungen „TOM’s für alle Abteilungen hinzufügen“ und „ADV-Verträge für alle Abteilungen hinzufügen“ zu sehen.

### TOM’s für alle Abteilungen zentral hinzufügen
Benutzer haben während der Erfassung einer Verarbeitungstätigkeit die Möglichkeit, eigene TOM’s (Technische und Organisatorische Maßnahmen) individuell als Eintrag zur Verarbeitungstätigkeit hinzuzufügen. 
Sind die im ganzen Hause vorhandenen „EDV-Programme“ als Softwareliste zentral durch die IT-Abteilung in die DSGVO-Webanwendung eingespielt (siehe oben), können die Benutzer dezentral mttels einer DrowDown-Auswahlliste schnell und einfach darauf zugreifen. Die Benutzer sparen Zeit und eigene Einträge. 
An jene „EDV-Programme“, die den Benutzern zur Auswahl an die Hand gegeben werden, können wiederum die TOM’s gekoppelt werden, welche die IT-Abteilung ebenfalls zentral einstellt. Wählen Benutzer in den Fachabteilungen dann ein solches „EDV-Programm“ aus, werden automatisiert die entsprechenden TOM’s an die jeweiligen Verarbeitungstätigkeiten gebunden.
Eine zentral bereitgestellte TOM kann sowohl an ein einzelnes „EDV-Programm“, an mehrere „EDV-Programme“ gleichzeitig oder auch flächendeckend an alle „EDV-Programme“ im ganzen Hause gekoppelt werden. Eine TOM enthält aber kein Berechtigungssystem. Eine TOM kann ebenso wenig von Benutzern direkt aus eine Liste angeklickt werden, weil die Verknüpfung immer an ein „EDV-Programm“ gekoppelt ist, welches in der Softwareliste erscheint.
Der IT-Administrator hat einen geringfügigen Mehraufwand die TOM’s und die EDV-Programme zentral bereitzustellen, aber die Benutzer in den Fachabteilungen werden im Gegenzug deutlich entlastet. Weiterhin gewinnt das Verzeichnis dadurch an Qualität. Wichtig ist, dass der personelle Aufwand reduziert wird, indem die Fachabteilungen von der organisatorischen Tätigkeit entbunden werden, solche TOM’s erstellen zu müssen. 
Das Vorgehen bietet aus organisatorischer Sicht für die Dienststelle den großen Vorteil, dass TOM’s verändert, erweitert, gelöscht oder korrigiert werden können und sämtliche Verarbeitungstätigkeiten solche Anpassungen automatisch erhalten. Die Fachabteilung muss sich um TOM‘s eigentlich gar nicht mehr kümmern, es sei denn, es gibt vereinzelt weitergehende TOM’s,  die aus fachlicher Sicht zusätzlich für eine bestimmte Verarbeitungstätigkeiten zu regeln sind. Solche fachbezogenen TOM’s kann jede Fachabteilung ergänzend zu den zentral bereitgestellten TOM’s jederzeit einstellen, falls dies gewünscht oder nötig ist.
Koppelt der Administrator eine TOM an mehrere „EDV-Programme“ und klickt ein Benutzer in der Fachabteilung auch mehrere dieser „EDV-Programme“ an, ist das nicht tragisch. In der Verarbeitungstätigkeit wird die TOM, die dann „mehrfach“ an die Verarbeitungstätigkeit angedockt ist, natürlich nur einmal aufgelistet.
Im Menüpunkt „EDV-Unterstützung“ kann problemlos ein Mix von Eingaben erfasst werden. D.h. es können sowohl Einträge im Freitextfeld getätigt werden und gleichermaßen auch Einträge aus der DropDown-Liste angeklickt werden. Es ist eine rein organisatorische Fragestellung, wie die Benutzer darüber informiert werden, wie sie „EDV-Programme“ erfassen sollen.
Die Benutzer bekommen umgehend ein Feedback. Sie „spüren“, dass ein Softwareprodukt aus der DropDown-Liste benutzt wird. Im Erfassungsprozess der Verarbeitungstätigkeit werden die Benutzer über einen Wizard geleitet, in dem sie Schritt für Schritt mithilfe eines Buttons „WEITER“ zur nächsten Eingabemaske gelangen. Wählt der Benutzer ein „EDV-Programm“ in seiner DropDown-Liste an und springt er dann mithilfe des Button „WEITER“ zur nächsten Eingabemaske, befindet er sich im Menüpunkt „TOM‘s“. Dort werden ihm jetzt schon sofort alle TOM’s eingeblendet, die die Verarbeitungstätigkeit automatisch bekommen hat. In 98% der Fälle sind die Benutzer froh und springen mit dem Button „WEITER“ umgehend weiter in die nächste Eingabemaske ohne selbst TOM’s hinzuzufügen. 
EMPFEHLUNG:
Die Benutzer sollten im Rahmen einer Einweisung darauf aufmerksam gemacht werden, dass sie vorzugsweise keine eigenen TOM’s als Freitext erfassen, sondern nach Möglichkeit zunächst immer Einträge aus der DropDown-Liste anklicken. Fehlt dort ggfs. ein Softwareprodukt, sollte das besser der IT-Abteilung kommuniziert werden, anstatt kurzerhand einen Freitexteintrag hinzuzufügen. Die Freitexteinträge bieten sich beim Menüpunkt „EDV-Unterstützung“ beispielsweise in Situationen an, wenn die Fachabteilung bestimmte Internetseiten im Browser nutzt, um personenbezogene Daten zu verarbeiten. Die IT-Abteilung kennt häufig solche Internetseiten nicht und ist aus fachlicher Sicht auch nicht weiter involviert. Eine solche Internetseite (oder Portal oder Webanwendung) ist aus datenschutzrechtlicher Sicht ebenfalls ein „EDV-Programm“, wenn darin personenbezogene Daten verarbeitet werden. Mithilfe des Freitextfeldes kann eine Fachabteilung solche Infos ohne Aufwand für eine Verarbeitungstätigkeit dokumentieren.

### ADV-Verträge für alle Abteilungen zentral hinzufügen
Findet die Verarbeitung von Daten mithilfe von Dritten statt (egal ob im fremden RZ oder im eigenen RZ), ist zwangsläufig eine datenschutzrechtliche Vereinbarung erforderlich. Diese Verträge zur Auftragsdatenverarbeitung zwischen Auftraggeber und Auftragnehmer werden meist bei Abschluss eines Kaufvertrages, Wartungsvertrages, Mietauftrages oder Leasingauftrages durch die IT-Abteilung geschlossen.
Ein solcher ADV-Vertrag stellt unter dem Aspekt der darin vereinbarten Regelungen auch eine klassische TOM (technisch/organisatorische Maßnahme) dar. Deshalb können ADV-Verträge wie die übrigen TOM’s behandelt und zentral bereitgestellt werden. 
Ein ADV-Vertrag ist jedoch kein Verweis auf irgendwelche Regelungen oder Konzepte, die an fremder Stelle liegen. Ein ADV-Vertrag wird explizit zur Regelung datenschutzrechtlicher Fragen mit einem Auftragnehmer geschlossen und betrifft direkt die Verarbeitungstätigkeit, die in der Webanwendung verzeichnet ist. Deshalb sollte jeder ADV-Vertrag unmittelbar in die Webanwendung hochgeladen werden. Dadurch werden die ADV-Verträge später in das „DSB-Paket“ vollständig integriert, sobald die PDF-Dokumente generiert werden.
Je nach Umfang eines Vertrages kann ein ADV-Vertrag sehr unterschiedlich ausfallen. Er kann aus einem Einzeldokument bestehen oder er kann aus einem Hauptdokument mit einer bestimmten Anzahl von Anhangen bestehen. Ein ADV-Vertrag kann sowohl spezifisch für ein einzelnes Softwareprodukt geschlossen werden oder ein ADV-Vertrag kann ebenso mit einer Firma pauschal geschlossen werden, wenn aus dessen Hause mehrere Softwareprodukte eingesetzt werden. All das sind organisatorische Fragestellungen, welche aus Sicht der Webanwendung zunächst nicht relevant sind. 

ACHTUNG, BITTE NUR 1 DOKUMENT: 
Für die Webanwendung spielen der Regelungsumfang und der Regelungsinhalt eines ADV-Vertrages keine Rolle. Aus technischer Sicht hingegen muss ein ADV-Vertrag aber immer aus einer einzigen PDF-Datei bestehen. Erst dann kann ein ADV-Vertrag in die Webanwendung hochgeladen werden. Besteht ein ADV-Vertrag aus mehreren Bestandteilen, müssen diese Bestandteile zunächst in ein gemeinsames PDF-Dokument überführt oder eingescannt werden.
Wie bei den übrigen TOM’s (vgl. oben) werden Fachabteilungen die ADV-Verträge beim Erfassen einer Verarbeitungstätigkeit im Wizard automatisch angezeigt. Der Mechanismus verhält sich genauso wie der Mechanismus für die anderen TOM’s. Ein ADV-Vertrag wird ebenfalls an die „EDV-Programme“ gekoppelt. Und die Fachabteilungen ihrerseits wählen wiederum „EDV-Programme“ aus der DropDown-Liste aus. 
Werden für eine Verarbeitungstätigkeit mehrere Softwareprodukte eines Herstellers eingesetzt, wird wie bei den übrigen TOM’s der ADV-Vertrag nur einmal eingeblendet, auch wenn er physisch möglicherweise an mehreren Softwareprodukten hängt. Würde eine Fachabteilung hingegen zwei unterschiedliche „EDV-Programme“ von zwei unterschiedlichen Herstellern aus ihrer DropDown-Liste auswählen, erscheinen für diese Verarbeitungstätigkeit selbstverständlich dann auch zwei ADV-Verträge.  
 
Arbeitsökonomisch sollen sich Benutzer in den Fachabteilungen nicht um ADV-Verträge kümmern. In den Fachabteilungen werden üblicherweise dezentral Verarbeitungstätigkeiten erfasst und die Dienststelle sorgt dafür, dass die ADV-Verträge zentral als PDF-Datei in die Webanwendung gelangen.

HINWEIS:
In einem späteren Arbeitsschritt kann durch den Administrator ein Gesamtverzeichnis aller Verarbeitungstätigkeiten automatisch generiert werden. Darin ist auch das Thema „ADV-Verträge“ berücksichtigt. Die ADV-Verträge sind später ein integraler Bestandteil des Verzeichnisses aller Verarbeitungstätigkeiten. Die hochgeladenen PDF-Dateien werden im Gesamtverzeichnis allesamt paginiert und mit Seitenzahlen sowie einem Inhaltsverzeichnis versehen. Mithilfe des erzeugen Gesamtdokumentes (PDF-Dokument) kann dann sehr einfach auf alle Verträge zugegriffen werden. Die Unterlagen, die seitens der Dienststelle beizubringen sind, können auf dem Wege dem DSB oder einer andren prüfenden Stelle unkompliziert überlassen werden.
Datenschutzinfos automatisch auf www-Homepage veröffentlichen

### Beschreibung der FTP-Funktionalität
Ein optionales Feature der DSGVO-Webanwendung besteht darin, die von der Webanwendung erstellen Info-/Hinweisblätter mithilfe von FTP automatisiert in den eigenen Internetauftritt zu übertragen. Eine öffentlich zugängliche WWW-Homepage  kann beispielsweise unter der Adresse https://www.MeineHomepage.de/datenschutz  umfänglich mit Inhalt befüllt werden, ohne dass dafür personeller Aufwand für die Pflege mithilfe eines CMS beigebracht erden muss ist. Die erwähnte Datenschutz-URL kann im Geschäftsbriefkopf genannt werden. Automatisch veröffentlicht werden unter dieser Datenschutz-URL dann die Unterlagen gem. §13 und §14 DSGVO sowie die möglichen  Vordrucke für Einwilligungserklärungen. Alle Unterlagen werden automatisch erzeugt. Auch eine Gliederung kann auf den WWW-Server in Form eines Inhaltsverzeichnisses inkl. der Links auf die einzelnen Verarbeitungstätigkeiten generiert werden. 

Der entscheidende Aspekt für eine WWW-Veröffentlichung besteht darin, den gesamten Workflow rund um das Thema DSGVO so effizient wie irgend möglich zu gestalten. Mithilfe der Webanwendung ist schon das Vorhalten und die Pflege des Verzeichnisses der Verarbeitungstätigkeiten arbeitstechnisch auf ein Minimum an Aufwand reduziert. Für die Administration muss kein nennenswerter Aufwand betrieben werden. Die einzelnen Dokumente (d.h. Infoblätter/Merkblätter + Einwilligungserklärungen) werden für die Fachabteilungen automatisch als PDF-Dokumente generiert. Auch das gesamte Verzeichnis aller Verarbeitungstätigkeiten wird automatisch zusammengestellt, damit es dem DSB oder einer Aufsichtsbehörde zur weiteren Prüfung überlassen werden kann. Um diesen gesamten Workflow noch abzurunden, fehlt noch eine Sache. Und zwar müssen die Info-/Merkblätter den Betroffenen zugänglich gemacht werden. Dafür bietet sich die Homepage mit einer prägnanten Datenschutz-URL förmlich an, auf die ganz leicht verwiesen werden kann. Und diese Quelle soll völlig automatisiert bereitgestellt werden. Das schließt keinesfalls aus, , dass die generierten PDF-Infoblätter seitens einer Fachabteilung möglicherweise auch noch ausgedruckt werden. Es ist letztlich eine rein organisatorische Fragestellung, inwieweit Printfassungen erstellt werden, um diese aus datenschutzrechtlichen Aspekten ggfs. als Aushang zu veröffentlichen oder zum Bestandteil von Antragsunterlagen den Betroffenen zu überlassen. Entscheidend ist, dass es eine elektronische eine Quelle gibt, an der der alle öffentlich zugänglichen Datenschutzinfos zu finden sind. Genau das ist dann die prägnante WWW-Datenschutz-URL.

Die Internetveröffentlichung mithilfe eines FTP-Upload wird nicht global für alle Mandanten eingerichtet. Es wird differenziert welcher Mandant individuell diese Funktionalität wünscht. Um eine die FTP-Übertragung einzuschalten, muss auf dem Server im Verzeichnis /var/www/ftpconfig eine Konfigurationsdatei existieren, die dem Muster bzw. Namensschema mandant.php entspricht. Der Mandantenname ist eine kurze und prägnante Bezeichnung, die frei wählbar ist und bereits beim Einrichten eines neuen Mandanten festgelegt wird. Weitere Informationen diesbezüglich sind zu Beginn dieses Handbuches zu finden. Der Mandantenname ist ein Teil im Namen der AD-Gruppen. Die Datei mandant.php würde beispielsweise beim  Mandanten lkdh dann lkdh.php heißen.

Da Internetveröffentlichung (FTP-Übertragung) hängt lediglich vom Vorhandensein dieser Datei mandant.php ab. So kann eine WWW-Veröffentlichung vorübergehend oder dauerhaft für einen Mandanten auch wieder abgeschaltet werden, indem einfach die Datei mandant.php umbenannt wird oder komplett gelöscht wird.

Die FTP-Konfiguration ist nicht in die Weboberfläche integriert. Die Konfiguration muss mittels SSH-Login auf Shell-Ebene erfolgen, indem die o.a. Konfigurationsdatei bearbeitet wird. Der Superadmin kann allerdings bei einem Login in die Webanwendung visuell erkennen, ob die FTP-Übertragung für einen Mandanten existiert oder nicht. Weitere Änderungen/Einstellungen diesbezüglich lässt die Weboberfläche dann nicht zu.
BEISPIEL: /var/www/ftpconfig/lkdh.php

Für den Mandanten „lkdh“ sind in der DSGVO-Webanwendung diverse PDF-Dateien vorhanden. Ob diese PDF-Dateien seitens der Webanwendung selbst erstellt wurden (automatisches Generieren der Info-/Merkblätter und Einverständniserklärungen), oder ob diese PDF-Dateien aus einer fremden Quelle seitens der Nutzer bei bestimmten Verarbeitungstätigkeiten hochgeladen wurden, spielt für die weitere FTP-Übertragung auf die WWW-Homepage keine Rolle. Ausschlaggebend für eine FTP-Übertragung ist, dass es sich bei diesen PDF-Dateien um Dokumente handelt, für die der Haken „Internetveröffentlichung“ seitens der Benutzer angehakt ist. Ist der Haken nicht gesetzt, oder wird dieser Haken im Nachhinein wieder herausgenommen wird, werden keine Informationen für die Verarbeitungstätigkeit im WWW angezeigt.

Für alle Verarbeitungstätigkeiten, die auf der WWW-Homepage angezeigt werden sollen, könnte jeweils eine separate Inhaltsseite (HTML-Seite) mithilfe eines Template generiert werden. Ob diese HTML-Seite jedoch benötigt wird oder nicht, ist eine rein organisatorische Fragestellung, die davon abhängt, wie die öffentliche WWW-Darstellung eigentlich aussehen soll. Sofern die Info-/Merkblätter u. Einwilligungserklärungen im WWW nur als PDF-Dateien angezeigt werden sollen, ist die Anwendung separater HTML-Seiten unnötig.
Durch die PHP-Datei „mandante.php“ (in diesem Beispiel wäre das lkdh.php) werden zwei Templates erzeugt: 
#### Template #1 
Es ist hinterlegt, wie auf dem WWW-Server die Landingpage bzw. Einstiegsseite der o.g. Datenschutz-URL aussieht. Soll dort eine Gliederung mit einem Inhaltsverzeichnis erscheinen? Oder kein Inhaltsverzeichnis? Sollen alle Verarbeitungstätigkeiten dort der Reihe nach aufgelistet werden? Soll dort eine Gruppierung anhand der Abteilungen erfolgen? Sollen die Links der Verarbeitungstätigkeiten auf PDF-Dateien verzweigen oder sollen solche Links auf diverse einzelne HTML-Seiten verzweigen? Solche Dinge können als Template mithilfe der FTP-Konfigurationsdatei erzeugt werden.
#### Template #2
Wie sollen eigentlich die einzelne Inhaltsseiten für eine einzelne Verarbeitungstätigkeit aussehen? Die Frage ist nur dann relevant, sofern solche einzelnen HTML-Seiten überhaupt erzeugt werden sollen? Die Entscheidung ob solche HTML-Seiten produzieren werden, könnte organisatorischer beispielsweise von der Menge an verfügbaren Informationen abhängig gemacht werden, welche auf der WWW-Seite überhaupt sichtbar sind. Möglicherweise soll aber auch eine vorhandene WWW-Anzeige im Laufe der Zeit korrigiert werden, falls sich der Umfang der vorhandenen Infos verändert, die die Fachabteilungen beibringen? Der Code zum Generieren der Templates ist jedenfalls recht klein, so dass es keine weitere PHP-Datei als Template gibt, sondern dieser Code direkt in der FTP-Konfiguration eines Mandanten mit enthalten ist.

**HINWEIS:**
Für die Bearbeitung der Konfigurationsdatei „mandanten.php“ sind geringe PHP-,  HTML- und CSS-Kenntnisse nötig! Ein Musterdatei ist nach der Installation der Webanwendung unter /var/www/ftpconfig/beispiel.php als Referenz zu finden. Diese Datei kann als Basis benutzt werden und auf die eigenen Bedürfnisse abgestimmt werden.

### FTP-Zugangsdaten für WWW-Server hinterlegen

Die Veröffentlichung mittels SFTP ist nicht vorgesehen, es muss FTP benutzt werden.  Zum Editieren der FTP-Zugangsdaten des öffentlichen WWW-Servers, muss die Konfigurationsdatei  /var/www/ftpconfig/mandant.php in einem Editor aufgerufen werden. Dort befinden sich folgende Einträge: 

`$FTP_HOST="www.test.de“; `

 	`# oder  $FTP_HOST="www.test.de/ordnername“;`

 	`# oder  $FTP_HOST=“www.test.de/ordner1/ordner2“;`

`$FTP_USER","benutzer01";`

`$FTP_PASS","DeinPasswort";`

### Cronjob und Script für die Internetveröffentlichung

Die FTP-Übertragung auf den öffentlichen WWW-Server findet zwar in regelmäßigen Abständen statt, doch dafür gibt es keinen zusätzlichen Cronjob nötig. Der bereits vorhandene Cronjob, der auch bereits den Datenabgleich mit dem AD vornimmt, ruft automatisch auch das Script für den FTP-Datenabgleich mit auf.
Das FTP-Script schiebt immer das „ganze Datenmaterial“ zum öffentlichen WWW-Server und nicht nur modifizierte Einzeldateien. Dadurch würde beispielsweise automatisch eine „Heilung“ erfolgen, falls der WWW-Server zwischenzeitlich aufgrund  eines Netzwerkfehlers oder eines Ausfalls nicht erreichbar war und dennoch die Fachabteilungen weiterhin Daten erfassen/modifizieren, die eine WWW-Relevanz haben. Das bedeutet, es könnte theoretisch auf dem WWW-Server der Inhalt des Zielverzeichnis auch komplett gelöscht werden, da der Cronjob beim nächsten Durchlauf den Inhalt ohnehin neu erstellt.
Passt ein Benutzer hingegen beim Bearbeiten einer Verarbeitungstätigkeit die Option „Internetveröffentlichung Ja/Nein“ an, findet für diese eine spezifische Verarbeitungstätigkeit sofort ein Datenabgleich mit dem öffentlichen WWW-Sever statt. Es wird in einem solchen Fall nicht gewartet, bis der Cronjob das nächste Mal läuft. Die Benutzer könnten dadurch beispielsweise sofort Einsicht nehmen, wie eine WWW-Ansicht für die von ihnen absolvierten Tätigkeit „in Echt“ aussieht. 
Bei einer FTP-Übertragung ist es nicht nötig, Datenschutzunterlagen als Arbeitsschritt mithilfe eines CMS in den eigenen Internetauftritt einzustellen, um Datenschutzinformationen der Öffentlichkeit zu präsentieren. Es reicht aus, die Bearbeitung der Verarbeitungstätigkeiten in der Webanwendung vorzunehmen. Diese Bearbeitung ist aus datenschutzrechtlichen Gründen ohnehin unerlässlich. Mithilfe der FTP-Veröffentlichung  wird nicht nur der Personalaufwand für die einmalige Bereitstellung von Datenschutzinfos im öffentlichen WWW eingespart, sondern das vermeidet insbesondere die spätere redaktionelle Arbeit, die veränderten Datenschutzinfos laufend im WWW immer aktuell zu bekommen.
Soll die FTP-Übertragung – aus welchen Gründen auch immer – zwischenzeitlich kontrolliert werden, kann das im Cronjob hinterlegte Script auf Shell-Ebene von Hand gestartet werden.
Sobald eine FTP-Übertragung mithilfe des Cronjob gestartet wird, arbeitet der dazugehörige Mechanismus seinen Auftrag im Hintergrund technisch in der Art und Weise ab, dass die betroffenen PDF-Dateien aus den Speicherorten des Servers geholt werden, die beim Installieren der Webanwendung festgelegt wurden. Die darüber hinaus möglicherweise vorgesehenen HTML-Dateien werden on the fly mithilfe der FTP-Konfigurationsdatei temporär erzeugt und dann auf den WWW-Server übertragen werden. Diese „on the fly“ generierten HTML-Dateien werden und nach der FTP-Übertragung lokal unmittelbar wieder gelöscht.
Plugin für Nolis-CMS

Für das CMS der Firma Nolis existiert neben der regulären FTP-Übertragung noch eine zusätzliche Erweiterung (Plugin). Dieses Plugin sorgt dafür, dass nicht nur eine die FTP-Übertragung zum WWW-Server stattfindet, sondern dass die PDF-Dokumente auch im CMS-Container gespeichert und bei Veränderungen dort aktualisiert werden,  sobald sich inhaltlich Datenschutzinfos verändern. Kommt das Plugin für das Nolis-CMS zum Einsatz, wird eine zusätzliche INI-Datei erstellt (Details werden an dieser Stelle nicht nähe ausgeführt). In der FTP-Konfigurationsdatei wird zusätzlich eine Variable ergänzt, die eine Call-URL beinhaltet, um nach einer erfolgreichen FTP-Übertragung beim CMS einen Trigger auszulösen, der den Importvorgang innerhalb des CMS startet. Für Rückfragen wird auf den Softwarehersteller Nolis verwiesen.
Status der Internetveröffentlichung aus Benutzersicht

Ist die WWW-/FTP-Funktion für einen Mandanten eingeschaltet ist, sehen die Benutzer in der Übersicht aller Verarbeitungstätigkeiten eine zusätzliche Spalte namens „Internet“. Diese Spalte beinhaltet visuell für jede einzelne Verarbeitungstätigkeit den Status, um einen sofortigen Überblick zu haben, welche Verarbeitungstätigkeiten im WWW veröffentlicht sind oder nicht.
Ist die WWW-/FTP-Funktion eingeschaltet, kann innerhalb jeder Verarbeitungstätigkeit die Option angeklickt werden, ob die Verarbeitungstätigkeit im Internet erscheinen soll oder nicht. ANMERKUNG: Es muss nicht zwangsläufig jede Verarbeitungstätigkeit öffentlich im WWW erscheinen, es gibt auch Arbeitsprozesse, bei denen die Verarbeitung personenbezogener Daten nur eine Binnenwirkung hat (z.B. Mitarbeiterdaten verarbeiten).
Klickt ein Benutzer in der Webanwendung den Button „Internet veröffentlichen“, dann wird die Verarbeitungstätigkeit sofort auf die WWW-Homepage hochgeladen und veröffentlicht. Deaktiviert ein Benutzer bei einer Verarbeitungstätigkeit die Option „Internet veröffentlichen“,  wird im Gegenzug die Verarbeitungstätigkeit umgehend vom WWW-Server entfernt. Hinweis: Die diversen Suchmaschinen im Internet halten bekanntlich in vielen Fällen weiterhin solche Infos or, auch wenn sie „zurückgezogen“ werden…
Sind auf dem WWW-Server Verarbeitungstätigkeiten vorhanden und wird die FTP-Übertragung dann gestoppt sowie erst zu einem sehr viel späteren Zeitpunkt wieder eingerichtet, muss nichts weiter geprüft oder unternommen werden. Die Plausibilität hinsichtlich des Datenbestandes prüft das FTP-Script. 
 

## F A Q
### Was passiert mit vorh. Verarbeitungstätigkeiten, wenn eine AD-Gruppe gelöscht wird?

Wird eine AD Gruppe gelöscht, die bereits in der Webanwendung mit einer Volltextbezeichnung versehen ist und in der auch schon Verarbeitungstätigkeiten erfasst worden sind, bleiben diese Verarbeitungstätigkeiten nach dem Löschen der AD-Gruppe weiterhin vorhanden.  Diese gehören gehören aus Eigentümersicht dann allerdings niemanden mehr. Nur noch der Administrator eines Mandanten sieht diese Einträge dann. Es erscheint die bisherige Volltextbezeichnung der Gruppe auch weiterhin noch in diesen Verarbeitungstätigkeiten. Der Administrator des Mandanten kann die Verarbeitungstätigkeiten bearbeiten und einer anderen Abteilung zuordnen. Dazu klickt der Administrator in den Stammblatt der Verarbeitungstätigkeit in das Feld „Verantwortliche Organisationseinheit“ und wählt aus der DropDown-Liste eine andere Abteilung aus, in die die Verarbeitungstätigkeit geschoben werden soll..

### Können vorh. Verarbeitungstätigkeiten in einen anderen Mandanten verschoben werden?

Um existierende Verarbeitungstätigkeiten in einen anderen oder in einen neuen Mandanten zu verschieben, ist es nötig, einen Superadmin in der Webanwendung zu betreiben. Der Superadmin ist berechtigt auf mehrere Mandanten zuzugreifen. Die gewünschten Verarbeitungstätigkeiten kann der Superadmin in der Webanwendung markieren und in einen anderen Mandanten rüberschieben, indem er in den Stammdaten der betreffenden Verarbeitungstätigkeit das Feld „Verantwortliche Organisationseinheit“  anklickt und dort die Abteilung eines anderen Mandanten ausgewählt. Da der Superadmin alle Mandanten sieht, ist nur er in der Lage solche Verschiebungen mandantenübergreifend vorzunehmen. 
Was passiert, wenn in einer AD-Gruppe keine Nutzer vorhanden sind?

Dies ist ein ganz normaler Zustand der in der täglichen Praxis gelegentlich eintritt. Scheidet ein Mitarbeiter aus dem Dienst aus, wird im Zuge der regulären Benutzerverwaltung sein Account im AD gelöscht. Sollte das jedoch zufällig der letzte Nutzereintrag dieser AD-Gruppe (DSGVO-Gruppe) gewesen sein, wäre aufgrund des nächsten AD-Sync in der Webanwendung anschl. auch kein Nutzer für diese Gruppe mehr registriert. Dies hat technisch allerdings keine Auswirkung.  Die Verarbeitungstätigkeiten hängen nicht an dem einzelnen Nutzerkonto, sondern aus Eigentümersicht immer nur an der Gruppe. Persönliche oder private Einträge einzelner Nutzer gibt es nicht im Verzeichnis der Verarbeitungstätigkeiten. Nach dem Löschen des letzten Nutzerkontos ist in der betreffenden Abteilung keine Person mehr in der Lage, die vorhandenen Verarbeitungstätigkeiten redaktionell zu verändern. Dazu muss lediglich im AD ein anderer Nutzer in die betreffende AD-Gruppe aufgenommen werden, damit die Fachabteilung ihre Verarbeitungstätigkeiten wieder pflegen kann.

### Eine AD-Gruppe wurde angelegt, sie erscheint  aber nicht in der Webanwendung ?

In den Erläuterungen unterhalb „Cronjob und Script für die Internetveröffentlichung“ ist in diesem Handbuch erläutert, wie der Abgleich zwischen dem AD und der Webanwendung erfolgt. Das dort genannte Script kann nach einem SSH-Login auf Shell-Ebene von Hand ausgeführt werden. Erscheint danach immer noch keine AD-Gruppe in der DSGVO-Webanwendung, sollte zusätzlich der Debug-Modus eingeschaltet werden, um den eigentlichen Fehler ausfindig zu machen (Erläuterungen Debug-Modus siehe unterhalb „Installation Schritt 2 – PHP-Webanwendung herunterladen und einrichten“). Ein anderer Grund, weshalb die AD-Gruppe nicht in der Webanwendung erscheint, könnte eine falsche Schreibweise im AD-Gruppennamen beim Präfix oder beim Mandantennamen sein (Erläuterungen siehe unterhalb „ AD-Gruppennamen“).

### Kann eine Liste aller EDV-Programme als Excel oder CSV importiert werden?

Es kann eine vorhandene Exceldatei eingelesen werden, um die Softwareliste zu importieren. Die XLS-Importdatei muss nach folgenden Spielregeln aufgebaut sein. Der Import kann auch häufiger wiederholt werden. Dann werden Änderungen auch nachträglich importiert. 
* Die Exceldatei darf nur aus einem Tabellenblatt bestehen. Der Name dieses Tabellenblattes  muss „Softwarekataster“ lauten (das ist wichtig)
* Achtung, Groß-/Kleinschreibung bei den Spaltenüberschriften muss beachtet werden!
* Die Reihenfolge der Spalten spielt keine Rolle
* Die nachfolgende Spaltenüberschriften müssen in der Exeltabelle zu finden sein:

*   SPALTENÜBERSCHRIFT: Software 
Dies ist der Name/Bezeichnung der Anwendung bzw. des Softwareproduktes

  * SPALTENÜBERSCHRIFT: DSGVO
Wert/Inhalt:   ja / nein
Der Eintrag entscheidet darüber, ob die jeweilige Zeile aus der Exceltabelle als Softwareprodukt in die DSGVO-Webanwendung eingelesen wird oder nicht. Es müssen nicht unbedingt alle Einträge aus der Exceltabelle in die DSGVO-Webanwendung importiert werden. Mithilfe dieses Eintrages kann das verhalten gesteuert werden.

  * SPALTENÜBERSCHRIFT: Fachdienst
Die Exceldatei wird für einen bestimmten Mandanten eingelesen. Deshalb ist der Name des Mandanten bekannt und muss nicht extra in Excel angegeben  werden. Bei jeden Mandanten gibt es allerdings verschiedene Abteilungen (Fachdienste). Diese Info sollte/muss in Excel für jedes Softwareprodukt vermerkt sein, wenn beim Import die Zuordnung berücksichtigt werden soll. Die Bezeichnung, die dabei in Excel als Bezeichnung eingegeben werden muss, ist identisch mit der Bezeichnung, wie sie analog auch im AD benutzt wird: 
BEISPIEL = DIE AD-GRUPPE HEISST:  dsgvo-lkdh-fd12
IN EXCEL MUSS DIE DANN DIE ANGABE WIE FOLGT LAUTEN:  fd12
Würde in der Exceldatei als Wert ebenfalls „dsgvo-lkdh-fd12“  eingetragen, funktioniert der Import nicht. Soll das Softwareprodukt mehreren Abteilungen gleichzeitig zugeordnet werden, kann das beim Import ebenfalls eingelesen werden.  Mehrfachnennungen im Feld „Fachdienst“  können einfach durch Komma angegeben werden. Steht das Softwareprodukt flächendeckend allen Arbeitsplätzen im gesamten Hause zur Verfügung, kann in Excel im Feld „Fachdienst“ als Bezeichnung „hausweit“ angegeben werden. Der Importvorgang wird dann das Softwareprodukt automatisch allen Abteilungen zuordnen, die bis zu dem Zeitpunkt für den Mandanten in der DSGVO-Webanwendung vorzufinden sind.

  * SPALTENÜBERSCHRIFT: TOM 
Wert/Inhalt: Hier kann der „Shortcode“ der TOM eingetragen werden, sofern beim Importvorgang bereits eine TOM an das Softwareprodukt gekoppelt werden soll (bzw. umgekehrt). Der Shortcode der TOM‘s kann in der DSGVO-Webanwendung unter dem Menüpunkt Administration -> Technische und Organisatorische Maßnahmen ermittelt/hinterlegt werden. Soll ein Softwareprodukt an mehrere TOM’s gleichzeitig gekoppelt werden, kann das beim Import berücksichtigt werden. Mehrfachnennungen im Feld „TOM“  können durch Komma getrennt angegeben werden.

  * SPALTENÜBERSCHRIFT: Anbieter/Hersteller  
Dies ist der Name des Softwareherstellers 

  * SPALTENÜBERSCHRIFT: Kurzbeschreibung 
Dies ist eine kurze textliche Beschreibung für die Softwareanwendung
Der Import bedeutet grundsätzlich, dass die in der Exceldatei aufgelisteten Softwareprodukte in die DSGVO-Webanwendung eingelesen werden. In der Webanwendung müsste der Administrator mithilfe des Menüpunktes „EDV-Anwendung“ (Softwarekataster) dann im Nachhinein jedes Softwareprodukt den entsprechenden Abteilungen einzeln zuweisen. Erst dadurch sehen die Benutzer dann die Einträge in ihrer DropDown-Liste zur weiteren Auswahl. Diese Zuweisung kann aber beim Import bereits automatisiert werden, indem die Spalte „Fachdienst“ in der Exceldatei befüllt wird. Ist in der Exceldatei für jedes Softwareprodukt im übertragenen Sinne der Name der AD-Gruppe vermerkt (vgl. Spalte „Fachdienst“), erspart das einiges an administrativer Arbeit in der DSGVO-Webanwendung, weil sich das dort dann erübrigt. Beim Import gilt das gleiche Prinzip für die TOM’s. In den beiden Excelspalten „Fachdienst“ und „TOM“  ist jeweils die Mehrfachnennung möglich, indem Einträge durch Komma getrennt werden.

### Kann die DropDown-Anzeige der Mitarbeiterliste verändert werden?

1. GRUNDSÄTZLICH SIND DAS 2 LISTEN
Soll die DropDown-Anzeige der „Mitarbeiterliste“ beleuchtet werden, müssen 2 verschiedene Listen differenziert werden! 
Einerseits gibt es die DropDown-Liste, die ein Nutzer anklickt um überhaupt einen Ansprechpartner für eine Verarbeitungstätigkeit hinzuzufügen. Der Klick auf diese DropDown-Liste zeigt bei der erstmaligen Benutzung eine leere Liste und im laufenden Betrieb später eine ziemlich kurze Liste. Mithilfe dieser DropDown-Liste ist eine schnelle und unkomplizierte Bearbeitung der Verarbeitungstätigkeiten möglich. In dieser Liste befinden zur Auswahl eines Ansprechpartners jene Ansprechpartner, die häufig benutzt werden. Für die weitere Erläuterung wird der Begriff „kurze Liste“ benutzt. 
In der kurzen Liste können sich gleichermaßen Freitexteinträge als auch AD-Einträge parallel befinden. Um in die „kurzen Liste“ überhaupt erst einen neuen Eintrag hineinzubekommen, existiert ein selbstsprechender Button. Wird dieser Button betätigt, kann der Nutzer in einem zweiteiligen Fenster wahlweise den Freitexteintrag als Adresse eintippen oder einen Mitarbeitereintrag aus dem AD suchen/auswählen/hinzufügen. Als Begriff für diese DropDown-Liste mit allen Mitarbeitern des AD wird für die weitere Erläuterung der Begriff „lange Liste“ benutzt.
2.  „KURZE LISTE“: DIE LISTE HAT AUCH AUSWIRKUNG AUF DIE PDF-DOKUMENTE
Die Anzeige der Ansprechpartner in der „kurzen Liste“ ist standardmäßig nach folgendem Muster aufgebaut. Der Aufbau hat sich in der Praxis gut bewährt:
{Nachname}, {Vorname}, {Straße}, {PLZ} {Ort}, Telefon: {Telefon} Email: {email} 
Handelt es sich um einen Freitexteintrag, füllt der Nutzer selbstverständlich alle Felder aus. Handelt es sich hingegen um einen AD-Eintrag, setzt das voraus, dass das AD korrekt gepflegt wird und alle Datenfelder im AD ordnungsgemäß mit Inhalt versorgt sind. Dieser Zustand sollte in jedem Unternehmen gegeben sein. Ist das nicht der Fall, könnte möglicherweise der Wunsch bestehen, die Darstellung auf die eigenen Bedürfnisse anzupassen?
Die Darstellung des o.a. Muster betrifft nicht nur die DropDown-Anzeige („kurze Liste“), sondern parallel auch die generierten PDF-Dokumente. In den PDF-Dokumenten werden für die diversen Verarbeitungstätigkeiten ebenfalls Ansprechpartner entsprechend des Musters angezeigt.
Soll die o.a. Standard-Darstellung verändert werden, ist das möglich. Es sollte lediglich bedacht werden, dass sich dann die DropDown-Darstellung („kurze Liste“) und die Anzeige in den PDF-Dateien gleichzeitig verändert. Gründe für die Anpassung könnten sein, dass beispielsweise ein Feld „Anrede“ zusätzlich ergänzt werden soll oder z.B. die Felder Straße, PLZ und Ort gelöscht werden sollen, wenn solche Infos nicht im AD abgreifbar sind. 
Der eigentliche Eingriff kann vorgenommen werden, indem auf dem Server die Datei /includes/daten.class.php bearbeitet wird.  Dort sorgt die Zeile 52 mit dem hier grün markierten Bereich für die Ausgabe der Infos  (Hinweis: „realname“ bedeutet „Nachname, Vorname“):

`$ret[] = array("label" => $realname.", ".$ad_user["strasse"]." ".$ad_user["plz"]." ".$ad_user["ort"]." Telefon: ".$ad_user["telefon“].“ Email: ".$ad_user["email"],"val" => $row["person_id"]);`

Es wird empfohlen, hausinternen die Anwender der DSGVO-Webanwendung im Rahmen einer Einweisung/Schulung organisatorisch darauf hinzuweisen, dass sie nach Möglichkeit keine Freitexteinträge als Ansprechpartner hinzufügen, sondern vorzugsweise immer auf die vorhandene Mitarbeitereinträge des AD zurückgreifen. In Einzelfällen lässt sich das vielleicht nicht einrichten. Ein Einzelfall könnte z.B. vorliegen, wenn Dritte als Ansprechpartner für eine Verarbeitungstätigkeit zu verzeichnen sind, für die es aber gar kein Windows-Benutzerkonto/AD-Eintrag gibt.
Ob eine Zuordnung von Ansprechpartnern letzten Endes über Freitexteinträge oder über die AD-Einträge geschieht, ist eine reine interne organisatorische Entscheidung. 

3. „LANGE LISTE“: DIE LISTE STAMMT AUS DEM ACTIVE DIRECTORY => AD-FILTER SETZEN
Um Mitarbeitereinträge in die „kurze Liste“ zu bekommen, muss zunächst in der „langen Liste“ der gewünschte Mitarbeiter gesucht und angeklickt werden. Die Anzeige der „langen Liste“ ist standardmäßig nach folgendem Muster aufgebaut:
{Nachname}, {Vorname}
Die „lange Liste“ würde aber alle Windows-Nutzerkonten des AD hausweit auflisten. Das ist natürlich nicht zielführend und würde den Nutzer an einigen Stellen irritieren, weil auch Adminkonten, Testkonten, Synckonten oder anderen administrative Einträge in der DropDown-Auswahl sichtbar wären. Um die Anzeige einzuschränken,  kann der LDAP-Zugriff gefiltert werden. Nutzerkonten aus dem AD, die nicht in der Liste erscheinen sollen, könnten entweder anhand von Mustern aussortiert werden oder es könnte auch im Ausschlussverfahren gearbeitet werden, indem nur Nutzerkonten aus dem AD ausgelesen werden, die einem ganz bestimmten Muster entsprechen (BEISPIEL: Feld E-Mailadresse in den Stammdaten ist nicht leer und enthält zusätzlich das Muster „@deine-domain.de“). Wie ein AD-Zugriff sinnvollerweise gefiltert wird, kann nicht pauschal beantwortet werden. Das hängt individuell von der Datenpflege und dem Inhalt des eigenen AD ab. Als Orientierung sei angemerkt, dass versucht werden sollte, eine Auflistung in die DropDown-Auswahlliste hineinzubekommen, die weitestgehend alle natürlichen Personen beinhaltet.
Der AD-Zugriff bzw. der AD-Filter kann in der Datei /var/www/html/cron.php bearbeitet werden. 
In Zeile 27 beginnt dort die Schleife, die alle AD-Benutzerkonten der Reihe nach durchläuft

`foreach ($entries as $e) {`
 
Der AD-Filter kommt gleich als nächstes und beginnt direkt in Zeile 29:

`if( isset($e['mail'][0]) AND isset($e['samaccountname'][0]) AND isset($e['sn'][0]) AND isset($e['givenname'][0]))`
`{`
	`… # hier dann die Bearbeitung der einzelnen AD-Felder`
`}`

Die Bearbeitung der einzelnen AD-Felder, die innerhalb vom Filters dann aufbereitet werden, sehen beispielsweise so aus:

`if(isset( $e["telephonenumber"][0]))`
  `$telefon = $e["telephonenumber"][0];`
`else`
  `$telefon = "";`

In Zeile 81 wird z.B. der Anzeigename erzeugt, der sich aus „Nachname, Vorname“ zusammensetzt:

`$vorname = $e["givenname"][0];`
`$nachname = $e["sn"][0];`
`$name = $nachname.", ".$vorname;`

Weitere Informationen, Details und Beispiele können der Datei /var/www/html/cron.php entnommen werden
Da die Verarbeitung einer sehr großen Stammdatenmenge performant stattfinden muss, speichert die Webanwendung die Basisinfos der Mitarbeiter lokal als Cache in einer Benutzertabelle. Durch den Cronjob werden diese Infos stündlich modifiziert/aktualisiert/gelöscht. Der Cache kann auch ausgeschaltet werden um Live-Abfrage gegenüber dem LDAP zu produzieren. Das ist aber nicht sinnvoll und wird in diesem Handbuch nicht näher erläutert. 

### Kann das Layout der generierten PDF-Dateien angepasst werden?
Beim Erzeugen des Verzeichnisses aller Verarbeitungstätigkeiten werden aus dem aktuellen Datenbestand die gewünschten PDF-Dokumente generiert. Darin sind alle Infos zusammengefasst. Diese PDF-Dateien sind mit einem neutralen Layout versehen. Zunächst wird ein Deckblatt erzeugt. Neben den Stammdaten eines Mandanten befinden sich auf diesem Deckblatt das hochgeladene Logo und die allgemeinen Kontakten. Danach wird für die Verarbeitungstätigkeiten ein Inhaltsverzeichnis generiert. Auch die einzelnen Inhalte der Verarbeitungstätigkeiten werden im generierten PDF-Dokument wertneutral angezeigt. Das Logo befindet sich ebenfalls in den Verarbeitungstätigkeiten.
Soll das neutrale Standardlayout möglicherweise weitergehend individualisiert werden, sind Programmierkenntnisse in der Sprache PHP nötig. Die DSGVO-Webanwendung nutzt zum Generieren von PDF-Dateien die freie PDF-Library fpdf. Details zu dieser Softwarebibliothek sind unter http://www.fpdf.org zu finden. Auf dem Server ist das Script /includes/pruefbericht.fpdi.php  der geeignete Einstiegspunkt, sich näher in die Materie einzuarbeiten. Eine Dokumentation zum individuellen Verändern des PDF-Layouts der ist nicht Gegenstand dieses Handbuches.

### Was passiert, wenn ein Windows-Account versehentlich in 2 Admingruppen zugeordnet ist?
Die Zugriffssteuerung bzw. die Benutzerverwaltung erfolgt komplett über das AD. Die Nutzer, denen ein Login für die DSGVO-Webanwendung ermöglicht werden soll, werden der jeweiligen Abteilung (sprich AD-Gruppe) zugeordnet. Nutzer können problemlos bei mehreren Gruppen (also Abteilungen) im AD Mitglied sein. 
Ob ein Benutzer dabei auch zum Administrator erklärt werden soll, hängt von den organisatorischen Gegebenheiten ab. Soll ein Nutzer in der Webanwendung  zum Administrator erklärt werden, muss der Windows-Account lediglich in der „admin“-Gruppe im AD aufgenommen werden.
Wird die DSGVO-Webanwendung mit mehreren Mandanten betrieben, muss für jeden Mandanten eine separate „admin“-AD-Gruppe eingerichtet werden. Es sollte organisatorisch darauf geachtet werden, dass ein Administrator dann aber nur einer „admin“-Gruppe zugeordnet wird. Die Aufgabe des Administrators besteht letzten Endes darin, u.a. die finalen PDF-Dokumente zu erstellen, in denen alle Verarbeitungstätigkeiten zusammengefasst werden. 
Wird ein Benutzer im AD versehentlich in zwei „admin“-Gruppen zugeordnet, ist das ein organisatorisches Problem. Technisch sieht es so aus, dass alle Admin-Gruppen in alphabetischer Reihenfolge eingelesen werden und dabei die erste Admin-Gruppe, in denen der Nutzer Mitglied ist, dann benutzt wird. Benutzt wird heißt, dass er in der Webanwendung dort dann als Administrator verzeichnet ist. Ist der Nutzer hingegen im AD nun noch in weiteren Admin-Gruppen ebenfalls Mitglied, spielt das insofern keine Rolle mehr, weil alle restlichen Gruppen beim Einlesen gar nicht mehr berücksichtigt werden, nachdem der erste Treffer („Admin-Mitgliedschaft“) gefunden wurde. Deshalb sollte darauf geachtet werden, dass im AD der Nutzer nur einer einzigen Admin-Gruppe zugeordnet wird.

**FAZIT: **

In der Admin-Gruppe für einen Mandanten kann es beliebig viele Administratoren geben. Allerdings kann ein einzelner Nutzer nur bei einem Mandanten Administrator sein. Soll ein Nutzer aus administrativer Sicht auf mehrere Mandanten Zugriff erhalten, muss das über die Gruppe „Superadmin“ gelöst werden (siehe Ausführungen unter „Erste Schritte bei der Installation“) .

### Was passiert, wenn ein Benutzer bei 2 Mandanten tätig ist?
Der Zustand kommt in der Praxis vermutlich selten vor, aber aus technischer Sicht der Webanwendung funktioniert das problemlos. Im AD muss das Windows-Konto dann lediglich nur den passenden AD-Gruppen zugeordnet werden. Die Tätigkeit innerhalb von 2 verschiedenen Mandanten funktioniert aber nur bei „normalen“ AD-Gruppen. Ein Nutzer kann hingegen nicht bei mehreren Mandaten in der Admin-Gruppe Mitglied sein (Ausführungen siehe oben).

### Was lautet der Mandantenname und wie finde ich den heraus?
Es gibt kein spezielles Feld und keinen speziellen Konfigurationseintrag, in dem die Bezeichnung des Mandanten (Mandantenname) hinterlegt ist. Der Name eines Mandanten ist eine kurze prägnante Bezeichnung und dieser geht aus dem AD-Gruppennamen hervorgeht (siehe Ausführungen „Installation Schritt 4 Wichtige Info zum AD-Gruppennamen“). Der Mandantenname ist ein Teil des AD-Gruppennamen. Um den Namen eines Mandanten herauszufinden, muss also lediglich im AD nachgesehen werden, welche Bezeichnung dort in der Vergangenheit beim Anlegen der DSGVO-Gruppen benutzt wurde.

