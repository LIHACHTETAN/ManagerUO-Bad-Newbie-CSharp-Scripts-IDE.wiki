[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-infogumps)

## C#-Signaturen

```csharp
string UO.InfoGumps();
string UO.InfoGumps(object? gump);
```

## Verhalten und Ergebnis

Der Aufruf bestimmt die Anzeige: Befehle im grafischen Chat öffnen eine Tabelle mit Feldern, Werten, Ctrl+C und Scrollen. Normale C#-Skripte erhalten Berichtstext ohne Fenster oder Zielcursor, auch bei offenem Spielfenster. Verfügbar sind nur dem Client bekannte Daten.

InfoGump() liest das letzte aktive Serverdialog- oder Clientfenster. ID oder Index wählt ein Fenster; last, LastGump und Last Gump bedeuten das letzte. InfoGumps liefert die Liste ohne Inspektorfenster. Nur grafische Befehle öffnen die Tabelle.

## Parameter

- `gump` — Serverfenster-ID oder Index; -1 wählt das letzte aktive.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

## Chatbefehle

```text
#infogumps
```

## Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Print(UO.InfoGumps());
```

### 2

```csharp
string report = UO.InfoGumps(0x12345678);
UO.Print(report);
```

### 3

```csharp
string ReadAllWindows() => UO.InfoGumps();
UO.Print(ReadAllWindows());
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoGumps());
    }
}
```

## Interne Aufrufe

```text
CSharpGameApi.InfoGumps
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGumps
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
