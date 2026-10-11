[Українська](CSharp-Attributes-Reflection) · [Русский](RU-CSharp-Attributes-Reflection) · [English](EN-CSharp-Attributes-Reflection) · [Deutsch](DE-CSharp-Attributes-Reflection) · [Français](FR-CSharp-Attributes-Reflection) · [Italiano](IT-CSharp-Attributes-Reflection) · [Español](ES-CSharp-Attributes-Reflection) · [繁體中文](ZH-TW-CSharp-Attributes-Reflection) · [日本語](JA-CSharp-Attributes-Reflection) · [한국어](KO-CSharp-Attributes-Reflection)

# Attribute, Reflexion und Dynamik

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Das Attribut speichert Anzeigenmetadaten; Es führt nicht unbedingt die Aktion selbst aus. Reflection liest zur Laufzeit Informationen über Typen und Mitglieder. `nameof` gibt den Namen des Elements zurück, `typeof` gibt das Objekt `Type` zurück. `dynamic` verschiebt den Bindungsvorgang bis zur Ausführung.

```csharp
sealed class Example
{
    public string Name { get; set; } = "sample";
}
Type type = typeof(Example);
foreach (var property in type.GetProperties())
{
    UO.Print(property.Name);
}
```

```csharp
dynamic value = new { Name = "Ore", Amount = 3 };
UO.Print($"{value.Name}: {value.Amount}");
```

Reflection und Dynamic ermöglichen keinen Zugriff auf Spieldaten, die der Client nicht erhalten hat. Beim Aufruf eines unbekannten Members per Dynamic kommt es zur Laufzeit zu einem Fehler; Normaler typisierter Code erkennt dies oft vor der Ausführung.

Offizielle Dokumentation: [Attribute, Reflexion und Dynamik – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/).
