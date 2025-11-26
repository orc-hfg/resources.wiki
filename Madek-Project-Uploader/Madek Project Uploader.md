Der Project Uploader ist eine Nuxt-basierte Webanwendung zum Hochladen und Verwalten von Projekten für die Hochschule für Gestaltung Karlsruhe. Die Anwendung bietet eine intuitive Benutzeroberfläche und integriert sich mit der Projektarchiv-Plattform über die Madek-API v2.

Der Project Uploader ist bereits die zweite spezifische Madek-Anwendung und steht in direkter Verbindung zur Präsentationsanwendung "Schaufenster", die Projektdokumentationen aus dem Projektarchiv sichtbar macht. Beide Anwendungen sind funktional und visuell zusammenhängend konzipiert. Nutzerinnen und Nutzer sollen sie intuitiv als einheitliches System wahrnehmen. 

Die Anwendung ist als Stand-alone-Lösung konzipiert, benötigt jedoch das Projektarchiv (Software Madek) im Hintergrund. Authentifizierung, User Management, Berechtigungen etc. sowie die eigentlichen Inhalte (Medien und Metadaten) werden über die Projektarchiv-Software abgewickelt. Die Kommunikation mit dem Project Uploader erfolgt über die Madek-API v2.

- Konzipiert und entwickelt vom ORC, FOSS
- Frontend-Anwendung für Madek, Datanaustausch über Madek-API
- Fokus auf Projekte, nicht auf Medien
- Vereinfachte Abläufe, übersichtliches UI
- reduziertes Design -> adaptierbar
- modulare Architektur -> erweiterbar
- eigenständiger Nuxt-Layer für die API-Kommunikation 

Project Uploader Repository:  
https://github.com/orc-hfg/uploader

Nuxt-Layer Repository für die Integration der Madek-API:  
https://github.com/orc-hfg/madek-api-nuxt-layer

&nbsp;

![](https://github.com/orc-hfg/resources/wiki/Madek-Project-Uploader/uploader-login.jpg)
