[Українська](CSharp-Runtime) · [Русский](RU-CSharp-Runtime) · [English](EN-CSharp-Runtime) · [Deutsch](DE-CSharp-Runtime) · [Français](FR-CSharp-Runtime) · [Italiano](IT-CSharp-Runtime) · [Español](ES-CSharp-Runtime) · [繁體中文](ZH-TW-CSharp-Runtime) · [日本語](JA-CSharp-Runtime) · [한국어](KO-CSharp-Runtime)

# C#-Skript-Engine

Der Quellcode kompiliert Roslyn. Das kompilierte Skript führt das übliche .NET 10/CoreCLR aus.

<!-- CSharp-CACHE-START -->
Ein statisches Feld gehört zum Typ und wird innerhalb einer Ausführung von dessen Instanzen gemeinsam verwendet. Jeder Start von `.csx`, `.cs` oder `.csproj` isoliert benutzerdefinierte Typen und ihre statischen Felder; der Cache für kompilierten Code bewahrt diese Felder nicht zwischen Starts. Statische Daten gemeinsamer .NET- und Hostbibliotheken bleiben gemeinsam: Speichern Sie dort keine charakterbezogenen Daten.
<!-- CSharp-CACHE-END -->

Rückgängig-Punkte werden zu kontrollierten Anweisungen und Schleifen hinzugefügt. `finally` speichert die Ressourcenfreigabe. Ein blockierender Drittanbieteranruf, der die Stornierung nicht unterstützt, wird nicht automatisch stornierbar. Für lange Wartezeiten verwenden Sie `WaitAsync` und für native asynchrone Vorgänge übergeben Sie `Cancellation`.

Dynamisch kompilierte Skripte verfügen über die Funktionen von regulärem .NET-Code. Datei- und Spielberechtigungen API werden durch den lokalen Prozess und die ausgewählte Sitzung bestimmt.

Der Löschungswunsch ist kooperativ. `Task.Delay` ohne `Cancellation`-Übertragung, Warten auf Drittanbieter-Aufgabe und Bibliotheksaufruf ohne Abbruchunterstützung können nach Drücken von `Stop` fortgesetzt werden. Sobald ein Stornierungsantrag gestellt wird, sind weitere Spielaktivitäten dieser Ausführung verboten; Dadurch wird kein .NET-Code dazu gezwungen, sofort beendet zu werden.
<!-- EXECUTION-OWNERSHIP -->

## Ausführungszustand und Spieleinstellungen

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Das grafische Kontrollkästchen C# IDE steuert den Editor und nicht die Engine-Ausführung. Die ausdrückliche Modulfreigabe einer Manager-Sitzung ist davon getrennt.

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)

<!-- MANAGER-WORKFLOW-REV10 -->

## Automatisches Vergrößern der Stackreserve

Unter Windows x64 reserviert der dedizierte Skriptthread zunächst 32 MiB für den Stack. Speicherseiten werden bei Nutzung zugewiesen. Erkennt ein Prüfpunkt zu wenig Stackplatz, kann die Engine die weiterhin gültige Ausführung mit 64 MiB und dann mit 128 MiB neu starten. Das Skript beginnt von vorn, sodass bereits ausgeführte externe Aktionen erneut stattfinden können.

`Stop`, eine Verbindungstrennung oder ein Sitzungswechsel brechen einen ausstehenden Neustart ab. Prüfen Sie am Limit von 128 MiB die Rekursionstiefe und große Stackbelegungen. Die Prüfung greift an den Kontrollpunkten des dedizierten Threads vor einem Überlauf.
