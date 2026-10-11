[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# Connecting .csx outputs

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

The script directive loads another .csx file. For a regular project, use Compile or ProjectReference.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.csx)

Save this example separately as `Example.csx`. Run it independently of the other examples on this page.

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

Result:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#load "helper.csx"
```

## A separate auxiliary function

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

File `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## Configuration file

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

File `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
