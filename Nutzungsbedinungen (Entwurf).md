# Nutzungsbedingungen der FAU WissKI Cloud (Entwurf vom 27. Juli 2020)

> This document is a legal contract. Michael opposed this in favor of principles
> I am not sure about principles being enough; I don't think those are enforcable. 

Die [AGFD](http://agfd.fau.de) stellt allen Forschenden der FAU auf Antrag Instanzen des [WissKI Systems](http://wiss-ki.eu) zur Verfügung und berät sie bei der Einrichtung und Betrieb der Instanz. Nutzung des WissKI Systems unterliegt den Bedingungen in diesem Dokument.

Eine englische Übersetzung dieses Dokuments ist hier verfügbar. Die AGFD bemüht sich, die Übersetzung auf dem aktuellen Stand zu halten, allerdings kann dies nicht garantiert werden. Nur die deutsche Fassung ist Rechtsgültig.

> Michael does not want a translation. 

Upon request, the [AGFD](https://www.agfd.fau.de/) provides all FAU researchers with instances of the [WissKI system](http://wiss-ki.eu/) and provides them with advice about setting up and operating it. Use of the WissKI system is subject to the terms and conditions in this document.

An English translation of this document is available here. AGFD attempts to keep it up-to-date, however it is ultimately maintained as a courtesy translation only. In case of conflict between the two versions, only the german version is legally binding.


## 1. Definitionen
    

Dieses Dokument stellt die Bedingungen zur Nutzung des WissKI Cloud Services dar.


Im folgenden werden folgende Begriffe benutzt:

### § 1.1
    

“Wir”, “Uns”, “Dienstleister”, “AGFD” steht für

AGFD Forschungsdaten und Forschungsinformation

> We need to expand the full legal address

### § 1.2
    

“System”, “WissKI Cloud”, “Service, “Service Webseite” bezeichnet das System welches unter [https://wisski.agfd.fau.de](https://wisski.agfd.fau.de) und Subdomains verfügbar ist.

### § 1.3
    

“Du”, “Ihr”, “Nutzer” steht für den Nutzer des WissKI Cloud Systems auf den diese Bedingungen zutreffen.

### § 1.4
    

“Kontaktdaten” eines Person bedeutet dessen Namen, dessen in @fau.de endende E-Mail Adresse (sofern diese existiert), sowie eine zweite, nicht in @fau.de endende, E-Mail Adresse.

  
## 2. Pflichten des Dienstleisters

### § 2.1
    

Der Dienstleister stellt den Nutzern auf Antrag WissKI Instanzen Entgeltfrei zur Verfügung. Die AGFD bestimmt die Form der Anträge und veröffentlicht diese Entscheidung auf ihrer Webseite. Die AGFD ist nicht verpflichtet Anträge zu genehmigen, und darf diese mit oder ohne Angabe von Gründen ablehnen.

### § 2.2

> This might be too detailed. It's not clear if this is needed. 

Zusätzlich berät die AGFD Nutzer unverbindlich bei

-   Konfiguration des Systems und der Auswahl der optionalen Module;
    
-   Modellierung von Daten in CIDOC CRM;
    
-   Planung der Erfassungsmasken, der Link Blocks, und der Nutzung des Pathbuilders;
    
-   Erstellung von Datenmanagement-Plänen für den Antrag;
    
-   Abschätzung der Aufwände der Modellierung, Datenerfassung, Datentransformation und Datenpflege, sowie der dazu benötigten Fähigkeiten der Mitarbeiter;
    
-   Datenerfassung;
    
-   Import/Export Dienste; und
    
-   Entwicklungsdienste von Anwendungsontologien.
    

### § 2.3
    

WissKI Instanzen bestehen aus

-   Einer Drupal Instanz auf Dateisystem Ebene;
    
-   Einer SQL Datenbank;
    
-   Einem Triplestore;
    
-   Einem Webserver und
    
-   Einem SSH Server.
    

Die AGFD behält sich vor die Resourcen für jeden dieser Teile, je nach Verfügbarkeit, zu begrenzen.

### § 2.4
    

Die AGFD hält das System grundsätzlich auf dem aktuellen Stand. Konkret installieren die AGFD Administratoren dazu Sicherheitsupdates für die SQL Datenbank, den Triplestore und dem Webserver. Für Drupal Updates, siehe § 3.10.

### § 2.5
    

Die AGFD erstellt regelmäßige Backups von allen WissKI Instanzen. Auf Antrag kann die WissKI Instanz aus den Backup-Daten wiederhergestellt werden.

### § 2.6
    

Nach Beendigung eines Projekts werden die WissKI-Instanzen entweder archiviert, öffentlich zugänglich erhalten, oder den Nutzern ausgehändigt.

## 3. Pflichten der Nutzer
    

### § 3.1
    

Im Sinne der WissKI Cloud unterscheiden wir zwischen verschiedenen Kategorien von Nutzern:

-   Besucher sind Nutzer die nur die Webseiten des Services besuchen. Besucher haben keine sonderlichen Rechte, und keine User-Accounts.
    
-   WissKI Nutzer sind Nutzer die einen User-Account auf einer der Service Webseiten haben.
    
-   WissKI Eigentümer sind Nutzer die administrativen Zugang zu einem oder mehreren Service Webseiten haben. Die jeweilige Webseite zu dem ein WissKI Eigentümer administrativen Zugang hat wird im folgenden als Projekt bezeichnet.
    

Nutzer können in mehr als einer Kategorie gleichzeitig sein.

### § 3.2

> Commercial usage to be determined by others

Das System ist nur für Forschungszwecke zu nutzen. Eine kommerzielle Nutzung ist unter keinen Umständen gestattet.

### § 3.3
    

WissKI Nutzer verpflichten sich die Copyright- und Datenschutzbestimmungen bezüglich der Veröffentlichung von Inhalte im WissKI zu beachten.

### § 3.4
    

WissKI Nutzer verpflichten sich etwaig erhaltene Zugangsdaten geheim zu halten und nicht mit Dritten zu Teilen. Sofern der Nutzer Zugangsdaten eigenständig ändern kann, verpflichtet sich dieser dessen Stärke weder aktiv, noch passiv, nicht zu verringern.

Aktive Schwächung ist z.B. Wahl eines kurzen Passworts, passive Schwächung ist z.B. Wiederverwendung des Passworts bei einem externen Service.

### § 3.5
    

Wenn dem Nutzer bekannt wird das Dritte Zugang zu seinen Zugangsdaten erhalten haben, verpflichtet sich dieser sofort die AGFD darüber zu informieren, damit diese geändert werden können.

### § 3.6

> This is intentionally formulated to allow for security research
    

Nutzer verpflichten sich eventuelle Sicherheitslücken im System nicht auszunutzen, und keinen unautorisierten Zugang zu Ihnen normalerweise nicht zugänglichen privilegierten Teilen des Systems zu erhalten. Stattdessen sollten solche Sicherheitslücken sofort der AGFD gemeldet werden.

### § 3.7
    

WissKI Eigentümer verpflichten sich der AGFD aktuelle Kontaktdaten mitzuteilen und auf dem Stand zu halten. Wenn ein Projekt einem Lehrstuhl angehört, verpflichten sich die WissKI Eigentümer zusätzlich den Namen des Lehrstuhls und den Namen der jeweiligen Professur anzugeben.

### § 3.8
    

WissKI Eigentümer verpflichten sich für jedes öffentlich zugängliche Project eine "about page" über das Projekt zu erstellen welche das Projekt (Ziele, Resourcen, ...) darstellt und sie auf dem Laufenden zu halten.

### § 3.9
    

WissKI Eigentümer verpflichten sich ihre Projekte mit einem Impressum laut §5 TmG sowie den vorgeschriebenen DSGVO, Cookie und anderen rechtlichen Erklärungen zu versehen und diese auf dem laufenden Stand zu halten.

### § 3.10
    

WissKI Eigentümer verpflichten sich etwaige Sicherheitsupdates für die Drupal und WissKI Instanzen ihrer Projekte, sofern verfügbar, unverzüglich zu installieren. Alternativ können WissKI Eigentümer die AGFD Administratoren damit beauftragen diese zu installieren.

## 4. Verschiedenes
    

### § 4.1
    

Dieses Dokument zusammen mit den Anhängen stellen die gesamten Bedingungen zwischen dem Nutzer und der AGFD dar. Dieses Dokument hat folgende Anhänge:

> We need to write/link this

- Datenschutzbedinungen
    

### § 4.2
    

Verabreden von Nebenabreden bedarf der Schriftform.

### § 4.3
    

Die AGFD behält sich das Recht vor den Service, sowie dessen Bedingungen, mit oder ohne Angabe von Gründen zu ändern oder komplett einzustellen.

### § 4.3
    

Änderungen dieses Dokuments und dessen Anhängen werden, sofern der AGFD zumutbar, dem Nutzer rechtzeitig vor Änderungsdatum mitgeteilt.

### § 4.4
    

Sollten einzelne der Vertragsbestimmungen in diesem Dokument, oder den Anhängen, unwirksam sein oder werden, so wird dadurch die Wirksamkeit der übrigen Bestimmungen nicht berührt.
