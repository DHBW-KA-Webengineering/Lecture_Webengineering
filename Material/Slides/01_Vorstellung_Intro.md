---
title: "Webengineering I - Einführung"
topic: "Webengineering_1_1_1"
author: "Lukas Panni & Silas Schnurr"
theme: "metropolis"
fonttheme: "structurebold"
fontsize: 12pt
urlcolor: BrickRed
linkcolor: BrickRed
aspectratio: 169
lang: de-DE
numbersections: true
plantuml-format: svg
toc: true
section-titles: true
...

# Organisatorisches

## Heute

- Organisatorisches
  - Vorstellung
  - Ablauf
  - Material
  - Prüfungsleistungen
- Vorlesungsinhalt & Lernziele
- Einführung Webengineering
- Grundlagen Git
- Grundlagen Webdesign

## Vorstellung

### Dozent Semester 1: Silas Schnurr

- Per Du
- E-Mail-Adresse: schnurr.silas@edu.dhbw-karlsruhe.de

- Seit Dezember 2025 IT-Berater/Lead Developer bei PTA IT-Beratung
- 2015 - 2025 bei PeakAvenue in Bühl
  - 2023 - 2025: Softwarearchitekt & Teamleiter Softwareentwicklung
  - 2021 - 2023: _M.Sc._ Informatik - HKA
  - 2018 - 2021: _B.Sc._ Informatik - DHBW Karlsruhe
  - 2015 - 2018: Ausbildung Fachinformatiker Anwendungsentwicklung

## Ablauf

- Vorlesung: 66 Vorlesungseinheiten (VE)
  - Dieses Semester: 8 Termine, insgesamt 33 VE
  - Rest (33 VE) im nächsten Semester bei Lukas Panni

