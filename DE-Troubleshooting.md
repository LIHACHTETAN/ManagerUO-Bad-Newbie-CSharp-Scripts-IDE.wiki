[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Fehlerbehebung

[Spielsitzung und Wiederverbindung](DE-Sessions-and-Reconnect) · [Fehlernummern und Fehlerbehebung](DE-Errors)

## Die Datei wird nicht ausgeführt

Speichern Sie es als `.csx`, führen Sie „Validieren“ aus und beheben Sie die Roslyn-Diagnose. Der Code läuft von oben nach unten; Klasse `Program` wird nicht benötigt.

## Keine Hinweise

Öffnen Sie die Datei in C# Scripts IDE als C#-Skript. Roslyn bietet Vorschläge und Validierung auch im Offline-Editor von Manager.

## Hören Sie auf, auf den Abschluss des Vorgangs zu warten

Verwenden Sie `WaitAsync` und übergeben Sie `Cancellation` an asynchrone Vorgänge. Zur Unterstützung der Stornierung ist kein willkürlicher blockierender Anruf von Drittanbietern erforderlich.

## Manager und Standalone-Client sind unterschiedlich

Überprüfen Sie die ausgewählten Profil-, Sitzungs- und Installationsverzeichnisse. Mischen Sie keine ausführbaren Dateien verschiedener Assemblys. [Zusammensetzung](DE-Installation)
