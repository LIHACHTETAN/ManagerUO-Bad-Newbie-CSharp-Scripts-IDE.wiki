[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Fehlerbehebung

[Spielsitzung und Wiederverbindung](DE-Session-Workflow) · [Fehlernummern und Fehlerbehebung](DE-Errors)

## Die Datei wird nicht ausgeführt

Speichern Sie es als `.csx`, führen Sie „Validieren“ aus und beheben Sie die Roslyn-Diagnose. Der Code läuft von oben nach unten; Klasse `Program` wird nicht benötigt.

## Keine Hinweise

Öffnen Sie die Datei in C# Scripts IDE als C#-Skript. Roslyn bietet Vorschläge und Validierung auch im Offline-Editor von Manager.

## Hören Sie auf, auf den Abschluss des Vorgangs zu warten

Verwenden Sie `WaitAsync` und übergeben Sie `Cancellation` an asynchrone Vorgänge. Zur Unterstützung der Stornierung ist kein willkürlicher blockierender Anruf von Drittanbietern erforderlich.

## Manager und Standalone-Client sind unterschiedlich

Überprüfen Sie die ausgewählten Profil-, Sitzungs- und Installationsverzeichnisse. Mischen Sie keine ausführbaren Dateien verschiedener Assemblys. [Zusammensetzung](DE-Installation)

<!-- MANAGER-WORKFLOW-REV10 -->

## Charaktere oder Dateien fehlen in der C# IDE

1. Öffnen Sie die IDE aus der gewünschten ManagerUO-Instanz und wählen Sie das Profil. Prüfen Sie die C#-Modulfreigabe für die Sitzung. Das Kontrollkästchen für den Editor steuert dessen Anzeige.
2. Prüfen Sie den Autoload-Ordner im Profil. ManagerUO speichert pro Profil die Liste geladener Dateien in `Game Manager/ScriptWorkspaces`. Laufende Skripte und ihren Status finden Sie in der Ausführungsliste.
3. Prüfen Sie die Verbindung des Charakters. Der Offline-Editor kann Code bearbeiten und kompilieren. Aktionen in der Spielwelt benötigen eine aktive Spielsitzung.

[Profileinstellungen](DE-Settings-and-Profiles) · [Sitzungsablauf](DE-Session-Workflow)
