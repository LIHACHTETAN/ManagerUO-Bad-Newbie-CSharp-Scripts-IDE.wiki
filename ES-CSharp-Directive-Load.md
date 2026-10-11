[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# Conexión de salidas .csx

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

La directiva del script carga otro archivo .csx. Para un proyecto normal, utilice Compile o ProjectReference.

## Sintaxis

```csharp
#load "helper.csx"
```

## Una función auxiliar separada

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

Archivo `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## Archivo de configuración

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

Archivo `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
