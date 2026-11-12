Madek ist eine Software zum Verwalten, Teilen und Archivieren von Medien. Es bildet eine Schnittmenge aus institutionellem Repositorium, Medienplattform, Digital Asset Management und Langzeitarchiv.

Mit Madek betrieben werden unter anderem das [Projektarchiv der HfG](https://madek.hfg-karlsruhe.de/) sowie das [Medienarchiv der ZHdK](https://zhdk.medienarchiv.ch).

Die Entwicklung und langfristige Betreuung des Open-Source-Projekts findet an der Zürcher Hochschule der Künste (ZHdK) statt, außerdem ist die Hochschule für Gestaltung Karlsruhe (HfG) aktiv an der Entwicklung beteiligt.

Die HfG Karlsruhe entwickelt zudem eigenständige Frontend-Anwendungen für Madek: das Präsentations-Modul [Schaufenster](https://github.com/orc-hfg/resources/wiki/Madek-Schaufenster) und das Input-Modul [Project Uploader](https://github.com/orc-hfg/resources/wiki/Madek-Project-Uploader).

Dokumentation:  
[Benutzerhandbuch der HfG](https://handbuch.hfg-karlsruhe.de/de-informal/madek)  
[Benutzerhandbuch der ZHdK](https://wiki.zhdk.ch/medienarchiv)  
[Technische Dokumentation (wird zurzeit aktualisiert)](https://github.com/Madek/madek-documentation/tree/master/source)  

Die Software ist unter GPL-3.0 lizensiert, das [Repository](https://github.com/Madek/Madek) ist auf GitHub veröffentlicht. Aktuell (Stand Januar 2026) liegt Madek in Version 4 vor. Zur Vorgänger-Version 3 existiert eine inzwischen [teilweise veraltete technische Dokumentation](https://madek.readthedocs.io).

Madek basiert auf einer relationalen PostgreSQL-Datenbank, einem File System Storage, einer Frontend-Webapp (Ruby on Rails mit React), einer API (Clojure) und einer Admin-WebApp (Ruby on Rails).

&nbsp;

## Grundkonzepte

### Medieneinträge

Madek ist medien-basiert, das heißt, die kleinste Einheit (Record) ist immer ein digitales Medium mit Metadaten und Zugriffsberechtigungen. Ein solcher Record heißt "Medieneintrag".

> Medieneintrag = Datei + Metadaten + Berechtigungen

Grundsätzlich können alle Dateiformate in Madek abgelegt, verwaltet und archiviert werden, jedoch ist die Arbeit für die gängigen Medienformate Bild, Video, Audio, PDF optimiert. Für diese werden Previews bereitgestellt, für Bilder und Videos werden zusätzlich automatisch Derivate in unterschiedlichen Größen und Auflösungen angefertigt.

Die Hierarchie der Daten in Madek ist flach. Von der Datenarchitektur her gesehen liegen sämtliche Medieneinträge "auf einer Ebene" und können anhand von Metadaten strukturiert und gruppiert werden. Eine weitere Möglichkeit, Medieneinträge zu strukturieren und hierarchisch zu gliedern, bieten Sets.

&nbsp;

### Sets

Bei der praktischen Arbeit (an einer Kunsthochschule oder einem Archiv) hat man es meistens mit Projekten oder Arbeiten zutun, die aus mehreren Medien bestehen. In diesem Fall müssen einzelne Medieneinträge zusammengefasst oder strukturiert werden. Dazu dienen "Sets".

Sets ähneln Ordnern/Foldern auf dem Computer – mit einem wichtigen Unterschied!

Ein Beispiel: Wir haben zehn Fotografien einer Veranstaltung hochgeladen. Diese zehn Medieneinträge fassen wir nun in einem Set namens "Vortrag" zusammen. Wenn wir jetzt auf das Set "Vortrag" klicken, sehen wir diese zehn Fotos (nicht mehr und nicht weniger) wie in einem Ordner auf dem Computer.

Aber: Den wichtigen Unterschied sehen wir nicht: Die zehn Fotos wurden __nicht__ in das Set "Vortrag" __verschoben oder kopiert__. Stattdessen bildet das Set "Vortrag" eine __Verknüpfung__ zwischen den zehn Fotos. Oder anders gesagt: Das Set bildet eine __Menge__ von Medieneinträgen.

Es ist quasi umgekehrt wie auf dem Computer: Auf dem Computer verändern die Dateien ihren "Ort", und jede Datei kann nur an einem einzigen Ort sein (ansonsten wird sie kopiert). In Madek bleiben die Medieneinträge dagegen immer am selben "Ort", können aber Bestandteil von Mengen (aka Sets) werden – auch von mehreren Mengen gleichzeitig. Oder noch einmal anders gesagt: Auf dem Computer "bewegen" sich Dateien, in Madek bilden sich Kreise um die "ruhenden" Medieneinträge. Daraus folgt in Madek eine grundsätzlich andere Logik, nämlich eine Mengenlogik.

> Ein Set ist eine relationale Gruppierung, keine Containerstruktur.

Mit Sets können hierarchische Beziehungen zwischen Medieneinträge und anderen Sets realisiert werden. Konkret zu sehen ist das beispielsweise im [Abschlussarbeiten-Archiv der HfG Karlsruhe](https://madek.hfg-karlsruhe.de/sets/abschlussarbeiten-archiv). Das Set "Abschlussarbeiten-Archiv" enthält viele einzelne Projekte, die selbst wiederum aus mindestens einem Projekt-Set bestehen, welches Medieneinträge oder auch weitere Sets enthält. Viele dieser Projekte (aka Projekt-Sets) sind zugleich mit anderen Sets verknüpft. Und das ist dann auch die Stärke dieser Daten-Architektur: Sämtliche Einträge und Sets können beliebig oft und tief verknüpft und geteilt werden, ohne dass Daten dupliziert werden müssten.

#### Metadaten in Sets

Sets sind viel mehr als bloße Mengen oder leere Verknüpfungen: sie enthalten Metadaten. Wie Medieneinträge werden auch Sets mit Metadaten angereichert und können Informationen über ein Projekt, die Autoren, Mitwirkende, Entstehungszeitraum usw. enthalten.

Schematisch lassen sich zwei Arten gegenüberstellen, mit Sets zu arbeiten:

1. als bloß strukturierende Sets,
2. als informierte Sets, die einen Datensatz beschreiben (quasi als Record).

Diese Gegenüberstellung ist insofern schematisch zu nennen, da die Abgrenzung unscharf ist: Strukturierende Sets, die hauptsächlich dazu verwendet werden, eine bestimmte Ordnung herzustellen, enthalten natürlich auch ein Mindestmaß an Metadaten (Titel, ggf. Beschreibung) und sind von daher auch "informiert". Auf der anderen Seite dienen informierte Sets, die einen Datensatz darstellen, ebenfalls dazu, Inhalte zu strukturieren oder zu ordnen.

#### Exkurs: Projekt-Sets

In unserer täglichen Arbeit an der Hochschule für Gestaltung Karlsruhe haben wir es fast ausschließlich mit Projekten zu tun. Ein Projekt ist ein Datensatz, der aus projektbezogenen Metadaten (Titel, Beschreibung, Ort, beteiligte Personen usw.) sowie mehreren Medieneinträgen (Fotos, Videos usw.) besteht. Diese Struktur lässt sich gut mit Sets abbilden, und die Benutzeroberfläche von Madek gibt für die Verarbeitung auch ausreichend Werkzeuge an die Hand.

Trotzdem kommt es bei Usern und Mitarbeitern immer wieder zu Irritationen, die sich darauf zurückführen lassen, dass Madek eigentlich auf einer medien-basierten Architektur aufbaut (siehe oben &rarr; _Medieneinträge_). Die (unbewusste) Erwartung ist meist die, dass ein "Projekt" eine abgeschlossene inhaltliche Einheit ist. Das Projekt-Set wird dabei als Container aufgefasst, dessen Bestandteile einmalig "darin liegen", und das zudem hierarchisch organisiert ist. De facto ist das Projekt-Set aber ein Set wie jedes andere auch und damit eine relationale Gruppierung (eine Menge). Seine Bestandteile sind lediglich mit ihm verknüpft – und können durchaus gleichzeitig mit weiteren Sets verknüpft sein.

Irritationen bei Usern und Mitarbeitern sind unschön, lassen sich aber mit Informationen, Dokumentation und Anleitungen begegnen. Dagegen hat sich bei der Konzeption des Frontend-Moduls "Project Uploader" gezeigt, dass unter bestimmten Bedingungen die technische Notwendigkeit besteht, solche Projekt-Sets eindeutig und maschinenlesbar zu markieren und von anderen Sets zu unterscheiden. Mehr dazu unter [resources/Projektarchiv/Einstiegspunkte](https://github.com/orc-hfg/resources/tree/2bbe6a28a961020111e6525476bf4a4a719f07d0/Projektarchiv/Einstiegspunkte).

&nbsp;

### Berechtigungen

Für alle Medieneinträge und Sets können – und müssen – Berechtigungen vergeben werden. Beim Erstellen neuer Einträge geschieht das automatisch (private, siehe unten).

Das Berechtigungs-System ist in aufeinander aufbauenden Stufen organisiert:

__Medieneinträge__
1. Betrachten
2. Original exportieren & in PDF blättern
3. Metadaten editieren
4. Zugriffsberechtigungen ändern

__Sets__
1. Betrachten
2. Metadaten editieren & Inhalte hinzufügen
3. Zugriffsberechtigungen ändern

Jede Stufe schließt die vorige ein. Wer also beispielsweise bei einem Medieneintrag die Metadaten editieren darf (3), darf automatisch auch das Original exportieren & in PDF blättern (2) sowie betrachten (1). Nicht erlaubt ist jedoch, die Zugriffsberechtigungen zu ändern (4).

Berechtigungen können wahlweise für Einzelpersonen, Arbeitsgruppen, Verantwortungsgruppen oder die Öffentlichkeit vergeben werden.

#### Verantwortlichkeit

Das Berechtigungs-System ist seinerseits abhängig von der Verantwortlichkeit. Nur, wer die Verantwortlichkeit über einen Medieneintrag oder ein Set innehat, darf die Berechtigungen ändern (es sei denn, er oder sie ist _berechtigt_, die Zugriffsberechtigungen zu ändern).

Die verantwortliche Person (oder Verantwortungs-Gruppe) verfügt über alle Berechtigungen.

Die __Standardeinstellung__ beim neu Anlegen eines Medieneintrags oder Sets ist folgende:
- Verantwortlich ist diejenige Person, die den Medieneintrag oder das Set erstellt hat.
- Die Sichtbarkeit ist _private_, das heißt ausschließlich für die verantwortliche Person.
- Keine weiteren Berechtigungen sind vergeben.

Die Verantwortung für Medieneinträge und Sets kann übertragen werden.

&nbsp;

### Metadaten

Digitale Medien wären ohne Angaben zu ihrem Inhalt, Kontext, Format usw. "blind". Durch Metadaten, die die Daten beschreiben, werden sie zu Informationen. Metadaten sind die Grundlage, um Medien zu recherchieren und weiter zu nutzen.

Madek erkennt __technische Metadaten__ aus Mediendateien automatisch, liest sie aus und speichert sie mit dem Medieneintrag. Solche können zum Beispiel sein: Filename, FileSize, FileModifyDate, FileType, MIMEType und viele andere.

Für __redaktionelle Metadaten__ bietet Madek ein komplexes System aus Vokabularen, Kontexten und MetaKeys (Felder mit verschiedenen Typen), das von Administratoren verwaltet wird.

In Madek werden sowohl Medieneinträge als auch Sets mit Metadaten angereichert (siehe oben &rarr; _Sets_).

#### Metakeys (Felder)

- `type: text`
   - Freitext-Eingabe
   - einzeiliges Textfeld (z.B."Titel")
   - Textarea (z.B. "Beschreibung")
- `type: textdate`
- `type: keywords`
   - Darstellung als Tag-Wolke oder Checkbox-Liste
   - Geschlossene Listen: kontrolliertes Vokabular, User können aus einer bestehenden Liste auswählen, diese aber nicht selbstständig erweitern.
   - Offene Listen: unkontrolliertes Vokabular, User können die Liste selbstständig erweitern, indem sie neue Keywords eintippen.
- `type: people`
   - Personen
   - Optional mit Rollen erweiterbar: `type: roles`

Felder vom Typ "keywords" werden häufig verwendet – überall dort, wo bestimmte Optionen zur Auswahl vorhanden sein sollen. Beispiele: Schlagworte, Kategorie, Studiengang, Semester, Lizenz, Land, ISO-Sprachcode, usw.

#### Berechtigungen und Metadaten

Metadaten unterliegen prinzipiell dem Berechtigungs-System. Administratoren können auf Ebene der Vokabulare Berechtigungen vergeben und auf diese Weise bestimmte Metadaten-Felder nur für bestimmte User oder Gruppen zugänglich machen.

&nbsp;

## API

Madek speichert und verwaltet digitale Medien, Sets (Collections) und zugehörige Metadaten. Die **Madek API v2** ist die offizielle Schnittstelle, über die Anwendungen – etwa Schaufenster, Downloader oder eigene Tools – mit Madek sprechen, ohne die Weboberfläche zu nutzen.

Typische Aufgaben: Sets und deren Hierarchie auslesen, Medieneinträge mit Titel und weiteren Metadaten abrufen, Vorschaubilder anzeigen oder Dateien herunterladen. Was sichtbar ist, hängt von den **Berechtigungen** ab: Manche Inhalte sind öffentlich, andere nur mit Anmeldung oder speziellem API-Token zugänglich.

Die API folgt einem ressourcenorientierten REST-Modell unter der Basis-URL `{MADEK_BASE}/api-v2`. Zentrale Ressourcen sind u. a. **Collections** (Sets), **Media-Entries** (Medieneinträge), **Meta-Daten**, **Previews** und **Media-Files**. Endpoints sind als **PUBLIC** (ohne Login), **USER** (mit Anmeldung) oder **ADMIN** gekennzeichnet.

**Authentifizierung**: API-Token für öffentliche und User-Endpoints; Header `Authorization: token <token>` (nicht für Admin-Routen)

Die vollständige, maschinenlesbare Dokumentation liegt als **OpenAPI-Spezifikation** vor:
https://madek.hfg-karlsruhe.de/api-v2/api-docs/index.html#

&nbsp;

## Madek Exporter

Einzelne Medien und ihre Metadaten können direkt aus Madek heraus exportiert werden. Für den Export ganzer Projekte oder Pakete von Medien und Metadaten steht eine Desktop-Anwendung zur Verfügung: [Madek Exporter](https://github.com/Madek/madek-exporter)
