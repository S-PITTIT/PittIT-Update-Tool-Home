# Hinweise zu Drittanbietern und Marken

Das Programm steht unter der MIT-Lizenz (siehe `LICENSE`). Dieses Repository enthält die Veröffentlichungen der Home-Edition.

## Verwendete Komponenten

Die Komponenten werden beim Build über NuGet bezogen und stehen unter ihren eigenen Lizenzen:

| Komponente | Lizenz | Urheber |
|---|---|---|
| Microsoft.Extensions.Hosting.WindowsServices | MIT | Microsoft Corporation / .NET Foundation |
| System.Diagnostics.EventLog | MIT | Microsoft Corporation / .NET Foundation |
| System.Management | MIT | Microsoft Corporation / .NET Foundation |
| System.Security.Cryptography.ProtectedData | MIT | Microsoft Corporation / .NET Foundation |
| System.ServiceProcess.ServiceController | MIT | Microsoft Corporation / .NET Foundation |
| WiX Toolset 5 (nur Installer: Bausteine WixToolset.UI/Util im MSI) | MS-RL | .NET Foundation / FireGiant |

Die Installationsdateien enthalten die .NET-10-Laufzeit von Microsoft (MIT).

## Marken und Logo

Microsoft und Windows sind Marken der Microsoft Corporation. Dieses Projekt steht in keiner Verbindung zu Microsoft. Name und Logo „PittIT“ sind von der MIT-Lizenz ausgenommen und dürfen für abgeleitete Projekte nicht verwendet werden.

## Mitgelieferte Hinweise

Die vollständigen Lizenz- und Drittanbieterhinweise stehen in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt) und werden mit dem
Programm installiert (`C:\Program Files\PittIT\UpdateTool\Lizenzen`). Sie umfassen die .NET Runtime, WPF und Windows Forms (jeweils MIT)
sowie die im Installationspaket eingebettete Custom-Action-Bibliothek des WiX Toolset (Microsoft Reciprocal License, MS-RL).

