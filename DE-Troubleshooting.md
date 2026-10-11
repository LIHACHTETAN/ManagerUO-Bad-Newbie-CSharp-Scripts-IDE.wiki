[Українська](Troubleshooting) · [Русский](RU-Troubleshooting) · [English](EN-Troubleshooting) · [Deutsch](DE-Troubleshooting) · [Français](FR-Troubleshooting) · [Italiano](IT-Troubleshooting) · [Español](ES-Troubleshooting) · [繁體中文](ZH-TW-Troubleshooting) · [日本語](JA-Troubleshooting) · [한국어](KO-Troubleshooting)

# Fehlerbehebung

## Die Datei wird nicht ausgeführt

Speichern Sie es als `.csx`, führen Sie „Validieren“ aus und beheben Sie die Roslyn-Diagnose. Der Code läuft von oben nach unten; Klasse `Program` wird nicht benötigt.

## Keine Hinweise

Verwenden Sie C# Scripts IDE der verbundenen vollständigen Sitzung. Überprüfen Sie, ob die Datei als C#-Skript erkannt wird. Hinweise kommen von Roslyn über die Session Bridge.

## Hören Sie auf, auf den Abschluss des Vorgangs zu warten

Verwenden Sie `WaitAsync` und übergeben Sie `Cancellation` an asynchrone Vorgänge. Zur Unterstützung der Stornierung ist kein willkürlicher blockierender Anruf von Drittanbietern erforderlich.

## Manager und Standalone-Client sind unterschiedlich

Überprüfen Sie die ausgewählten Profil-, Sitzungs- und Installationsverzeichnisse. Mischen Sie keine ausführbaren Dateien verschiedener Assemblys. [Zusammensetzung](DE-Installation)
