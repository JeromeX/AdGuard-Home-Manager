<!-- JEROMEX-LICENSE-START -->
<div align="center">

![Closed Source](https://img.shields.io/badge/Source-Closed-e11d48?style=for-the-badge)
![Private Use](https://img.shields.io/badge/License-Private_Use_Only-0891b2?style=for-the-badge)
![Freeware](https://img.shields.io/badge/Price-Freeware-16a34a?style=for-the-badge)
![Commercial Use](https://img.shields.io/badge/Commercial_Use-Prohibited-dc2626?style=for-the-badge)

**Proprietary Software · Free for private use only**

Kostenlose Privatnutzung · Keine kommerzielle Nutzung · Closed Source

[License / Lizenz](LICENSE)

Copyright © 2026 Malte Speck (JeromeX)

</div>

<!-- JEROMEX-LICENSE-END -->

# AdGuard-Home-Manager
ist eine **Windows-Desktopanwendung (WPF/.NET)** zur komfortablen Verwaltung von **AdGuard Home** (z. B. Status, Schutzsteuerung, Querylog, Filterlisten, Regeln) – in einer modernen Windows-11-Optik.

## ✅ Mindestanforderungen / Anforderungen

### Betriebssystem
- 🪟 **Windows 11** (empfohlen für beste Acrylic/Backdrop-Darstellung)
- 🪟 Windows 10 **möglich** (UI läuft, Glass/Backdrop kann eingeschränkt sein)

### Runtime / Framework
- ⚙️ **.NET 8 Desktop Runtime** *(für Ausführung der EXE, falls nicht self-contained veröffentlicht)*  
  *(Bei self-contained Builds entfällt diese Anforderung.)*

### Netzwerk / Backend
- 🌐 Erreichbarer **AdGuard Home Server** (LAN/VPN/Remote)
- 🔐 Gültige Zugangsdaten (Basic Auth: Benutzer/Passwort)
- 🔌 Standardmäßig AdGuard Home Web/API über **HTTP/HTTPS** (Port typischerweise `3000`)

### Berechtigungen
- 👤 Normale Benutzerrechte reichen in der Regel aus  
- 🛡️ Firewall/Netzwerk muss Verbindungen zur AdGuard-Instanz erlauben

---

### Tech-Stack
- 🧩 **C#**
- 🪟 **WPF (Windows Presentation Foundation)**
- ⚙️ **.NET 8** (`net8.0-windows`)
- 🌐 API-Kommunikation über **HTTP(S)** (AdGuard Home API)

## ⚙️ Funktionen der EXE (AdGuard Home Manager)

### 🟢 Status & Dashboard
- 🔌 Verbindungsstatus zu AdGuard Home
- 📊 Statistiken/Kennzahlen (je nach API), z.B.:
  - 🌐 DNS-Requests
  - 🛑 Block-Rate / Blocked Requests
  - 🛡️ Safe Browsing
  - 👶 Jugendschutz (Parental)

### 🔄 Schutz an/aus (Filtering)
- ✅ Filtering aktivieren
- ❌ Filtering deaktivieren
- 👀 Live-Anzeige des aktuellen Zustands in der UI

### ⏱️ Timer-Modus
- 📴 Schutz **temporär deaktivieren** für X Minuten
- ⏳ nutzt AdGuard Home `duration` (ms) beim Ausschalten (falls unterstützt)
- 🧮 zusätzlicher **lokaler Countdown** in der App
- 🔁 nach Ablauf: **Auto-Re-Enable** (App schaltet zurück)

### 📜 Querylog / Live-Protokoll
- 🧾 DNS Querylog anzeigen
- 🔎 Filter/Suche (z.B. Domain enthält …)
- 🔄 Refresh / Reload

### 🧱 DNS-Filterlisten verwalten
- 📚 Filterlisten anzeigen
- ➕ Filterliste hinzufügen
- ➖ Filterliste entfernen
- ✅/❌ Filterliste aktivieren/deaktivieren
- 🕒 Update-Intervall/Config (falls implementiert)

### 🧾 User Rules (Allow/Block Regeln)
- 📥 Regeln laden
- ✍️ Regeln bearbeiten
- 💾 Regeln speichern/zurückschreiben

### 🧪 Host-Check
- 🧫 Domain/Host prüfen (`check_host`)
- 🧠 Anzeige, ob und wie AdGuard filtern würde
<img width="1770" height="990" alt="2026-01-26 21_23_45-AdGuard Manager" src="https://github.com/user-attachments/assets/83880fb9-676f-4a2b-9795-29af36e6ef85" />
<img width="1770" height="990" alt="2026-01-26 21_24_34-AdGuard Manager" src="https://github.com/user-attachments/assets/b0b604a3-6f86-4e93-ab9d-85c44142320d" />
<img width="1770" height="990" alt="2026-01-26 21_26_15-AdGuard Manager" src="https://github.com/user-attachments/assets/01e6452f-37ac-4e33-9288-e066fd23569c" />
<img width="1770" height="990" alt="2026-01-26 21_26_42-AdGuard Manager" src="https://github.com/user-attachments/assets/ce938432-5172-4935-adbd-d00453d5d38e" />
<img width="1906" height="1066" alt="2026-01-26 21_28_33-AdGuard Manager" src="https://github.com/user-attachments/assets/403f9048-3916-4627-ab64-c3655c118bc9" />
<img width="1906" height="1066" alt="2026-01-26 21_28_46-AdGuard Manager" src="https://github.com/user-attachments/assets/5c5b2433-4a97-4a91-a2e1-c8b06a5251b7" />
<img width="1906" height="1066" alt="2026-01-26 21_29_16-AdGuard Manager" src="https://github.com/user-attachments/assets/a26d2a4b-0c93-4fc9-963f-41ec2abda281" />
<img width="1906" height="1066" alt="2026-01-26 21_29_53-AdGuard Manager" src="https://github.com/user-attachments/assets/9fc19fc9-1619-452d-82e5-3aefff13907f" />
<img width="1906" height="1066" alt="2026-01-26 21_30_03-AdGuard Manager" src="https://github.com/user-attachments/assets/30db7e49-46d7-47e1-8908-fc76bde7c91e" />
<img width="1906" height="1066" alt="2026-01-26 21_30_19-AdGuard Manager" src="https://github.com/user-attachments/assets/d86ae71f-b2c6-40db-a70c-1c59e5e29fc3" />
<img width="1906" height="1066" alt="2026-01-26 21_30_46-AdGuard Manager" src="https://github.com/user-attachments/assets/1689a7c6-60a1-4980-96ab-31f440d1a9b0" />
<img width="1770" height="990" alt="2026-01-26 21_57_13-Clipboard" src="https://github.com/user-attachments/assets/e86d2389-5168-46c8-8b27-aab9ee91cf30" />
