[Українська](CSharp-Conversions) · [Русский](RU-CSharp-Conversions) · [English](EN-CSharp-Conversions) · [Deutsch](DE-CSharp-Conversions) · [Français](FR-CSharp-Conversions) · [Italiano](IT-CSharp-Conversions) · [Español](ES-CSharp-Conversions) · [繁體中文](ZH-TW-CSharp-Conversions) · [日本語](JA-CSharp-Conversions) · [한국어](KO-CSharp-Conversions)

# Transformationen und Parsen von Werten

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Die implizite Konvertierung wird ohne Umwandlung durchgeführt, sofern die Typen dies zulassen. Das Explizite wird `(Type)value` geschrieben. Das Umwandeln einer Zahl ersetzt nicht das Parsen einer Zeichenfolge. Mit `TryParse` können Sie den Text ausnahmslos überprüfen, und `checked` erkennt einen Ganzzahlüberlauf.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count + 1);
```

Ergebnis:

```text
13
```

<!-- SIMPLE-CSharp-END -->

```csharp
int number = 42;
double wide = number;
int whole = (int)12.9;
if (int.TryParse("350", out int delay))
{
    await WaitAsync(delay);
}
UO.Print($"{wide}, {whole}");
```

Verwenden Sie `is` zur Typprüfung und `as` zur Referenztypkonvertierung. Das Ergebnis ist `null`, wenn eine Nichtübereinstimmung vorliegt. Beim Boxen wird der Werttyp in `object` eingepackt, beim Auspacken ist ein geeigneter Quelltyp erforderlich.

```csharp
object value = "target";
if (value is string name)
{
    UO.Print(name.ToUpperInvariant());
}
long limit = checked((long)int.MaxValue + 1);
UO.Print(limit.ToString());
```

Offizielle Dokumentation: [Wertkonvertierungen und Parsing – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/casting-and-type-conversions).

