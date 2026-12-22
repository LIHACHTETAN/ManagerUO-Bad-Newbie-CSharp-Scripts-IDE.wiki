[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-infofindlist)

## C#-Signaturen

```csharp
string UO.InfoFindList();
```

## Verhalten und Ergebnis

Der Aufruf bestimmt die Anzeige: Befehle im grafischen Chat öffnen eine Tabelle mit Feldern, Werten, Ctrl+C und Scrollen. Normale C#-Skripte erhalten Berichtstext ohne Fenster oder Zielcursor, auch bei offenem Spielfenster. Verfügbar sind nur dem Client bekannte Daten.

Info und InfoTile ohne Argumente starten im grafischen Chat eine Zielauswahl. Im Skript liest Info() das letzte Objektziel oder den Spieler; InfoTile() den Boden unter dem Spieler. serial, type und Koordinaten wählen gezielt aus. Das dritte Argument von InfoTile(x,y,map) ist die Karte.

## Parameter

Keine Parameter.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

## Chatbefehle

```text
#infofindlist
```

## Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Print(UO.InfoFindList());
```

### 2

```csharp
string ReadDefinitions() => UO.InfoFindList();
UO.Print(ReadDefinitions());
```

### 3

```csharp
string report = UO.InfoFindList();
foreach (string line in report.Split('\n'))
    UO.Print(line);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Print(api.InfoFindList());
    }
}
```

## Interne Aufrufe

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
