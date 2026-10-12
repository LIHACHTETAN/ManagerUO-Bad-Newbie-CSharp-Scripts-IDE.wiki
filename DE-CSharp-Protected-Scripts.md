[Українська](CSharp-Protected-Scripts) · [Русский](RU-CSharp-Protected-Scripts) · [English](EN-CSharp-Protected-Scripts) · [Deutsch](DE-CSharp-Protected-Scripts) · [Français](FR-CSharp-Protected-Scripts) · [Italiano](IT-CSharp-Protected-Scripts) · [Español](ES-CSharp-Protected-Scripts) · [繁體中文](ZH-TW-CSharp-Protected-Scripts) · [日本語](JA-CSharp-Protected-Scripts) · [한국어](KO-CSharp-Protected-Scripts)

# Geschützte C# Skripte und Passwort

[Home](DE-Home) · [C# IDE](DE-CSharp-IDE) · [C# kompilieren und dekompilieren](DE-CSharp-Compile-and-Decompile) · [Geschützte C# Skripte und Passwort](DE-CSharp-Protected-Scripts)

Speichern Sie `.csx`, `.cs` oder `.csproj`, wählen Sie Verschlüsseln, bestätigen Sie das Passwort und speichern Sie `.cse`. Die Datei enthält ausführbaren Code und separat verschlüsselte Originale. Bewahren Sie Quelldateien getrennt auf.

Das Ausführen von `.cse` benötigt kein Passwort. Fügen Sie die Datei zu AutoLoad oder einem Skriptsatz hinzu. Die IDE zeigt Metadaten. Pause, Fortsetzen, Stoppen und benannte Routinen verwenden dieselbe C# Laufzeit.

Wählen Sie Entschlüsseln und geben Sie das richtige Passwort ein. Jede Entschlüsselung verlangt das Passwort. Ein falsches Passwort zeigt keinen Quelltext und verändert die Ausgabe nicht. Bei `.csproj` wählen Sie einen leeren Ordner für Projekt, Code, Ressourcen und Konfiguration. Externe Quelldateien müssen vor dem Verschlüsseln in das Projekt verschoben oder ihre Verweise korrigiert werden.

Das Passwort wird nur zum Ver- und Entschlüsseln verwendet. Die genauen Originale sind geschützt; ausführbarer Code kann ungefähr dekompiliert werden. Passwörter werden weder im Skript noch in Einstellungen oder Protokollen gespeichert.
