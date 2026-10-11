[Українська](CSharp-Keyword-namespace) · [Русский](RU-CSharp-Keyword-namespace) · [English](EN-CSharp-Keyword-namespace) · [Deutsch](DE-CSharp-Keyword-namespace) · [Français](FR-CSharp-Keyword-namespace) · [Italiano](IT-CSharp-Keyword-namespace) · [Español](ES-CSharp-Keyword-namespace) · [繁體中文](ZH-TW-CSharp-Keyword-namespace) · [日本語](JA-CSharp-Keyword-namespace) · [한국어](KO-CSharp-Keyword-namespace)

# C#: `namespace`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Організує типи та запобігає конфліктам імен. Можна використати блок або file-scoped оголошення.

## Синтаксис

```csharp
namespace Name { ... } / namespace Name;
```

## Приклад 1: базова форма

```csharp
using System; namespace GameTools { public static class Program { public static void Main() { Console.WriteLine(typeof(Program).FullName); } } }
```

## Приклад 2: інша практична форма

```csharp
using System; namespace MyTools; public static class Program { public static void Main() { Console.WriteLine(typeof(Program).Namespace); } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/namespace).
