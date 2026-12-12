[Українська](CSharp-Directives) · [Русский](RU-CSharp-Directives) · [English](EN-CSharp-Directives) · [Deutsch](DE-CSharp-Directives) · [Français](FR-CSharp-Directives) · [Italiano](IT-CSharp-Directives) · [Español](ES-CSharp-Directives) · [繁體中文](ZH-TW-CSharp-Directives) · [日本語](JA-CSharp-Directives) · [한국어](KO-CSharp-Directives)

# Direttive, versione linguistica e opzioni di compilazione

Il compilatore Roslyn 5.9 incluso risolve `LanguageVersion.Latest` in C# 14 per i singoli file `.cs` e `.csx` nel motore. Per i file `.csproj`, il motore usa il valore `LangVersion` valutato dall’SDK per il progetto. Il comando `dotnet run --file` elabora le direttive `#:` dei programmi basati su file. [Funzionalità di C# 14](IT-CSharp-14-Examples) · [Opzioni del compilatore](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-options/)

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Le direttive iniziano con `#` all'inizio della riga: `#if/#elif/#else/#endif`, `#define`, `#undef`, `#region`, `#endregion`, `#warning`, `#error`, `#line`, `#pragma`, `#nullable`. Controllano la compilazione o la diagnostica. `#region` organizza l'editor, ma non crea un ambito.




<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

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

Risultato:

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

Un tipico progetto definisce `TargetFramework`, `LangVersion`, `Nullable`, `AllowUnsafeBlocks` e altre proprietà in `.csproj`. La sintassi è determinata dal compilatore e anche il API disponibile è determinato dalla piattaforma di destinazione e dalle dipendenze.

Tra le caratteristiche moderne di C#, sono importanti le stringhe grezze, le espressioni di raccolta, i costruttori primari, i modelli di elenco, `required`, le capacità di riferimento avanzate, le estensioni e le proprietà con `field`. Per i termini esatti di una versione particolare, utilizzare la storia ufficiale della lingua; le funzionalità di anteprima sono abilitate da un parametro di progetto separato.

Documentazione ufficiale: [Direttive, versione linguistica e opzioni di compilazione - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
