# syretaLog

Sammelt Diagnosedaten von Windows-Servern mit **IIS, ColdFusion und MySQL/MariaDB** für ein Zeitfenster und wertet sie mit **Claude** aus.

## Was syretaLog kann

- **Snapshot erstellen** ohne WinRM und ohne Skript auf dem Server: gelesen wird über die Administrator-Freigabe und RPC – nur das gewählte Zeitfenster, auch aus großen Logs
- Gesammelt werden IIS-Logs, HTTPERR, ColdFusion (alle Versionen und Instanzen), MySQL/MariaDB, Eventlogs, Neustarts und Dienste
- **Server ohne Freigabe**: über Remotedesktop oder ein Sammelskript mit ZIP-Import
- **Übersicht** mit Kennzahlen und Verlauf, **Log-Reader** für alle Quellen, IIS-Requests mit Filter
- **Mit Claude auswerten**: beliebig viele Chats je Snapshot; Claude liest nur eine **maskierte Kopie** (IP-Adressen, Benutzer, Passwörter und Tokens werden ersetzt)

## Voraussetzungen

- Windows 10/11 (x64)
- Auf den Servern: Administrator-Freigaben und RPC erreichbar, ein Konto mit Administratorrechten
- Für die KI: Claude Code installiert und angemeldet
