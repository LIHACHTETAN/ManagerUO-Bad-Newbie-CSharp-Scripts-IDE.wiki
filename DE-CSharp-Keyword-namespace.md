[Українська](CSharp-Keyword-namespace) · [Русский](RU-CSharp-Keyword-namespace) · [English](EN-CSharp-Keyword-namespace) · [Deutsch](DE-CSharp-Keyword-namespace) · [Français](FR-CSharp-Keyword-namespace) · [Italiano](IT-CSharp-Keyword-namespace) · [Español](ES-CSharp-Keyword-namespace) · [繁體中文](ZH-TW-CSharp-Keyword-namespace) · [日本語](JA-CSharp-Keyword-namespace) · [한국어](KO-CSharp-Keyword-namespace)

# C#: `namespace`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Organisiert Typen und verhindert Namenskonflikte. Sie können eine block- oder dateibezogene Deklaration verwenden.

## Syntax

```csharp
namespace Name { ... } / namespace Name;
```

## Beispiel 1: Grundform

```csharp
using System; namespace GameTools { public static class Program { public static void Main() { Console.WriteLine(typeof(Program).FullName); } } }
```

## Beispiel 2: eine weitere praktische Form

```csharp
using System; namespace MyTools; public static class Program { public static void Main() { Console.WriteLine(typeof(Program).Namespace); } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/namespace).
