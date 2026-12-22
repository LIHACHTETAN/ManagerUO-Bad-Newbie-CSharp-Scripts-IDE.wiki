[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-infocolor)

## C#-Signaturen

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## Verhalten und Ergebnis

Der Aufruf bestimmt die Anzeige: Befehle im grafischen Chat öffnen eine Tabelle mit Feldern, Werten, Ctrl+C und Scrollen. Normale C#-Skripte erhalten Berichtstext ohne Fenster oder Zielcursor, auch bei offenem Spielfenster. Verfügbar sind nur dem Client bekannte Daten.

Im Spielchat und als belegter Befehl aktiviert `InfoColor` ohne Argumente die Zielauswahl. Wähle einen Gegenstand oder eine Figur, um die Farbe anzuzeigen. Escape bricht die Auswahl ab. Mit `serial` öffnet sich der Bericht sofort. In einem normalen C#-Skript liest `UO.InfoColor()` die Farbe des letzten Ziels.

## Parameter

- `serial` — Seriennummer des Objekts oder gespeicherter Alias.

Das Präfix wird in C# Scripts IDE festgelegt. In den Beispielen steht `#` für das gewählte Präfix.

## Chatbefehle

```text
#infocolor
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
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
