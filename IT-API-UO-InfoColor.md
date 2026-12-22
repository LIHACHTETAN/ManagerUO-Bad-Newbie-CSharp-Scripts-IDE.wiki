[Українська](API-UO-InfoColor) · [Русский](RU-API-UO-InfoColor) · [English](EN-API-UO-InfoColor) · [Deutsch](DE-API-UO-InfoColor) · [Français](FR-API-UO-InfoColor) · [Italiano](IT-API-UO-InfoColor) · [Español](ES-API-UO-InfoColor) · [繁體中文](ZH-TW-API-UO-InfoColor) · [日本語](JA-API-UO-InfoColor) · [한국어](KO-API-UO-InfoColor)

# UO.InfoColor

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-infocolor)

## Firme C#

```csharp
string UO.InfoColor();
string UO.InfoColor(object? serial);
```

## Comportamento e risultato

Il contesto determina la visualizzazione: i comandi della chat grafica aprono una tabella con campi, valori, Ctrl+C e scorrimento. Gli script C# ricevono testo senza finestre o mirino, anche con il gioco aperto. Sono disponibili solo i dati noti al client.

Nella chat di gioco o come comando associato a un tasto, `InfoColor` senza argomenti attiva il mirino. Seleziona un oggetto o un personaggio per visualizzarne il colore. Esc annulla la selezione. Con `serial`, il resoconto si apre subito. In uno script C# ordinario, `UO.InfoColor()` legge il colore dell’ultimo bersaglio.

## Parametri

- `serial` — Seriale oggetto o alias salvato.

Configura il prefisso in C# Scripts IDE. Negli esempi `#` rappresenta il prefisso scelto.

## Comandi chat

```text
#infocolor
#infocolor 0x40001234
```

## Esempi C# completi

Ogni blocco è un .csx completo. Sostituire serial, tipi e coordinate di esempio. Ordine e argomenti C# nominati seguono la firma.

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

## Chiamate interne

```text
CSharpGameApi.InfoColor
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoColor
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
