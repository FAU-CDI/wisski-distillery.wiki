# Nutzungsbedingungen der FAU WissKI Cloud (Entwurf vom 24. Juli 2020)

Die [AGFD](http://agfd.fau.de) stellt allen Forschenden der FAU auf Antrag Instanzen des [WissKI Systems](http://wiss-ki.eu) zur Verfügung und berät sie bei der Einrichtung und Betrieb der Instanz. 

In den Services der AGFD unterscheiden wir zwischen der 
* **Grundversorgung**: Ein Basis-Service ist für alle Forschenden der FAU kostenfrei
* in der **Projektversorgung** können erweiterte Dienste der AGFD gegen Kostenbeteiligung verhandelt werden. 

## Allgemeine Bedingungen für die FAUWissKICloud Instanzen

* Die WissKI-Instanzen sind in der **Grundversorgung** auf XXX GB im Filesystem, XXX GB in der Datenban, XXX GB im Triplestore begrenzt. 
* Die WissKI-Instanzen werden regelmäßig zentral aktualisiert um Sicherheitsproblemen vorzubeugen,
* Die Daten der Instanzen unterliegen dem FAU Backup, auf Antrag kann die WissKI Instanz aus den Backup-Daten wiederhergestellt werden. 
* Nach Beendigung des Projekts werden die WissKI-Instanzen entweder archiviert, öffentlich zugänglich erhalten, oder den Nutzern als virtual machine ausgehändigt.

## Pflichten der WissKI Nutzer

Die Pflichten der FAUWisskiCloud Nutzer richten sich nach ihren Berechtigungen im System. Wir unterscheiden Nutzer, WissKI-Admins (diese haben die Administratorenrolle in WissKI), und Shell-Admins (diese haben zusätzlich Zugriff auf die root shell der darunterliegenden Maschine).  

#### Alle Nutzer Nutzer einer WissKI-Instanz verpflichten sich: 
* die WissKI-Instanz lediglich zu Forschungszwecken zu nutzen,
* die Copyright- und Datenschutzbestimmungen bezüglich der Veröffentlichung der Inhalte im WissKI zu beachten. 

#### Die WissKI-Admins verpflichten sich zusätzlich
* die  WissKI-Instanz mit einem Impressum sowie den vorgeschriebenen GDPR-Erklärungen zu versehen und diese auf den Laufenden Stand zu halten.

#### Die Shell-Admins verpflichten sich zusätzlich 
* nicht zu versuchen, die vergebenen Berechtigungen nicht zu eskalieren oder der vorgesehenen sandbox zu entkommen. 
* alle Sicherheitslücken unverzüglich den Systemadminstratoren der FAUWissKICloud zu melden,

## Allgeneine Bedingungen zur WissKI Beratung

Die AGFD berät WissKI-Admins bei der 
* Konfiguration des Systems und der Auswahl der optionalen Module,
* Modellierung der Daten in CIDOC CRM
* Planung der Erfassungsmasken, der Linkblocks, und der Nutzung des Pathbuilders.  

Die AGFD berät Antragsteller bei der 
* Abschätzung der Aufwände der Modellierung, Datenerfassung, Datentransformation und Datenpflege, sowie der dazu benötigten Fähigkeiten 
* Rekrutierung von Hilfskräften mit WissKI-Erfahrung 

In der **Grundversorgung** übernimmt die AGFD keinerlei 
* Datenerfassung, 
* Import/Export Dienste,
* Entwicklungsdienste von Anwendungsontologien. 