[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# Syntax, Kommentare und Namen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Bei den Namen wird die Groß-/Kleinschreibung beachtet: `value` und `Value` sind unterschiedliche Bezeichner. Das Schlüsselwort kann als Name mit `@` verwendet werden, zum Beispiel `@event`. Leerzeichen trennen normalerweise Token und `{ }` definiert einen Block. Kommentare `//` laufen bis zum Ende der Zeile, `/* */` erstreckt sich über mehrere Zeilen.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

Ergebnis:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

Literale geben Zahlen, Zeichenfolgen, Zeichen, `true`, `false` und `null` an. Unicode ist in Zeichenfolgen und Namen akzeptabel. Verwechseln Sie das Zeichen `'A'` nicht mit der Zeichenfolge `"A"`.

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

Offizielle Dokumentation: [Syntax, Kommentare und Namen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/).

