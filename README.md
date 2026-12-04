<p align="center"><img src="assets/pittit-logo.png" width="128" alt="PittIT"></p>

# PittIT Update Tool Home – für Microsoft Update

Hält Ihren Windows-PC automatisch aktuell: **Windows-Updates, Treiber und BIOS/Firmware kommen direkt von Microsoft Update** –
auch die Treiber- und BIOS-Pakete, die Windows Update von sich aus nur als „optional“ anbietet und deshalb oft liegen bleiben.
Ein kleiner Hintergrunddienst erledigt das nach Zeitplan; Sie werden informiert, bevor installiert wird und wenn ein Neustart nötig ist.

Kostenlos für die private Nutzung · Windows 10/11 (64 Bit) · © 2026 Stephan Pitt (PittIT)

**[➜ Neueste Version herunterladen](../../releases/latest)**

---

## Funktionen

- **Windows-Updates, Treiber, BIOS/Firmware** direkt von Microsoft Update, inklusive optionaler Treiber
- **Microsoft-Store-Apps (optional):** Aktualisierung der Store-Apps anstoßen (Fotos, Rechner, Terminal und Programme von Drittanbietern aus dem Store)
- **Fester Wochenplan:** Download mittwochs, Installation freitags. Ist der PC aus, wird beim nächsten Start nachgeholt.
- **Hinweise im Infobereich:** „Updates werden am Freitag um 12:00 Uhr installiert“, danach Neustart-Hinweis mit „Jetzt“ / „Später“
- **Knopf „Jetzt aktualisieren“** im Infobereich, der auch ohne Administratorrechte funktioniert
- **Treiber-Rollback:** Macht ein neuer Treiber Probleme (Gerät fällt aus, Bluescreen), wird er automatisch entfernt und gesperrt
- **BIOS nur am Netzteil.** Mit BitLocker wird der Schutz vor BIOS-Updates und vor Update-Neustarts durch das Programm für einige Neustarts ausgesetzt (keine PIN-Abfrage, abschaltbar). Danach schaltet das Programm ihn automatisch wieder ein.
- **Office-Update auf Knopfdruck:** Ist Microsoft 365 installiert, erscheint „Office jetzt aktualisieren“ – stößt das Office-Update direkt bei Microsoft an
- **Programme aktualisieren (optional):** alle Programme, die winget kennt, mit Ausnahmeliste
- **Aktualisiert sich selbst:** sucht einmal pro Woche hier nach einer neuen Version
- **Hilfe direkt im Programm** (F1)

## Installation

1. Unter **[Releases](../../releases/latest)** die Datei `PittIT.UpdateTool.Home-<Version>-x64.msi` herunterladen.
2. Doppelklick auf die Datei, die Installation braucht Administratorrechte.
3. Fertig. Der Dienst läuft sofort. Das Symbol im Infobereich erscheint nach der nächsten Anmeldung.

> **Hinweis zu Windows SmartScreen:** Das Installationsprogramm ist (noch) nicht digital signiert. Windows zeigt deshalb ggf.
> „Der Computer wurde durch Windows geschützt“ an. Mit **Weitere Informationen → Trotzdem ausführen** geht es weiter.
> Prüfen können Sie die Datei vorher mit der Prüfsumme aus dem Release (Datei `.sha256`):
> `Get-FileHash .\PittIT.UpdateTool.Home-<Version>-x64.msi -Algorithm SHA256`

## Bedienung

| Wo | Was |
|---|---|
| **Startmenü → PittIT Update Tool Home (Administration)** | Stand prüfen, Updates sofort starten, Treiber-Verlauf, Programme, Einstellungen, Hilfe (F1) |
| **Startmenü → Updates – Status und Jetzt aktualisieren** | Statusfenster mit offenen Updates und Knopf „Jetzt aktualisieren“ |
| **Symbol im Infobereich** | Doppelklick = Status · Rechtsklick = Jetzt aktualisieren / Neu starten / Hilfe |

Einstellungen wie Wochentage, Uhrzeiten, Treiber, BIOS, Store-Apps und Programme finden Sie in der Administration unter **Einstellungen**.

## Updates des Programms selbst

