[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

## C#-Signaturen

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

Info untersucht Gegenstände oder Charaktere; InfoTile Land und Statics; InfoGump ein Serverfenster; InfoGumps alle aktiven Serverfenster. Info und InfoTile ohne Argumente bieten im Spielfenster ein Ziel an. Ohne Fenster sind serial oder Koordinaten erforderlich; der Rückgabetext ohne Argumente ist die Zielaufforderung.

## Parameter

- `serial` — Seriennummer des Objekts oder gespeicherter Alias.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

## Chatbefehle

```text
#infocolor 0x40001234
```

## Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Print(UO.InfoColor(0x40001234));
```

### 2

```csharp
string report = UO.InfoColor();
UO.Print(report);
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Print(UO.InfoColor(serial));
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoColor(0x40001234));
    }
}
```

## Interne Aufrufe

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
