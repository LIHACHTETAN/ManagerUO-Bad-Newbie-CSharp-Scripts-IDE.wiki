[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# Bibliotheken, Projekte und NuGet

[Bibliotheken der C#-Engine](DE-CSharp-Engine-Libraries)

[Handbuch C#](DE-CSharp-Language-Manual) · [Beispiele UO](DE-Runtime-API-Alphabetical-Index)

Bibliothek `.dll` enthält kompilierte Typen. Ein reguläres `.csproj` kann auf ein anderes Projekt, eine lokale Bibliothek oder ein NuGet-Paket verweisen. `using` verbindet die Namen, fügt aber nicht die fehlende Assembly hinzu; Die Abhängigkeit muss dem Compiler beim Start zur Verfügung stehen.




<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(System.Math.Abs(-3));
```

Ergebnis:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```xml
<ItemGroup>
  <ProjectReference Include="../Shared/Shared.csproj" />
  <Reference Include="LocalLibrary">
    <HintPath>lib/LocalLibrary.dll</HintPath>
  </Reference>
</ItemGroup>
```

In einem Standardprojekt wird die NuGet-Abhängigkeit als `PackageReference` mit der ausgewählten Version deklariert. `dotnet restore` stellt Pakete wieder her, `dotnet build` kompiliert das Projekt. Um mit `.csproj` arbeiten zu können, benötigen Sie SDK; reguläre Laufzeit und SDK lösen verschiedene Probleme.

Für das `.csx`-Skript gibt es `#r`-Anweisungen für die Assembly-Referenz und `#load` für das Quellskript, sofern vom Host konfiguriert. Die Verbindungsmethode für das Spiel API und den Benutzerprojekt-Eingabepunkt werden in den IDE-Vorlagen separat beschrieben. Erstellen Sie kein zweites unabhängiges Spielsitzungsobjekt innerhalb der Bibliothek.

Offizielle Dokumentation: [Bibliotheken, Projekte und NuGet – Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
