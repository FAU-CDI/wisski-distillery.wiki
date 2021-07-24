# Die FAU WissKI Cloud

## Motivation

[WissKI](https://Wiss-KI.eu) ist eine virtuelle Forschungsumgebung (VRE) die ein objektzentriertes digitalisierung des kulturellen Erbes unterstützt. Sie wird an der Philosophischen Fakultät der FAU stark genutzt. Allerdings ist die Installation und Wartung einer WissKI-Instanz nichttrivial und aufwändig. Daher liegt die Idee nahe, Hosting und Wartung in einem zentralen Dienst zu zentralisieren und so die Forschenden zu entlasten. 

## Allgemeines

Die [Friedrich Alexander Universität Erlangen-Nürnberg](http://FAU.de) stellt allen Forschenden der FAU auf Antrag Instanzen des [WissKI Systems](http://wiss-ki.eu) zur Verfügung und berät sie bei der Einrichtung und Betrieb der Instanz. Alle existierenden WissKIs im FAU-Umfeld sollen auf die FAU WissKI Cloud migriert werden.

Dieser Service ([Nutzungsprinzipien](Nutzungsprinzipien)) wird organisiert von der *Competence Unit Research Data and Information* ([CDI](http://cdi.fau.de)) und basiert auf dem [WissKI Distillery System](https://gitlab.cs.fau.de/AGFD/wisski-distillery/) (automatisierung von Hosting und Wartung). 

## FAQ (Fragen/Antworten)
Für alle anderen Fragen bieten wir eine [FAQ](FAQ) an. Ausserdem gibt der [Issue-Tracker des CDI WissKI-Labs](https://gitlab.cs.fau.de/AGFD/wisski/issues) Aufschluss über die geplanten Arbeiten.  

## Stand der FAU WissKI Cloud 
Die **FAU WissKI Cloud** läuft im Testbetrieb unter https://wisski.agfd.fau.de. Es laufen erste WissKIs im Aktivbetrieb und die Migration alter WissKIs ist im vollen Gange. Einige wichtige Funktionalitäten wie GDPR-compliance werden noch nicht zentral unterstützt. 

Wir entwickeln im Moment Prozesse zum Anlegen neuer WissKI Instanzen. Archivierung, ein WissKI Informationssystem, Integration mit [CRIS](https://cris.fau.de), etc. kommen später. 

## Zeitplan (vorläufig)
* FAU WissKI Cloud 1.0 läuft seit dem 1. Oktober 2020 (Issues: [Distillery](https://gitlab.cs.fau.de/AGFD/wisski-distillery/-/milestones/2), [Cloud](https://gitlab.cs.fau.de/AGFD/wisski/-/milestones/2))
* Migration alter WissKIs auf die FAU WissKI Cloud zum 31. Dezember 2021 ([Planung](https://gitlab.cs.fau.de/AGFD/wisski/-/milestones/3))
* Ab 1. 9. 2021 bietet die CDI wieder WissKI-Beratung (Modellierung, Erweiterungen, ...) an. 

## Wie komme ich zu einer WissKI Instanz?

Kontaktieren Sie die CDI WissKI-Gruppe unter <agfd-wisski@lists.fau.de>, Sie werden gebeten, ein Formular mit Meta-Daten für die WisKI Instanz auszufüllen, und wir machen ein schlüsselfertiges WissKI für Sie. Wir können auch einen Namen für Sie reservieren. 

## Liste der FAU WissKIs

Die FAUWissKICloud hosted die folgenden öffentlichen WissKI Instanzen (die meisten sind noch vorläufig)
* [Behaim](https://behaim.wisski.agfd.fau.de)
* [EDEN](https://eden.wisski.agfd.fau.de)
* [Mappae](https://mappae.wisski.agfd.fau.de)
* [Sternkarten](https://sternkarten.wisski.agfd.fau.de)
* [Kirmes](https://kirmes.wisski.agfd.fau.de) (an educational instance for the [IWGS-II](https://kwarc.info/courses/iwgs2/) course)