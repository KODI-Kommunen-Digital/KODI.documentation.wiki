# KODI Dokumentation - Herzlich Willkommen bei KODI!

## 1 Einführung
- Warum KODI?
- KODI-Entwicklung
- Systemarchitektur
- Datenbankserver
- Backend-Entwicklung
- Frontend-Entwicklung
- Mobile App-Entwicklung
- Verbindung zwischen Benutzeroberfläche und Backend

## 2 Installation
- Datenbank
- Backend
- Frontend
- Flutter

## 3 Frontend der Homepage
- Login
- Registrierung

## 4 Frontend des Dashboards
- Dashboard - Admin
- Profilansicht
- Account Einstellungen

## 5 App Entwicklung
- Homepage & Login
- Registrierung & Services
- Uploaden neuer Beiträge
- Beiträge anschauen & Favoriten hinzufügen
- Das Profil & Profil bearbeiten
- Einstellungen & Sicherheit

## 6 RESTful API-Referenz für Kategorien
- Alle Kategorien auflisten
- Alle Sub-Kategorien auflisten

## 7 RESTful API-Referenz für Städte
- Liste aller Städte abrufen

## 8 RESTful API-Referenz für die Bürgerservices
- Abrufen der Bürgerservices

## 9 RESTful API-Darstellung der Favoriten
- Abrufen aller Favoritenlisten-IDs eines bestimmten Benutzers
- Einen Eintrag zu Favoriten hinzufügen
- Ein bestimmtes Verzeichnis einer Stadt erhalten
- Einen bestimmten Post aus der Favoritenliste entfernen

## 10 RESTful API-Darstellung der Beiträge
- Alle Einträge einer Stadt erhalten
- Erstellen von Beiträgen einer Stadt
- Einen bestimmten Eintrag aus einer Stadt erhalten
- Einen bestimmten Eintrag aus einer Stadt bearbeiten
- Einen bestimmten Eintrag aus einer Stadt löschen
- Alle Beiträge erhalten

## 11 RESTful API-Darstellung der Statusinformationen
- Alle Statusinformationen erhalten

## 12 RESTful API-Darstellung der User
- Abrufen der Benutzerdetails mit Hilfe von userId
- Login
- Registrierung
- Bearbeiten der Details eines bestimmten Benutzers
- Einen bestimmten Nutzeraccount löschen
- Senden der Bestätigungs-E-Mail
- E-Mail verifizieren
- Passwort vergessen
- Passwort zurücksetzen
- Bild hochladen
- Ausloggen
- Alle User erhalten

## 13 RESTful API-Darstellung der Gemeinden
- Alle Statusinformationen abrufen

# KODI Dokumentation - Herzlich Willkommen bei KODI!

## 1 Einführung

### Warum KODI?

KODI - Kommunen Digital ist eine Open-Source-Plattform für Städte, Landkreise und Gemeinden, die den Bürgern digitale Bürgerdienste und Beteiligungsmöglichkeiten bietet. Die Plattform bietet eine Reihe von Funktionen, die über ein einziges Login zugänglich sind und es Bürgern, Unternehmen und Vereinen ermöglichen, auf digitalem Wege an städtischen Veranstaltungen und Aktivitäten teilzunehmen. Zu diesen Funktionen gehören die Buchung von Terminen, die Interaktion in Vereinsgruppen, die Bildung von Fahrgemeinschaften und vieles mehr. KODI ist landesweit verfügbar und ermöglicht es den Städten, ihre digitalen Angebote durch die Zusammenstellung von Modulen zu maßgeschneiderten Lösungen zu machen.

### KODI-Entwicklung

KODI - Kommunen Digital nutzt Node.js und serverseitiges Scripting für Hosting und Backend-Funktionen, React.js mit Tailwind CSS für die Gestaltung der Benutzeroberfläche und REST APIs mit JSON-Antworten für die effiziente Kommunikation mit externen Systemen. Um die Sicherheit der Datenübertragung zu gewährleisten, wird SSL-Verschlüsselung eingesetzt, während die Open Telecom Cloud eine zuverlässige und skalierbare Infrastruktur für das Server-Hosting bietet. KODI nutzt auch die Vorteile der virtuellen Maschinen, Speicheroptionen, Netzwerkfähigkeiten und Sicherheitsfunktionen der Open Telecom Cloud, um maßgeschneiderte digitale Lösungen für Städte, Landkreise und Gemeinden bereitzustellen und so eine stabile und sichere Basis für die Anwendung zu gewährleisten. Darüber hinaus ist die mobile App von KODI jetzt auch auf iOS- und Android-Geräten verfügbar und verfügt über eine ansprechende und leistungsstarke Benutzeroberfläche, die mit Flutter, einem UI-Software-Entwicklungskit, entwickelt wurde. Die Einwohner können die App nutzen, um auf digitale Bürgerdienste zuzugreifen, an städtischen Veranstaltungen teilzunehmen, Termine zu vereinbaren, mit Vereinsgruppen zu interagieren und vieles mehr.

### Systemarchitektur

Die Systemarchitektur bietet einen Entwurf für die Entwicklung, Bereitstellung und Wartung. Wenn die Stadt installieren möchte, verwenden wir diese Datenbankstruktur, verbinden das System auf den städtischen Servern und verbinden es zu einem Authentifizierungs- und Anbietern und ermöglicht es Benutzern, zu Google, Facebook und Twitter begrenzten Zugriff auf ihre Daten zu gewähren. OAuth 2.0 verwendet ein Zugriffs-Token und ein Refresh-Token. Nach erfolgreicher Anmeldung generiert die Plattform zwei unterschiedliche Token: das Access-Token und das Refresh-Token. Diese Token dienen dazu, einen sicheren Zugriff auf das Benutzerkonto zu ermöglichen und gleichzeitig die Integrität der Sicherheitsmaßnahmen des Systems zu wahren. Es ist wichtig zu wissen, dass das Zugriffstoken eine kurze Gültigkeitsdauer hat und für den Zugang zum Benutzerkonto verwendet wird, während das Refresh-Token dafür verantwortlich ist, ein neues Zugriffstoken zu erzeugen, wenn es abgelaufen ist. Dadurch wird sichergestellt, dass sich der Benutzer nicht jedes Mal neu anmelden muss, wenn das Zugriffstoken abläuft.

<img width="501" alt="Screenshot 2024-06-25 at 11 33 18" src="https://github.com/KODI-Kommunen-Digital/KODI.documentation/assets/130049456/1ae91fa5-a808-4717-80b4-68cae4a4d0e3">

