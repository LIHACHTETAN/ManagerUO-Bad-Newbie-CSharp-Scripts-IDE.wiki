[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

## C#-Signaturen

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

## Verhalten und Ergebnis

Info-Abfragen geben Daten an das Skript zurück und öffnen bei vorhandenem Spielfenster zusätzlich eine Tabelle mit getrennten Feldern und Werten, Trennlinien, Auswahl, Ctrl+C und Scrollen. Ohne Renderer werden keine Fenster erstellt. Nur dem Client bekannte Daten sind verfügbar.

InfoGump() sowie InfoGump last / Info Gump Last Gump lesen das letzte aktive Serverfenster. Eine ID wählt ein bestimmtes Fenster. Der Inspektor ersetzt das letzte Server-gump nicht. InfoGumps liefert die Liste und öffnet bei angehängtem Renderer ihre Tabelle.

## Parameter

- `gump` — Serverfenster-ID oder Index; -1 wählt das letzte aktive.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

## Chatbefehle

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

## Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
string report = UO.InfoGump();
UO.Print(report);
```

### 2

```csharp
UO.Print(UO.InfoGump(0x12345678));
```

### 3

```csharp
string ReadLatestWindow() => UO.InfoGump();
UO.Print(ReadLatestWindow());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.InfoGump();
        api.Print(report);
    }
}
```

## Interne Aufrufe

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
