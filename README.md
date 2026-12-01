# myOS

myOS hilft dir dabei, die Linux-Distribution zu finden, die am besten zu deinen Anforderungen passt. Ein gewichteter Matching-Algorithmus vergleicht deine Antworten mit den Eigenschaften der verfügbaren Distributionen.

Das Projekt begann als Teamarbeit von Melih Güldogdu, Cristina Postoronca, Maisam Mohammadi und Adis Murtezani. Ich entwickle es inzwischen eigenständig weiter, um dazuzulernen und das Projekt auszubauen.

## Architektur

Man kann auf das Bild klicken, um die Architektur in GitDiagram anzusehen.

[![Architekturdiagramm von myOS](https://gitdiagram.com/murtezaniadis/myos/diagram.png)](https://gitdiagram.com/murtezaniadis/myos?utm_source=readme&utm_medium=picture)

## Funktionen

- **Distributionen vergleichen:** Ein gewichteter Algorithmus bewertet 12 Kategorien; die Ergebnisse werden auf maximal 100 % normiert.
- **Aktuelle Daten:** Ein Scraper sammelt Distributionsdaten. Zusätzliche Angaben zu Benutzeroberfläche und Release-Zyklus werden lokal ergänzt.
- **Community:** Forum mit Beiträgen und Kommentaren, Benutzerprofile und Favoriten.
- **Datenbank:** SQLite für die lokale Entwicklung und PostgreSQL für den produktiven Betrieb.

## Technologie und Projektstruktur

- **Backend:** Flask und SQLAlchemy (Port `3100`)
- **Frontend:** React und Vite (Port `8080`)
- **Daten:** `backend/data/os.json` enthält die Distributionsdaten für den Import.
- **API-Proxy:** Eine Cloudflare-Pages-Function leitet API-Anfragen an das Backend weiter.

```text
myos/
├── run_project.py          Einrichtung und Start des Projekts
├── backend/                Flask-API
│   ├── app.py              API-Routen
│   ├── models.py           SQLAlchemy-Modelle
│   ├── services/           Matching, Datenbank und weitere Dienste
│   ├── scripts/            Scraper, Datenanreicherung und Datenbank-Setup
│   └── data/os.json        Distributionsdaten
└── frontend/               React- und Vite-Anwendung
    ├── functions/api/      Cloudflare-Pages-API-Proxy
    └── src/                Seiten, Komponenten, Styles und Assets
```

## Lokal starten

### Voraussetzungen

- Python 3.10 oder neuer
- Node.js und npm

### 1. Virtuelle Umgebung erstellen

Windows:

```powershell
python -m venv venv
.\venv\Scripts\activate
```

Linux / macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Umgebungsvariablen einrichten

Kopiere `backend/.env.example` nach `backend/.env` und erstelle einen geheimen Schlüssel:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Trage den Wert als `SECRET_KEY` ein. `YOUTUBE_API_KEY` ist nur erforderlich, wenn du YouTube-Data-API-Abfragen verwenden möchtest. Ohne `DATABASE_URL` verwendet das Projekt lokal SQLite. Mit `DATABASE_PATH` kannst du den Speicherort der SQLite-Datenbank festlegen.

Das Backend lädt zuerst die `.env.local` im Projektverzeichnis (zum Beispiel für die Neon CLI) und danach `backend/.env`. Bereits gesetzte Prozess-Umgebungsvariablen haben Vorrang. Halte Dateien mit Zugangsdaten privat; sie gehören nicht ins Git-Repository.

### 3. Projekt starten

Das Startskript installiert die Python- und Node-Abhängigkeiten, initialisiert die Datenbank und startet Backend sowie Frontend:

```bash
python run_project.py
```

Unter Linux und macOS kannst du stattdessen `python3 run_project.py` verwenden. Das Frontend ist anschließend unter [http://localhost:8080](http://localhost:8080) erreichbar. Für die reine Frontend-Entwicklung:

```bash
cd frontend
npm run dev
```

Der Vite-Entwicklungsserver leitet `/api` lokal an das Flask-Backend weiter. Für die lokale Entwicklung ist keine zusätzliche API-URL-Konfiguration im Frontend nötig.

## Deployment

Das Backend ist für Render und das Frontend für Cloudflare Pages vorgesehen. **Einen öffentlichen Deployment-Link stelle ich derzeit nicht bereit:** Beim kostenlosen Render-Tarif wird das Backend nach 15 Minuten Inaktivität heruntergefahren. Der nächste Aufruf muss den Dienst erst wieder starten und kann deshalb deutlich verzögert sein. Ein verlässlich jederzeit erreichbares Live-Demo ist damit nicht gewährleistet.

### Datenbank und Distributionsdaten

Für den produktiven Betrieb wird `DATABASE_URL` auf Render auf die PostgreSQL-Verbindungszeichenfolge von Neon gesetzt. Die Produktionsabhängigkeiten unterstützen beide von SQLAlchemy verwendeten PostgreSQL-Treiber (`psycopg2-binary` und `psycopg[binary]`). SQLAlchemy prüft außerdem gepoolte Verbindungen vor der Wiederverwendung.

Die mitgelieferte Datei `backend/data/os.json` kann nur die 14 integrierten Fallback-Distributionen enthalten. Um den aktuellen Linux-Katalog lokal zu erstellen und nach Neon zu importieren, führe die folgenden Schritte im Verzeichnis `backend` aus:

1. Stelle sicher, dass `.env.local` im Projektverzeichnis die Neon-`DATABASE_URL` enthält (bei Bedarf `neon env pull` ausführen). Die Datei ist in Git ignoriert und muss privat bleiben.
2. Installiere Backend- und Scraper-Abhängigkeiten: `python -m pip install -r requirements.txt -r requirements-scraper.txt`
3. Erstelle und ergänze den Datensatz: `python -m scripts.scraper` und anschließend `python -m scripts.enrich_os_data`
4. Importiere die Daten: `python -m scripts.setup_db`

Das Seed-Skript ergänzt neue Distributionen und aktualisiert passende Namen, ohne bestehende Zeilen zu löschen oder ihre IDs zu ändern. Es ersetzt keine Schema-Migration. Für Schema-Migrationen `DATABASE_URL_UNPOOLED` (direkte Verbindung) verwenden; für den normalen Anwendungsbetrieb bleibt `DATABASE_URL` die gepoolte Verbindung.

### Render-Backend

- Abhängigkeiten aus `backend` mit `pip install -r requirements-production.txt` installieren.
- `APP_ENV=production`, `DATABASE_URL`, einen generierten `SECRET_KEY` und `SESSION_COOKIE_SECURE=true` konfigurieren.
- Für gemeinsame Limits über mehrere Worker oder Instanzen optional `LIMITER_STORAGE_URI=redis://...` konfigurieren. Ohne diese Variable verwendet das Backend speicherbasierte Limits pro Prozess.
- Bei Verwendung des Pages-Proxys `SESSION_COOKIE_SAMESITE=Lax` beibehalten und `SESSION_COOKIE_DOMAIN` nicht setzen.
- Startbefehl: `gunicorn --bind 0.0.0.0:$PORT app:app`
- Health-Endpoint: `GET /health` gibt `{"status":"ok"}` zurück. Er prüft nur, ob das Backend antwortet, nicht die Datenbank.

### Cloudflare-Pages-Frontend und API-Proxy

- Projektverzeichnis: `frontend`; Build-Befehl: `npm run build`; Ausgabeverzeichnis: `dist`.
- Build-Umgebungsvariable: `VITE_API_URL=/api`.
- Pages-Function-Umgebungsvariable `API_ORIGIN` auf den Ursprung des Render-Dienstes setzen, zum Beispiel `https://myos-api.onrender.com` (ohne zusätzlichen Pfad).
- Die Function in `frontend/functions/api/[[path]].js` leitet `/api/...`-Anfragen an Render weiter. Der Browser kommuniziert dadurch nur mit der Pages-Domain und das Session-Cookie bleibt same-origin. `SESSION_COOKIE_DOMAIN` darf nicht auf die Render-Domain gesetzt werden.
