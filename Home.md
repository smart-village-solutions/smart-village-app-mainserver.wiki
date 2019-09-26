Der zentrale Server, der Daten über eine API Empfangen und Senden kann.

Als API wird ein [GraphQL Server](https://github.com/ikuseiGmbH/smart-village-app/wiki/Api) verwendet.

![Services Schema](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/image.png)

Über die API laufen von verschiedenen Datenlieferanten Einträge ein. Diese werden hier validiert, eventuell emigriert und bereinigt und anschließend für die Frontend App (iOS/Android) zur Verfügung gestellt.

## Zugangsdaten
Die Admin Zugangsdaten zum MainServer werden erstmalig in den `/config/credentials.yml` hinterlegt.
Anschließend können mit diesem Admin Account weitere User-Accounts angelegt werden.
Eine Neuanmeldung ist nur über den Administrator möglich.

![Admin-UI](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/Main-User-UI.png)

Hier wird ebenfalls definiert welcher User im CMS auf bestimmte Ressourcen zugreifen darf.

## Applications, OAuth
Ein angemeldeter User kann anschließend seine Applications verwalten. Das Verfahre basiert auf dem [OAuth2 Prinzip](https://github.com/ikuseiGmbH/smart-village-app/wiki/Authentifizierung-einer-Application)

![Admin-UI](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/main-apps.png)

## Static Content
Es gibt Inhalte in der FrontendApp, die nicht aus einer Externen Quelle kommen, aber dennoch über den MainServer konfigurierbar sind. Diese Inhalte werden ebenfalls über die GraphQL API zur Verfügung gestellt.
Zur Verwaltung dieser Inhalte gibt es die `StaticContents`.

![Admin-UI](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/main-static-index.png)

Diese können entweder HTML Daten enthalten zur Darstellung von Statischen Seiten wie bsp. der "Über Uns" Seite. Es können aber auch Config Dateien sein in Form von JSON Daten, die Einstellungen zur App oder Navigation enthalten.

![Admin-UI](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/main-static-edit.png)