- Vorlesung mit Programmieraufgaben
  - Keine Vorkenntnisse erforderlich
  - Tools: Texteditor, Browser, Terminal, Git, (evtl. Container-Tools wie Docker)
    - Empfehlung: [VSCode](https://code.visualstudio.com/) / [WebStorm](https://www.jetbrains.com/de-de/webstorm/) (kostenlos für Studenten), Firefox, Docker-Desktop
  - Hausaufgaben

## Material

- Vorlesungsfolien \rightarrow{} Slides
- Vorlesungsnotizen (gemeinsam Erarbeitetes) \rightarrow{} Notes
- Sonstiges (Anleitungen, Zusatzmaterial) \rightarrow{} Extra

\rightarrow{} alles auf GitHub [(DHBW-KA-Webengineering/Lecture_Webengineering_2027)](https://github.com/DHBW-KA-Webengineering/Lecture_Webengineering)

\rightarrow{} separates Repo für Code [(DHBW-KA-Webengineering/Lecture_Code)](https://github.com/DHBW-KA-Webengineering/Lecture_Code)

## Prüfungsleistungen

### Projektarbeit:

- Entwicklung einer (kleinen) Webanwendung mit hier gelernten Technologien
- Gruppenarbeit verpflichtend (4 - 7 Studierende)
- Bewertung mit Vorlesung Projektmanagement (Hr. Göller)
- Note Projektmanagement: Projektmanagement, mehr dazu von Hr. Göller

### Klausur:

- Klausur (60 min) am Ende von Semester 2 über die Themen **beider** Semester
  - Circa 10% theoretische Fragen
  - Circa 30% Transfer zu den theoretischen Fragen
  - Circa 30% Fragen zur gesamten Vorlesung
  - Circa 30% Transfer zur gesamten Vorlesung

## Prüfungsleistungen: Note Webengineering:

- Kombinierte Prüfung:
  - 50 % Projekt (Details siehe Notes/Bewertung_Projektarbeit)
  - 50 % Klausur (60 min)

## Projektarbeit - Themenauswahl

- TODO-App
- Zeiterfassung ("Stechuhr")
- Karteikarten-Anwendung ("Anki")
- Weitere Vorschläge heute möglich
- Vorlage für euer Repository: [Template_Vue](https://github.com/DHBW-KA-Webengineering/Template_Vue)

\rightarrow{} siehe [Projekt Themen](https://github.com/DHBW-KA-Webengineering/Lecture_Webengineering/blob/HEAD/Material/Notes/Projekt_Themen.md)

## Projektarbeit - Zwischenabgaben

- Zwei Zwischenabgaben in diesem Semester, jeweils mit Präsentation und Fachgespräch
  - Präsentation: ca. 10 Minuten pro Gruppe
  - Inhalte je Thema: siehe Notes/Projekt_Themen
- **Jede Zwischenabgabe ist eine Prüfungsleistung!**
  - Präsentation planen, sinnvoll vorbereiten und vorher proben
  - Zeitrahmen einhalten, Demo und Technik vorab testen
  - Gezeigte Folien in Moodle abgeben
  - Ein fehlender Zwischenstand kann nicht nachgeholt werden
- Die Zwischenabgaben fließen in die Projektnote ein

\rightarrow{} Details siehe Notes/Bewertung_Projektarbeit

## Projektarbeit - Einsatz von KI

- KI-Werkzeuge dürft ihr im Projekt ohne Einschränkung nutzen
- **Bewertet wird, was ihr erklären und begründen könnt**
  - Fachgespräch nach jeder Präsentation: Was? Wie? Warum so?
  - Egal, ob selbst geschrieben oder von der KI erzeugt
  - Es funktioniert, aber ihr könnt es nicht erklären \rightarrow{} 5,0
- Wie beim Taschenrechner: Die Grundlagen müsst ihr selbst können
  - Wer nur delegiert, versteht messbar weniger (Shen & Tamkin, 2026)
  - Wer nachfragt und sich Dinge erklären lässt, lernt dabei
- In der Klausur gibt es keine KI

\rightarrow{} Details siehe Notes/Bewertung_Projektarbeit

## Vorstellung Studis

- Gruppen für Projekt bilden und Gruppenname festlegen

- Vorstellung
  - Name und Firma
  - Welche Projektgruppe
  - Vorkenntnisse: Programmiersprachen, Webengineering, Tools: git, docker, VSCode, ...
  - Erwartungen & Wünsche

# Vorlesungsinhalt & Lernziele

## Ziele der Vorlesung

- Was ist eine "Webanwendung" und wie funktioniert sie?
- Grundlegende Architektur von Webanwendungen
- Erstellen einfacher Webanwendungen
- Grundlagen Webdesign & Mobile Webdesign

## Vorlesungsinhalte Semester 1

1. Einführung & Webdesign _(4 VE)_
2. HTTP & REST _(4 VE)_
3. HTML & CSS _(4 VE)_
4. **Zwischenabgabe 1** & JavaScript _(5 VE)_
5. JavaScript & TypeScript _(4 VE)_
6. Framework: Vue _(4 VE)_

- _3 Wochen Zeit für die Arbeit am Projekt_

7. Webarchitekturen & Fragen / Feedback zum Projekt _(5 VE)_

- _2 Wochen Zeit für die Arbeit am Projekt_

8. **Zwischenabgabe 2** & Semesterabschluss _(3 VE)_

# Einführung Webengineering

## Definition: Wortherkunft

**Webengineering**, das (Substantiv, Neutrum)

- Kofferwort aus _Web_ und _Engineering_ (engl. „Ingenieurwissenschaften“)

**Web**, das (Substantiv, Neutrum)

- Kurzform für _World Wide Web_ (engl. „weltweites Netz“)
- System verknüpfter Dokumente und Anwendungen, abrufbar über das Internet
- Ein Dienst im Internet (wie z.B. E-Mail) \rightarrow{} nicht das Internet selbst!

**Ingenieurwissenschaft**, die (Substantiv, feminin)

- Wendet wissenschaftliche Erkenntnisse systematisch an, um technische Systeme zu planen, zu bauen und zu betreiben

## Definition: Webengineering

> **Webengineering** ist die Anwendung systematischer und quantifizierbarer Ansätze (Konzepte, Methoden, Techniken, Werkzeuge), um qualitativ hochwertige Webanwendungen kosteneffektiv zu entwickeln, zu betreiben und zu warten.
>
> -- sinngemäß nach Kappel et al., _Web Engineering_ (2003)

- **Systematisch**: planvoll und nachvollziehbar statt „einfach drauflos“
- **Ganzer Lebenszyklus**: von den Anforderungen bis zu Betrieb und Wartung

\rightarrow{} Genau das übt ihr in der Projektarbeit

**Aber:** Was genau ist eigentlich eine „Webanwendung“?

## Webanwendungen (1)

![](./media/Example_Webapplications.png){width=70%}

## Webanwendungen (2)

> Eine **Webanwendung** (auch Online-Anwendung, Webapplikation oder kurz Web-App) ist ein Anwendungsprogramm nach dem **Client-Server-Modell**. Anders als klassische Desktopanwendungen werden Webanwendungen **nicht lokal** auf dem Rechner des Benutzers installiert. Die Datenverarbeitung findet **teilweise auf einem entfernten Webserver** statt. Die Ergebnisse der Datenverarbeitung werden an den lokalen Client-Rechner des Benutzers übertragen (Thin Client). Genutzt wird eine Webanwendung dabei zumeist über einen **Webbrowser**. Diese kommuniziert mit dem Webserver meist über das **HTTP**.
>
> -- [Wikipedia](https://de.wikipedia.org/wiki/Webanwendung)

\rightarrow{} zu komplex!

## Webanwendungen (3)

> Eine **Webanwendung** ist ein Programm, das über einen **Webbrowser** aufgerufen wird und teilweise auf einem **Server** ausgeführt wird.

- Auch nicht unbedingt korrekt
  - Progressive Web Apps (PWAs) können auch teilweise offline (ohne Server) ausgeführt werden
  - z.B. Electron-Anwendungen sind unabhängig von Browser und Server \rightarrow{} integrierte Browser-Engine

## Webanwendungen (4)

> Eine **Webanwendung** ist eine Anwendung, die Web-Technologien (_HTML_, _CSS_, _JavaScript_) verwendet

- Einfache und kurze, aber zyklische Definition
- HTML + CSS werden teilweise auch außerhalb von Webanwendungen benutzt
- JavaScript wird heute praktisch überall benutzt!

\rightarrow{} es gibt keine klare Definition! Das ist aber auch garnicht notwendig.

## Live-Demo: Webanwendungen

- Was passiert beim Abruf einer Webseite? z.B. "lukaspanni.de"
  - Auflösung des Namens zu einer IP-Adresse über DNS \rightarrow{} 37.120.173.24
  - HTTP-Anfrage an diese IP-Adresse an Port 80 (Standard für HTTP)
  - Antwort: 301 Moved Permanently; Location: https://lukaspanni.de/
  - HTTPS-Anfrage an gleiche IP-Adresse an Port 443 (Standard für HTTPS)
  - Antwort: 200 OK, HTML-Code, CSS-Code

- Was passiert bei komplexeren Websites?
- Gibt es noch weitere "Haltestellen" bei einem Webseitenaufruf?

# Git Grundlagen

## Was ist Git?

- _Dezentrales_ Versionsverwaltungssystem
  - Ermöglicht die einfache Nachverfolgung von Änderungen an Dateien
- Heute der De-facto-Standard in der Softwareentwicklung
- **Dezentral**: Jede Person, die an einem Projekt arbeitet, hat eine eigene Kopie des Projekts und aller Änderungen lokal auf ihrem Rechner
  - \rightarrow{} Arbeiten ist auch offline möglich

## Wozu brauche ich Git?

- Besonders sinnvoll, wenn im **Team** gearbeitet wird
  - Änderungen einzelner Personen sind nachverfolgbar
  - Parallele Änderungen an einem Projekt können einfach zusammengeführt werden
- Auch für **Einzelpersonen** sinnvoll
  - Änderungen an einem Projekt nachvollziehen
  - Bei Bedarf zu einem früheren Stand zurückkehren

## Wie kann ich Git nutzen?

- **Kommandozeile**: empfohlen, um alle Funktionen nutzen zu können
- **Grafische Oberflächen** sowie Plugins für Editoren und IDEs
  - Stellen wichtige Funktionen von Git einfach zugänglich bereit

## Wichtige Begriffe

- Repository: Projekt/Ordner, der mit Git verwaltet wird.
  - Remote: Repository auf einem zentralen Server, zum Beispiel GitHub oder GitLab
  - Local: Lokales Repository auf dem eigenen Rechner, häufig ein Klon eines Remote-Repositories
- Commit: Änderung an einem Repository, kann eine oder mehrere Dateien betreffen
- Push: Hochladen von Änderungen zu einem Remote-Repository
- Pull: Herunterladen und Integrieren von Änderungen von einem Remote-Repository in ein lokales Repository
- Branch: "Zweig" eines Projekts, erlaubt parallele Entwicklung von verschiedenen Features ohne Konflikte zu erzeugen. Alle Commits auf einem Branch sind zunächst nur auf diesem Branch, andere Branches werden davon nicht beeinflusst

## Erste Schritte: Installation

- **Linux**: bei vielen Distributionen bereits vorinstalliert, ansonsten über den jeweiligen Paketmanager verfügbar
- **macOS**: wird über die Xcode Command Line Tools automatisch installiert, wenn das erste Mal `git` in der Kommandozeile ausgeführt wird
  - Für die neuste Version ist eventuell eine Installation über die Webseite besser
- **Windows**: Download von der [Git-Website](https://git-scm.com/downloads)

## Erste Schritte: Grundkonfiguration

- Vor der ersten Arbeit mit Git sollten einige grundlegende Einstellungen vorgenommen werden
- Name und E-Mail-Adresse für die Zuordnung zu einem Commit:

```bash
git config --global user.name "XXXX YYYY"
git config --global user.email "XXXX.YYYY@ZZZZ.AA"
```

- Nur Windows: beugt Problemen mit Zeilenumbrüchen bei der Zusammenarbeit mit Nutzern anderer Betriebssysteme vor:

```bash
git config --global core.autocrlf true
```

## Erste Schritte: Repository anlegen

- `git init`: erzeugt ein neues Repository
  - Legt im aktuellen Ordner einen neuen Ordner `.git` an, der alle Informationen über das Repository enthält
  - Ansonsten ist das Repository zunächst leer
- `git clone <url>`: klont ein bestehendes Remote-Repository
  - Standardmäßig wird die gesamte Historie heruntergeladen

## Erste Schritte: Änderungen nachverfolgen (1)

- `git status`: fragt den aktuellen Status des Repositories ab
  - Welche Dateien wurden geändert, sind neu hinzugekommen oder wurden gelöscht?
  - Welche Dateien werden aktuell nicht nachverfolgt?
- `git add <file>`: merkt Änderungen für den Commit vor ("staged")
  - Muss explizit geschehen!
  - `git add -A` für alle Dateien

## Erste Schritte: Änderungen nachverfolgen (2)

- `git commit`: erzeugt einen Commit, der alle vorgemerkten Änderungen enthält
- Ein Commit hat immer auch eine **Commit-Message**
  - Sollte beschreiben, welche Änderungen vorgenommen wurden
  - Direkt angeben mit `git commit -m "Message"`
  - Ansonsten wird der Standard-Editor geöffnet

```bash
git status
git add index.html
git commit -m "Startseite hinzugefügt"
```

## Erste Schritte: Änderungen hochladen

- `git push <name> <branch>`: lädt Änderungen zu einem Remote-Repository hoch
- Voraussetzung: Ein Remote-Repository ist konfiguriert
  - Automatisch beim Klonen, ansonsten mit `git remote add <name> <url>`
- Der Standardname eines Remote-Repositories ist `origin` und kann weggelassen werden
- Auch der Branch kann häufig weggelassen werden
  - Standardmäßig wird der aktuelle Branch und dessen konfigurierter Remote-Branch verwendet

## Erste Schritte: Änderungen herunterladen

- `git pull <name> <branch>`: lädt Änderungen von einem Remote-Repository herunter und integriert sie in das lokale Repository
  - Name und Branch können auch hier meist weggelassen werden
- **Achtung**: Ohne weitere Konfiguration nutzt Git die Standard-Strategie `merge`
  - Dabei werden Merge-Commits mit zwei Eltern-Commits erzeugt
- Für eine lineare Historie kann stattdessen `rebase` verwendet werden
  - Allgemein über die Konfiguration oder einmalig mit `git pull --rebase`

## Weitere Informationen

- [Git-Website](https://git-scm.com/)
- [Git-Book](https://git-scm.com/book/en/v2): kostenloses E-Book mit ausführlichen Anleitungen und Hintergrundinformationen
- [Atlassian Git-Tutorial](https://www.atlassian.com/git/tutorials): gute Tutorials zu verschiedenen Themen rund um Git
  - Empfehlenswert auch die Tutorials zu [Git-Branching und Git-Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)

## Git vs. GitHub

|                  | **Git**                            | **GitHub**                               |
| ---------------- | ---------------------------------- | ---------------------------------------- |
| **Was?**         | Werkzeug zur Versionsverwaltung    | Online-Plattform für Git-Repositories    |
| **Wo?**          | Lokal auf dem eigenen Rechner      | Im Internet (Remote-Repository)          |
| **Wozu?**        | Änderungen nachverfolgen, Branches | Zusammenarbeit, Issues, Actions, Pages   |
| **Account?**     | Nicht nötig                        | Nötig, um etwas hochzuladen              |
| **Alternativen** | Mercurial, Subversion              | GitLab, Bitbucket, Codeberg              |

\rightarrow{} Git funktioniert ohne GitHub, GitHub aber nicht ohne Git

## Exkurs: GitHub

- Kostenlose Verwaltung von Remote-Repositories und viele Funktionen zur Zusammenarbeit
- [GitHub Education](https://education.github.com/): Zugriff auf viele normalerweise kostenpflichtige Funktionen für Studierende
- In dieser Vorlesung:
  - Alle Vorlesungsmaterialien werden auf GitHub bereitgestellt
  - Zugriff ist auch ohne Account möglich, mit Account können Updates leichter nachverfolgt werden (Repository beobachten oder mit Stern markieren)
  - Issues und Discussions, um Fragen zu stellen oder Fehler zu korrigieren
  - Projektarbeiten können direkt über GitHub abgegeben werden
- Trotzdem ist ein Account **keine Pflicht**!

## GitHub Education und Copilot beantragen

Studierende erhalten über GitHub Education kostenlos **GitHub Copilot** (Plan "Copilot Student"):

1. GitHub-Account anlegen
2. Unter [github.com/settings/education/benefits](https://github.com/settings/education/benefits) die Verifizierung beantragen (Nachweis: DHBW-E-Mail-Adresse oder Immatrikulationsbescheinigung)
3. Nach der Bestätigung dort "Copilot Student" aktivieren
4. In VS Code mit dem GitHub-Account anmelden

- **Heute beantragen**: Die Freischaltung kann mehrere Tage dauern
- Erscheinen nur kostenpflichtige Optionen: nichts kaufen, sondern abwarten
- Freiwillig: Ihr entscheidet selbst, ob und welches KI-Werkzeug ihr nutzt
