# SmartSort

[English](README.en.md)

SmartSort habe ich für mein IHK-Abschlussprojekt in C# gebaut. Damit kann ich Dateien nach eigenen Regeln in Ordner sortieren. Die Regeln stehen in einer JSON-Datei und können zum Beispiel die Endung, den Dateinamen oder den eingebetteten Text einer PDF prüfen.

SmartSort läuft standardmäßig im Dry-Run. Im Protokoll sehe ich, welche Regel und Kategorie SmartSort für jede Datei gewählt hat. Beim echten Verschieben bekommt die neue Datei eine Nummer im Namen, wenn im Ziel schon eine gleichnamige Datei liegt.

## Download v2.0.0

[Windows x64 ZIP](https://github.com/rogchris/smartsort-cli/releases/download/v2.0.0/SmartSort-2.0.0-win-x64.zip) · [Linux x64 TAR.GZ](https://github.com/rogchris/smartsort-cli/releases/download/v2.0.0/SmartSort-2.0.0-linux-x64.tar.gz) · [SHA-256](https://github.com/rogchris/smartsort-cli/releases/download/v2.0.0/SHA256SUMS.txt)

Die Archive enthalten die .NET-10-Laufzeit und synthetische Beispieldateien. Entpacke das passende Archiv und starte SmartSort im entpackten Ordner. Der Windows-Launcher ist unsigniert. Windows kann je nach Sicherheitsrichtlinie eine Warnung anzeigen oder den Start unterbinden. Das Linux-Archiv wurde unter Ubuntu 24.04 x64 geprüft. [Demo in unter drei Minuten](docs/demo.md)

## Mit Beispieldateien ausprobieren

Dieser Quellstand benötigt das .NET 10 SDK. Das veröffentlichte v1.0.1 verwendet noch .NET 8. Der Microsoft-Support dafür endete am 10. November 2026. [Release v1.0.1](https://github.com/rogchris/smartsort-cli/releases/tag/v1.0.1) · [Microsoft-Supportkalender](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core) · [Roadmap](docs/roadmap.md)

Pakete wiederherstellen, Build ausführen und Tests starten. Alle Befehle laufen vom Repository-Stamm aus.

```sh
dotnet restore SmartSorter.sln --locked-mode
dotnet build SmartSorter.sln -c Release --no-restore --warnaserror
dotnet test SmartSorter.sln -c Release --no-build --no-restore
```

Für die Demo habe ich die [Beispielrechnung](examples/rechnung-demo.pdf) und die [Beispielnotiz](examples/notiz-demo.txt) verwendet. Ich wollte vor dem Verschieben sehen, welche Regel greift. Wenn im Ziel schon eine gleichnamige Datei liegt, soll sie erhalten bleiben.

Die folgenden Befehle sind für eine frische Arbeitskopie gedacht, direkt nach dem Build oben:

```sh
mkdir -p Inbox Sorted/Rechnungen
cp examples/rechnung-demo.pdf examples/notiz-demo.txt Inbox/
cp examples/rechnung-demo.pdf Sorted/Rechnungen/
dotnet run --project SmartSorter/SmartSort.csproj -c Release --no-build
dotnet run --project SmartSorter/SmartSort.csproj -c Release --no-build -- --DryRun false
```

Hier sind die beiden Zusammenfassungen aus meinem Lauf, ohne Zeitstempel:

```text
Processing completed; Discovered=2; Moved=0; Simulated=2; Failed=0
Processing completed; Discovered=2; Moved=2; Simulated=0; Failed=0
```

Nach der Vorschau lagen beide Dateien noch in `Inbox`. Beim zweiten Lauf blieb die vorhandene `Sorted/Rechnungen/rechnung-demo.pdf` erhalten. SmartSort verschob die neue Rechnung als `Sorted/Rechnungen/rechnung-demo (1).pdf` und die Notiz nach `Sorted/_Uncategorized/notiz-demo.txt`.

Relative Pfade beziehen sich auf das Arbeitsverzeichnis. [Pfade und Grenzwerte](SmartSorter/appsettings.json) · [Beispielregeln](SmartSorter/App/Configuration/rules.json)

## Tests und Grenzen

Der CI-Workflow ist für Windows und Ubuntu eingerichtet. Er führt den Restore mit Lockfiles, den Release-Build und Tests zu Regeln, PDF-Extraktion, Dateioperationen und Fehlerfällen aus. [CI des veröffentlichten v1.0.1](https://github.com/rogchris/smartsort-cli/actions/runs/46134080043)

Verwende vertrauenswürdige Ordner und PDFs. Scans ohne eingebettete Textebene benötigen eine separate OCR-Verarbeitung. Protokolle können Dateinamen und Pfade enthalten. [Architektur](docs/architecture.md) · [Sicherheit](SECURITY.md)

## Lizenz

Der Projektcode steht unter MIT. PdfPig ist eine Abhängigkeit unter Apache-2.0. Bei der Weitergabe von Binärdateien gelten auch die Lizenztexte und Hinweise der eingebundenen Pakete. [MIT-Lizenz](LICENSE.txt) · [Drittanbieterhinweise](THIRD-PARTY-NOTICES.md) · [Release Notes](RELEASE-NOTES.md)