Das Programm sucht einmal pro Woche in den [Releases](../../releases) dieses Repositorys nach einer neuen Version.
Standard: Sie werden benachrichtigt und installieren in der Administration mit **„Neue Programmversion installieren“**.
Wahlweise installiert es neue Versionen auch automatisch (Einstellungen → Programm-Update).
Vor jeder Installation wird die **SHA-256-Prüfsumme** aus dem Release geprüft. Stimmt sie nicht, wird nichts installiert.

## Programme über winget (optional)

In der Administration unter Einstellungen → Programme (winget) die Option **„Alle Programme aktualisieren“** einschalten.
Dann werden alle Programme aktualisiert, die [winget](https://learn.microsoft.com/windows/package-manager/winget/) kennt.
Programme, die Sie selbst verwalten möchten, tragen Sie unter **Ausnahmen** mit ihrer Paket-ID ein (Paket-ID herausfinden: `winget list`).
Neue Programmversionen werden erst nach 2 Tagen installiert, als Puffer gegen fehlerhafte Veröffentlichungen.

## Datenschutz

- Das Programm verbindet sich nur mit **Microsoft Update**, dem **Microsoft Store**, der **GitHub-API** (Suche nach neuen Programmversionen)
  und, wenn eingeschaltet, mit den **winget-Quellen**.
- Es sendet **keine Daten** über Ihren PC an PittIT oder an Dritte. Es gibt keine Telemetrie und keinen Mailversand.
- Protokolle bleiben auf Ihrem PC: `C:\ProgramData\PittIT\UpdateTool\Logs`

## Deinstallation

**Einstellungen → Apps → Installierte Apps → PittIT Update Tool Home → Deinstallieren.**
Dabei werden die Programmdateien und der Dienst entfernt. Protokolle und Einstellungen bleiben erhalten (`C:\ProgramData\PittIT\UpdateTool`, Registry `HKLM\SOFTWARE\PittIT\UpdateTool`) und können bei Bedarf von Hand gelöscht werden.

## Häufige Fragen

**Ein Update wird angezeigt, aber nicht installiert.**
In der Administration steht in der Spalte „Hinweis“ der Grund, z. B. „Funktionsupdates deaktiviert“ (große Windows-Versionssprünge sind
standardmäßig aus) oder „Gesperrt nach Rollback“.

**Das BIOS-Update wurde nicht installiert.**
BIOS/Firmware wird nur mit angeschlossenem Netzteil installiert. Am Netzteil holt das Programm es beim nächsten Lauf nach.

**Kann ich ein Treiber-Update rückgängig machen?**
Ja: Administration → Treiber-Verlauf → Eintrag auswählen → „Ausgewählten Treiber zurücksetzen“. BIOS/Firmware lässt sich technisch nicht zurücksetzen.

**Läuft das Programm auch mit Unternehmens-PCs?**
Diese Edition ist für Privat-PCs gedacht. Für Unternehmen mit WSUS und Softwareverteilung gibt es eine eigene Business-Edition.

## Unterstützung

Fragen und Fehlermeldungen bitte als [Issue](../../issues) oder per Mail an **StephanPitt@pittit.de**.
Bitte die Version (Administration → Info) und, wenn möglich, die Protokolldatei des betreffenden Tages beifügen.

## Lizenz und Hinweise

Kostenlos nutzbar unter der [MIT-Lizenz](LICENSE). Drittanbieter-Komponenten und Markenhinweise: [NOTICE.md](NOTICE.md),
vollständige Lizenztexte: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) – beides ist auch im installierten Programm enthalten
(Administration → Info → „Hinweise zu Drittanbieter-Komponenten anzeigen“).

Hinweis zum Quellcode: Die von GitHub automatisch angebotenen Archive „Source code (zip/tar.gz)“ enthalten nur den Inhalt dieses
Veröffentlichungs-Repositorys (Dokumentation und Lizenzen), nicht den Programmquellcode.
Microsoft und Windows sind Marken der Microsoft Corporation. Dieses Projekt steht in keiner Verbindung zu Microsoft.
Die Nutzung erfolgt auf eigene Verantwortung. Legen Sie vor BIOS-Updates und großen Änderungen eine Sicherung Ihrer Daten an.
