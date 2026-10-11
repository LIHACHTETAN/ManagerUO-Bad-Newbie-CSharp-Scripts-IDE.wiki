[Українська](CSharp-Directive-Load) · [Русский](RU-CSharp-Directive-Load) · [English](EN-CSharp-Directive-Load) · [Deutsch](DE-CSharp-Directive-Load) · [Français](FR-CSharp-Directive-Load) · [Italiano](IT-CSharp-Directive-Load) · [Español](ES-CSharp-Directive-Load) · [繁體中文](ZH-TW-CSharp-Directive-Load) · [日本語](JA-CSharp-Directive-Load) · [한국어](KO-CSharp-Directive-Load)

# Collegamento delle uscite .csx

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

La direttiva script carica un altro file .csx. Per un progetto normale, usa Compila o ProjectReference.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.csx)

Salvare questo esempio separatamente come `Example.csx`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.csx`:

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

`helper.csx`:

```csharp
int Double(int value) => value * 2;
```

Risultato:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
#load "helper.csx"
```

## Una funzione ausiliaria separata

```csharp
#load "helper.csx"
UO.Print(Double(4).ToString());
```

File `helper.csx`:

```csharp
int Double(int value) => value * 2;
```

## File di configurazione

```csharp
#load "settings.csx"
UO.Print($"{ProfileName}:{Limit}");
```

File `settings.csx`:

```csharp
string ProfileName = "Archer";
int Limit = 3;
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
