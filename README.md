# LocalCRM

**Kundenverwaltung und Dokumente für Coachings, die auf deinem eigenen Rechner bleiben.**

LocalCRM ist eine Desktop-App für Coaches und Bildungsträger, etwa für AVGS-Coachings. Sie verwaltet Kunden, Termine, Protokolle, Dokumente und Rechnungen. Alles liegt als normale Dateien in einem Ordner deiner Wahl. Es gibt keine Cloud, kein Konto und keinen Server.

Hier gibt es nur die Installationsdateien. Der Quellcode ist nicht öffentlich.

---

## Download

**[Neueste Version herunterladen](../../releases/latest)**

| System | Datei |
|---|---|
| **macOS** (Mac mit Apple-Chip, M1 oder neuer) | `…_aarch64.dmg` |
| **Windows 10 / 11** (64 Bit) | `…_x64-setup.exe` |

Für Macs mit Intel-Prozessor gibt es derzeit keine Version.

## Installieren

**macOS:** `.dmg` öffnen und LocalCRM in den Ordner „Programme“ ziehen. Beim ersten Start meldet macOS, dass die App nicht von einem verifizierten Entwickler stammt. So öffnest du sie trotzdem:
1. Systemeinstellungen › Datenschutz & Sicherheit öffnen
2. Unten bei „LocalCRM wurde blockiert“ auf **Trotzdem öffnen** klicken

**Windows:** `-setup.exe` ausführen. Administratorrechte sind nicht nötig. Zeigt Windows „Der Computer wurde durch Windows geschützt“, klickst du auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

Die Warnungen erscheinen, weil die App nicht über die kostenpflichtigen Programme von Apple und Microsoft signiert ist. Lade LocalCRM deshalb nur von dieser Seite herunter.

## Updates

Die App sucht beim Start selbst nach einer neuen Version. Mit einem Klick wird sie installiert, deine Daten bleiben dabei unverändert. Jedes Update ist digital signiert: Die App installiert nur Updates, die vom Herausgeber stammen.

## Was die App kann

- **Heute:** Was ansteht und was offen ist, das Wichtigste zuerst
- **Kunden:** Stammdaten, Ist-Situation, Status (aktiv, wartet auf Rechnung, Archiv), Suche über alles
- **Termine und Protokolle:** Kalender mit Tag, Woche und Monat, Serientermine, Terminbestätigung per E-Mail. Jeder Termin hat sein Protokoll, versäumte Termine sind auf einen Blick sichtbar
- **Termin heute:** Protokoll schreiben, das letzte Mal und die Aufgaben daneben, mit einem Klick abschließen
- **Dokumente aus eigenen Vorlagen:** Word- und Excel-Vorlagen mit Platzhaltern wie `{{Name}}`, auf Wunsch als PDF. Jeder Kunde hat Bereiche für persönliche Unterlagen, Verwaltung und Abschluss
- **Rechnungen:** aus den dokumentierten Unterrichtseinheiten, mit mehreren Kostenträgern. Jeder hat Umsatzsteuer oder 0 %, einen eigenen Nummernkreis und die Kundennummern beider Seiten
- **Versand:** Dokumente öffnen sich als fertige E-Mail mit Anhängen in deinem Mail-Programm
- **Private Notizen** je Kunde, die nie in ein Dokument gelangen
- **Import und Export** von Kunden als Excel- oder CSV-Datei
- **Papierkorb und Datensicherung**

## Voraussetzungen

- **PDF erstellen:** Microsoft Word bzw. Excel oder das kostenlose [LibreOffice](https://de.libreoffice.org/). Ohne eines davon speichert die App Dokumente im Word- bzw. Excel-Format.
- **E-Mails mit Anhängen:** unter macOS das eingestellte Mail-Programm, unter Windows das klassische Outlook. Mit dem neuen Outlook legt die App die Anhänge in einen Ordner, aus dem du sie in die Mail ziehst.

## Datenschutz

- Alle Daten liegen nur auf deinem Rechner, in dem Ordner, den du beim ersten Start wählst. Die App überträgt keine Kundendaten.
- Die einzige Verbindung ins Internet ist die Suche nach Updates auf dieser Seite. Dabei sieht GitHub, wie bei jedem Seitenaufruf, deine IP-Adresse.
- Die Dateien sind nicht zusätzlich verschlüsselt. Schalte deshalb die Festplattenverschlüsselung deines Rechners ein (macOS: FileVault, Windows: BitLocker). Speichere Sicherungen auf einem verschlüsselten Laufwerk.
- Für den Umgang mit den Daten deiner Kunden nach DSGVO bist du selbst verantwortlich.

## Hinweis

LocalCRM wird ohne Gewähr bereitgestellt. Prüfe Rechnungen, Steuersätze und Pflichtangaben vor dem Versand. Den passenden Hinweis zur Umsatzsteuer klärst du am besten mit deiner Steuerberatung.
