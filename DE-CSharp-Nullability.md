[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, nullfähige Typen und Prüfungen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

`T?` für einen Werttyp erlaubt keinen Wert, zum Beispiel `int?`. Nullable-Anmerkungen zu Referenztypen helfen dem Compiler, potenzielle Referenzen auf `null` zu finden; Sie fügen keine automatische Laufzeitprüfung hinzu. `?.` führt bedingten Zugriff aus, `??` spezifiziert den Ersatz, `??=` weist unter `null` zu.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Ergebnis:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

Der `!`-Operator unterdrückt die null-Analysewarnung, verhindert jedoch nicht die Ausnahme. Aktivieren Sie für einen nullbaren Werttyp `HasValue`, verwenden Sie einen Platzhalter oder `GetValueOrDefault`. Ein fehlendes Objekt und eine numerische Null sind unterschiedliche Zustände.

Offizielle Dokumentation: [null, nullfähige Typen und Validierungen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

