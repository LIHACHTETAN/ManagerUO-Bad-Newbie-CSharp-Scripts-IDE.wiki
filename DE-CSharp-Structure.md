[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# Programm- und Skriptstruktur

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Ein C#-Programm besteht aus Typdeklarationen, Methoden, Ausdrücken und Operatoren. `using` verbindet den Namensraum; `namespace` organisiert Typen; Die Klasse speichert Daten und Verhalten. Der Methodencode befindet sich in `{ }`, reguläre Anweisungen enden mit `;`.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.csx)

Speichern Sie dieses Beispiel separat als `Example.csx`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.csx`:

```csharp
UO.Print("Ready");
await WaitAsync(10);
UO.Print("Done");
```

Ergebnis:

```text
Ready
Done
```

### Einfaches Beispiel (Program.cs + Minimal.csproj)

Speichern Sie dieses Beispiel separat als `Program.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Program.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("Ready");
```

`Minimal.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <EnableDefaultCompileItems>false</EnableDefaultCompileItems>
  </PropertyGroup>
  <ItemGroup><Compile Include="Program.cs" /></ItemGroup>
</Project>
```

```powershell
dotnet run --project Minimal.csproj
```

Ergebnis (Minimal.csproj):

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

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

<!-- CSharp-ENTRY-START -->
In gewöhnlichem `.cs`- oder `.csproj`-Code hat `Main` beziehungsweise der Code auf oberster Ebene Vorrang, auch wenn die Assembly `ICSharpScript` enthält. Ohne ausführbaren Einstiegspunkt ist genau eine öffentliche, nicht abstrakte `ICSharpScript`-Klasse mit öffentlichem parameterlosem Konstruktor erforderlich. Auf die Spiel-API greifen Sie über einen übergebenen Kontext oder `CSharpScriptContext.Current` zu; eine nicht deklarierte globale Variable `UO` ist nicht verfügbar.
<!-- CSharp-ENTRY-END -->
