[Українська](CSharp-Keyword-namespace) · [Русский](RU-CSharp-Keyword-namespace) · [English](EN-CSharp-Keyword-namespace) · [Deutsch](DE-CSharp-Keyword-namespace) · [Français](FR-CSharp-Keyword-namespace) · [Italiano](IT-CSharp-Keyword-namespace) · [Español](ES-CSharp-Keyword-namespace) · [繁體中文](ZH-TW-CSharp-Keyword-namespace) · [日本語](JA-CSharp-Keyword-namespace) · [한국어](KO-CSharp-Keyword-namespace)

# C#: `namespace`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Organizes types and prevents name conflicts. You can use a block or file-scoped declaration.

## Syntax

```csharp
namespace Name { ... } / namespace Name;
```

## Example 1: simple form

```csharp
using System; namespace GameTools { public static class Program { public static void Main() { Console.WriteLine(typeof(Program).FullName); } } }
```

## Example 2: another practical form

```csharp
using System; namespace MyTools; public static class Program { public static void Main() { Console.WriteLine(typeof(Program).Namespace); } }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/namespace).
