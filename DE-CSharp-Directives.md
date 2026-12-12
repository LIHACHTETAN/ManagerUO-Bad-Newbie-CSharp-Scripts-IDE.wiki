[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Direktiven, Sprachversion und Kompilierungsoptionen

Der mitgelieferte Compiler Roslyn 5.9 verwendet für einzelne `.cs`- und `.csx`-Dateien der Skript-Engine über `LanguageVersion.Latest` die Version C# 14. Für `.csproj` übernimmt die Engine den vom SDK für das Projekt ausgewerteten `LangVersion`-Wert. `dotnet run --file` verarbeitet die dateibasierten `#:`-Direktiven. [Funktionen von C# 14](DE-CSharp-14-Examples) · [Compileroptionen](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Direktiven beginnen mit `#` am Anfang der Zeile: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Sie steuern die Kompilierung oder Diagnose. `#region` organisiert den Editor, erstellt aber keinen Bereich.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Ergebnis:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

```csharp
#nullable enable
string? name = null;
UO.Print(name ?? "unknown");
```

```csharp
#if DEBUG
UO.Print("Debug configuration");
#else
UO.Print("Regular configuration");
#endif
```

Ein typisches Projekt definiert `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` und andere Eigenschaften in `.csproj`. Die Syntax wird vom Compiler bestimmt, und das verfügbare API wird auch durch die Zielplattform und Abhängigkeiten bestimmt.

Von den modernen Funktionen von C# sind Rohzeichenfolgen, Sammlungsausdrücke, primäre Konstruktoren, Listenmuster, `required`, erweiterte Ref-Funktionen, Erweiterungen und Eigenschaften mit `field` wichtig. Für genaue Begriffe einer bestimmten Version verwenden Sie die offizielle Geschichte der Sprache. Vorschaufunktionen werden durch einen separaten Projektparameter aktiviert.

Offizielle Dokumentation: [Anweisungen, Sprachversion und Kompilierungsoptionen – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
