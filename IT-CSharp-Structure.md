[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# Struttura del programma e dello script

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

Un programma C# è costituito da dichiarazioni di tipo, metodi, espressioni e operatori. `using` collega lo spazio dei nomi; `namespace` organizza i tipi; la classe memorizza dati e comportamenti. Il codice del metodo si trova all'interno di `{ }`, le istruzioni regolari terminano con `;`.

## Scenario semplice .csx

Lo script incorporato riceve `UO`, `Args`, `Cancellation` e `WaitAsync`. Le istruzioni vengono eseguite dall'alto verso il basso. La classe `Program` non è necessaria.

```csharp
string message = "Script started";
UO.Print(message);
await WaitAsync(100);
UO.Print($"X={UO.GetX()}, Y={UO.GetY()}");
```

## Script con funzioni personalizzate

Dichiarare una funzione non la esegue di per sé. La chiamata `ReportPosition()` viene fatta dal suo corpo.

```csharp
void ReportPosition()
{
    int x = UO.GetX();
    int y = UO.GetY();
    UO.Print($"Position: {x}, {y}");
}

ReportPosition();
await WaitAsync(100);
ReportPosition();
```

## Programma normale .cs

In un progetto tipico, il punto di ingresso è `Main` o il codice di livello superiore. Spazi dei nomi, file multipli e librerie personalizzate sono progettati come un progetto C# standard.

```csharp
// PROJECT-EXAMPLE
using System;

namespace UserTools;

internal static class Program
{
    private static int Main(string[] args)
    {
        Console.WriteLine(args.Length > 0 ? args[0] : "Ready");
        return 0;
    }
}
```

## Il dossier di progetto

`.csproj` descrive la piattaforma di destinazione, le origini, le dipendenze e le opzioni di compilazione. `.cs` memorizza il codice. `.csx` denota uno script per un'esecuzione con script. La modifica dell'estensione non modifica automaticamente la struttura o il punto di ingresso del programma.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

Struttura tipica: `MyScript.csproj`, `Program.cs`, `Models/`, `Services/`. In uno scenario piccolo, è sufficiente un `.csx`. Nella classe gaming, API viene passato esplicitamente attraverso un parametro o un campo; un progetto regolare arbitrario non riceve da solo un `UO` globale.

Documentazione ufficiale: [Struttura del programma e degli script - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
