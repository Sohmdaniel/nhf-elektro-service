# NHF Elektro-Service v4.2

**Verbesserte Progressive Web App (PWA) für Elektrotechniker im Netzmanagement**

Optimiert für Monteure und Administratoren der Netzgesellschaft Heilbronn (NHF). Mit starkem Fokus auf Arbeitssicherheit (DGUV/VDE-konform), präziser Dokumentation und mobiler Nutzung im Feld.

## 🚀 Hauptfeatures

- **Verpflichtender Sicherheitscheck** vor jeder Arbeit (5-Punkte-Checkliste: PSA, LOTO, Arbeitsbereich, Schaltfreigabe, Werkzeuge)
- **Erweiterte Objektdaten**: Spannungsebene (10 kV, 20 kV, 0,4 kV etc.) und Anlagentyp (Transformator, Schaltanlage, Kabel etc.)
- **Elektro-spezifische Inspektions-Checkliste** mit Messwert-Eingabe pro Prüfpunkt
- **Dynamische Messwerte-Sektion**: Beliebig viele Parameter (z.B. Isolationswiderstand, FI-Auslösezeit)
- **Strukturierte Mängelmeldung**: Bauteil, Fehlerkategorie, Risikobewertung (Niedrig bis Kritisch)
- **Professionelle PDF-Reports**: Mit Messwerten, Prüfergebnissen, Fotoanhang und Sicherheitsbestätigung
- **QR-Code Management**: Vor-Ort-Identifikation und Digitaler Zwilling
- **Aufgaben-Board** mit Priorisierung (Gefahr / Warnung / Termin)
- **Vollständiges Archiv** mit Filter und Export
- **Admin-Tools**: Benutzerverwaltung, Kostenstellen, Inspektions-Checklisten, Objekte, Backup/Import (JSON)
- **Offline-fähig** (LocalStorage + Backup-System)
- **PWA**: Installierbar auf Smartphone/Tablet

## 📱 Installation & Nutzung

1. Repo klonen oder ZIP herunterladen
2. `index.html` im Browser öffnen (oder auf GitHub Pages hosten)
3. Als PWA installieren (Browser-Menü → "Zum Startbildschirm hinzufügen")

**Test-Login:**
- Benutzername: `Admin`
- Passwort: `0000`

Danach können Sie weitere Benutzer anlegen und freigeben.

## 🔧 Technik

- Single-File HTML + Tailwind CSS + jsPDF + QRCode.js + Html5-QRCode
- Keine Backend-Abhängigkeit
- Vollständig client-seitig
- Responsive für Mobile (iOS/Android)

## 📄 Lizenz & Quellen

Basierend auf der Original-NHF Netzmanagement App (Build 4.1.0). Verbessert und erweitert für Elektrofachkräfte mit Fokus auf DGUV-Regeln (z.B. 101-604 Branche Tiefbau und allgemeine Sicherheitschecks).

## 🚀 GitHub Pages

Die App ist über GitHub Pages verfügbar unter:
https://sohmdaniel.github.io/nhf-elektro-service/

(Gehe zu Repo Settings → Pages → Source: Deploy from a branch → main / root)

## 📝 Changelog

- v4.2-Elektro: Erweiterte Sicherheitsfunktionen, Messwerte, strukturierte Formulare, verbesserte PDFs, bessere UX für Elektrotechniker

Erstellt mit Grok von xAI.