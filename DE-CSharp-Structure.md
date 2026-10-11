[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# Programm- und Skriptstruktur

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Ein C#-Programm besteht aus Typdeklarationen, Methoden, Ausdrücken und Operatoren. `using` verbindet den Namensraum; `namespace` organisiert Typen; Die Klasse speichert Daten und Verhalten. Der Methodencode befindet sich in `{ }`, reguläre Anweisungen enden mit `;`.

## Einfaches Szenario .csx

Das eingebettete Skript empfängt `UO`, `Args`, `Cancellation` und `WaitAsync`. Die Anweisungen werden von oben nach unten ausgeführt. Klasse `Program` wird nicht benötigt.

```csharp
string message = "Script started";
UO.Print(message);
await WaitAsync(100);
UO.Print($"X={UO.GetX()}, Y={UO.GetY()}");
```

## Skript mit benutzerdefinierten Funktionen

Durch die Deklaration einer Funktion wird diese nicht selbst ausgeführt. Der Ruf `ReportPosition()` wird von ihrem Körper gemacht.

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

## Normales Programm .cs

In einem typischen Projekt ist der Einstiegspunkt `Main` oder Code der obersten Ebene. Namespaces, mehrere Dateien und benutzerdefinierte Bibliotheken sind als Standard-C#-Projekt konzipiert.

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

## Projektdatei

`.csproj` beschreibt die Zielplattform, Quellen, Abhängigkeiten und Kompilierungsoptionen. `.cs` speichert den Code. `.csx` bezeichnet ein Skript für einen Skriptlauf. Das Ändern der Erweiterung führt nicht automatisch zu einer Änderung der Struktur oder des Einstiegspunkts des Programms.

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

Typische Struktur: `MyScript.csproj`, `Program.cs`, `Models/`, `Services/`. In einem kleinen Szenario reicht ein `.csx`. In der Gaming-Klasse wird API explizit über einen Parameter oder ein Feld übergeben; Ein beliebiges reguläres Projekt erhält von sich aus kein globales `UO`.

Offizielle Dokumentation: [Programm- und Skriptstruktur – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
