[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# .csx-Ausgänge anschließen

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Die Skriptanweisung lädt eine weitere .csx-Datei. Für ein reguläres Projekt verwenden Sie Compile oder ProjectReference.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.csx)

Speichern Sie dieses Beispiel separat als `Example.csx`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#load "helper.csx"
```

## Eine separate Hilfsfunktion

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

Datei `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## Konfigurationsdatei

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

Datei `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
