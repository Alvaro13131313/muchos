# 🎫 Muchos Code Einlöse-Website

Eine einfache Flask-Webanwendung zum Einlösen von Codes mit Admin-Panel.

## 📋 Funktionen

### Benutzer-Seite (`/`)
- Codes im Format `XXXX-XXXX-XXXX` eingeben
- Automatische Formatierung beim Eingeben
- Live-Statistiken (verfügbare/eingelöste Codes)
- Modernes, responsives Design

### Admin-Panel (`/admin`)
- Codes generieren (1, 5, 10 oder 50 auf einmal)
- Alle verfügbaren Codes kopieren
- Übersicht aller eingelösten Codes mit Zeitstempel
- Codes löschen

## 🚀 Lokale Installation

### Voraussetzungen
- Python 3.8 oder höher
- pip

### Installation

1. **Repository klonen oder Dateien herunterladen**
   ```bash
   git clone <deine-repo-url>
   cd muchos_bot
   ```

2. **Abhängigkeiten installieren**
   ```bash
   pip install -r requirements.txt
   ```

3. **Website starten**
   ```bash
   python redeem_website.py
   ```
   Oder unter Windows:
   ```bash
   start_website.bat
   ```

4. **Im Browser öffnen**
   - Hauptseite: http://localhost:5000
   - Admin-Panel: http://localhost:5000/admin

## 📁 Projektstruktur

```
muchos_bot/
├── redeem_website.py          # Flask Backend
├── templates/
│   ├── index.html            # Benutzer-Oberfläche
│   └── admin.html            # Admin-Panel
├── requirements.txt          # Python-Abhängigkeiten
├── start_website.bat         # Windows-Start-Skript
├── .gitignore               # Git-Ignore-Regeln
└── README.md                # Diese Datei
```

## 🔧 Konfiguration

Die Codes werden in der Datei `codes.json` gespeichert (wird automatisch erstellt).

### API-Endpoints

- `GET /` - Hauptseite
- `POST /api/redeem` - Code einlösen
- `GET /api/codes` - Statistiken abrufen
- `GET /admin` - Admin-Panel
- `GET /api/admin/codes` - Alle Codes abrufen
- `POST /api/admin/generate` - Neue Codes generieren
- `POST /api/admin/delete-code` - Code löschen

## 🌐 Deployment (24/7 Online)

Die Website ist standardmäßig nur lokal verfügbar. Für dauerhafte Online-Verfügbarkeit:

### Option 1: PythonAnywhere (Kostenlos)
1. Account auf [pythonanywhere.com](https://www.pythonanywhere.com) erstellen
2. Repository hochladen oder Dateien per Upload übertragen
3. Flask-App konfigurieren:
   - Web-Tab → Add a new web app
   - Python 3.8 auswählen
   - "Manual configuration" wählen
   - WSGI-Datei bearbeiten:
     ```python
     import sys
     path = '/home/dein-benutzername/muchos_bot'
     if path not in sys.path:
         sys.path.insert(0, path)
     
     from redeem_website import app as application
     ```
4. Requirements installieren: `pip install flask`
5. Reload klicken

### Option 2: Railway.app (Kostenlos)
1. Account auf [railway.app](https://railway.app) erstellen
2. Neues Projekt aus GitHub-Repository erstellen
3. Automatisches Deployment

### Option 3: Render.com (Kostenlos)
1. Account auf [render.com](https://render.com) erstellen
2. Neuen "Web Service" aus GitHub-Repository erstellen
3. Build Command: `pip install -r requirements.txt`
4. Start Command: `gunicorn redeem_website:app`

## 🔒 Sicherheitshinweise

- Das Admin-Panel hat keine Authentifizierung! 
- Für Produktion: Authentifizierung hinzufügen (z.B. Flask-Login)
- Sensible Daten niemals in Git committen
- In Produktion `debug=False` setzen

## 📝 Lizenz

Dieses Projekt ist für den persönlichen Gebrauch erstellt.

## 🤝 Support

Bei Fragen oder Problemen erstelle ein Issue im Repository.
