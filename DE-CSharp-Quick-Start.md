[Українська](CSharp-Quick-Start) · [Русский](RU-CSharp-Quick-Start) · [English](EN-CSharp-Quick-Start) · [Deutsch](DE-CSharp-Quick-Start) · [Français](FR-CSharp-Quick-Start) · [Italiano](IT-CSharp-Quick-Start) · [Español](ES-CSharp-Quick-Start) · [繁體中文](ZH-TW-CSharp-Quick-Start) · [日本語](JA-CSharp-Quick-Start) · [한국어](KO-CSharp-Quick-Start)

# Erstes C#-Skript

1. Öffnen Sie C# Scripts IDE in der Vollversion oder in der ausgewählten Managersitzung.
2. Erstellen Sie eine Datei und speichern Sie sie mit der Erweiterung `.csx`.
3. Überprüfen Sie die Datei mit „Validieren“ und führen Sie sie dann mit „Ausführen“ aus.

```csharp
UO.Print("Hello from C#!");
await WaitAsync(100);
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

Der Code wird von oben nach unten ausgeführt. Es ist nicht erforderlich, die Klasse `Program` oder die Methode `Main` zu erstellen. Der Name `Main` in der Managerliste gibt den Dateistartpunkt an.

`UO` bezieht sich auf den Charakter der aktuellen Sitzung. `WaitAsync` führt eine abbrechbare Wartezeit durch; `Args` enthält Startargumente; `Cancellation` – Stopp-Token.

Durch das Anhalten bleibt der Fortschrittsstatus erhalten. Durch das Stoppen wird das Skript an einem kontrollierten Ausführungspunkt beendet. Das Schließen des Editors und das Stoppen des Skripts sind unterschiedliche Aktionen.

[Beispiele](DE-Examples-and-Recipes) · [AutoLoad](DE-AutoLoad-and-Macros)
