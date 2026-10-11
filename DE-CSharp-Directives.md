[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Direktiven, Sprachversion und Kompilierungsoptionen

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Direktiven beginnen mit `#` am Anfang der Zeile: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Sie steuern die Kompilierung oder Diagnose. `#region` organisiert den Editor, erstellt aber keinen Bereich.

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
