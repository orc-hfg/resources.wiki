Mit der Software Madek können Plattformen zum Verwalten, Teilen und Archivieren von Medien betrieben werden. 

Madek ist an der Schnittstelle zwischen institutionellem Repositorium, Digital Asset Management und Medienplattform anzusiedeln. D.h. sie orientiert sich sowohl an den Bedürfnissen von Institutionen als auch an denen einzelner Nutzerinnen und Nutzer sowie kleiner Arbeitsgruppen. 

Die Entwicklung und langfristige Betreuung des Open Source Projekts findet an der Zürcher Hochschule der Künste (ZHdK) statt, außerdem ist die Hochschule für Gestaltung Karlsruhe (HfG) aktiv an der Entwicklung beteiligt. Die HfG Karlsruhe entwickelt zudem eigenständige Frontend-Anwendungen für Madek: das Präsentations-Modul "Schaufenster" und das Input-Modul "Project Uploader".
 
Mit Madek betrieben werden unter anderem das [Projektarchiv der HfG](https://madek.hfg-karlsruhe.de/) sowie das [Medienarchiv der ZHdK](https://zhdk.medienarchiv.ch).

Die Software ist unter GPL-3.0 lizensiert und auf GitHub veröffentlicht: https://github.com/Madek/Madek

__Benutzerhandbuch der HfG:__ https://handbuch.hfg-karlsruhe.de/de-informal/madek  
__Benutzerhandbuch der ZHdK:__ https://wiki.zhdk.ch/medienarchiv

Redaktionelle bzw. archivarische Entscheidungen, Anpassungen und Einstellungen in Bezug auf die Projektarchiv-Plattform der HfG Karlsruhe sind als Teil der [resources](https://github.com/orc-hfg/resources/tree/2bbe6a28a961020111e6525476bf4a4a719f07d0/Projektarchiv) dokumentiert.

&nbsp;

## Grundkonzepte

### Medieneinträge

Madek ist medien-zentriert, das heißt, die kleinste Einheit (Record) ist immer ein digitales Medium mit Metadaten und Zugriffsberechtigungen. Ein solcher Record heißt "Medieneintrag". Grundsätzlich können alle Dateiformate in Madek abgelegt werden, jedoch ist die Arbeit für die gängigen Medienformate Bild, Video, Audio, PDF optimiert. 

> Medieneintrag = Datei + Metadaten + Berechtigungen

Die Hierarchie der Daten in Madek ist flach, sämtliche Medieneinträge liegen "auf einer Ebene". Anhand von Metadaten können Medieneinträge strukturiert und gruppiert werden. Siehe dazu weiter unten &rarr; _Metadaten_. Eine weitere Möglichkeit, Medieneinträge zu strukturieren und hierarchisch zu gliedern, bieten Sets.

&nbsp;

### Sets

Bei der praktischen Arbeit (an einer Kunsthochschule oder einem Archiv) hat man es meistens mit Projekten oder Arbeiten zu tun, die aus mehreren Medien bestehen. In diesem Fall müssen einzelne Medieneinträge zusammengefasst oder strukturiert werden. Dazu dienen "Sets". 

Sets ähneln Ordnern/Foldern auf dem Computer – mit einem wichtigen Unterschied! 

Ein Beispiel: Wir haben zehn Fotografien einer Veranstaltung hochgeladen. Diese zehn Medieneinträge fassen wir nun in einem Set namens "Vortrag" zusammen. Wenn wir jetzt auf das Set "Vortrag" klicken, sehen wir diese zehn Fotos (nicht mehr und nicht weniger) wie in einem Ordner auf dem Computer. Aber: Den wichtigen Unterschied __sehen__ wir nicht: Die zehn Fotos wurden __nicht__ in das Set "Vortrag" __verschoben oder kopiert__. Stattdessen bildet das Set "Vortrag" eine __Verknüpfung__ zwischen den zehn Fotos. Oder anders gesagt: Ein Set bildet eine __Menge__ von Medieneinträgen.  
Es ist quasi umgekehrt wie auf dem Computer: Auf dem Computer verändern die Dateien ihren "Ort", und jede Datei kann nur an einem einzigen Ort sein (ansonsten wird sie kopiert). In Madek bleiben die Medieneinträge dagegen immer am selben "Ort", können aber Bestandteil von Mengen (aka Sets) werden – auch von mehreren Mengen gleichzeitig. Oder anders gesagt: Auf dem Computer "bewegen" sich Dateien, in Madek bilden sich Kreise um die "ruhenden" Medieneinträge. Daraus folgt in Madek eine grundsätzlich andere Logik, nämlich eine Mengenlogik.

Mit Sets können hierarchische Beziehungen zwischen Medieneinträge und anderen Sets realisiert werden. Konkret zu sehen ist das beispielsweise im [Abschlussarbeiten-Archiv der HfG Karlsruhe](https://madek.hfg-karlsruhe.de/sets/abschlussarbeiten-archiv). Das Set "Abschlussarbeiten-Archiv" enthält viele einzelne Projekte, die selbst wiederum aus mindestens einem Projekt-Set bestehen, welches Medieneinträge oder auch weitere Sets enthält. Viele dieser Projekte (aka Projekt-Sets) sind zugleich mit anderen Sets verknüpft. Und das ist dann auch die Stärke dieser Daten-Architektur: Sämtliche Einträge und Sets können beliebig oft und tief verknüpft und geteilt werden, ohne dass Daten dupliziert werden müssten. 

Diese hochflexible Architektur hat unter anderem Auswirkungen auf das Berechtigungs-System in Madek.

&nbsp;

### Berechtigungen

User und Gruppen können detailliert definieren, wer wie mit ihren Inhalten verfahren darf. Berechtigungen können und müssen für alle Medieneinträge und Sets vergeben werden. 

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

Das Berechtigungs-System ist seinerseits abhängig von der __Verantwortlichkeit__. Nur, wer die Verantwortlichkeit über einen Medieneintrag oder ein Set innehat, darf die Berechtigungen ändern (es sei denn, er oder sie ist _berechtigt_, die Zugriffsberechtigungen zu ändern).

Die verantwortliche Person (oder Verantwortungs-Gruppe) verfügt über alle Berechtigungen. 
 
Die __Standardeinstellung__ beim neu Anlegen eines Medieneintrags oder Sets ist folgende:
- Verantwortlich ist diejenige Person, die den Medieneintrag oder das Set erstellt hat.
- Die Sichtbarkeit ist _private_, das heißt ausschließlich für die verantwortliche Person.
- Keine weiteren Berechtigungen sind vergeben.

Die Verantwortung für Medieneinträge und Sets kann übertragen werden.

&nbsp;

### Metadaten

Digitale Medien wären ohne Angaben zu ihrem Inhalt, Kontext, Format usw. "blind". Durch Metadaten, die die Daten beschreiben, werden sie zu Informationen. Metadaten sind die Grundlage, um Medien zu recherchieren und weiter zu nutzen.

Technische Metadaten aus Mediendateien werden von Madek automatisch erkannt, ausgelesen und im Medieneintrag gespeichert. Solche können sein: Filename, FileSize, FileModifyDate, FileType, MIMEType und viele andere.

Für redaktionelle Metadaten bietet Madek ein komplexes System aus Vokabularen, Kontexten und MetaKeys (Felder mit verschiedenen Typen). 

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

*** to do ***

&nbsp;

## Schaufenster

*** to do ***

&nbsp;

## Project Uploader

*** to do ***