[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

## Firme C#

```csharp
string UO.Info();
string UO.Info(object? serial);
string UO.Info(object? type, object? x, object? y);
string UO.Info(object? type, object? x, object? y, object? z);
```

## Comportamento e risultato

Le query Info restituiscono dati allo script e, con la finestra di gioco collegata, aprono anche una tabella con campi e valori separati, divisori, selezione, Ctrl+C e scorrimento. Senza renderer non vengono creati controlli grafici. Sono disponibili soltanto dati noti al client.

Info analizza oggetti o personaggi; InfoTile terreno e statici; InfoGump una finestra server; InfoGumps tutte le finestre server attive. Senza argomenti Info e InfoTile richiedono un bersaglio grafico. Senza finestra indicare serial o coordinate; il testo senza argomenti è l’invito al bersaglio.

## Parametri

- `serial` — Seriale oggetto o alias salvato.
- `type` — ID grafico; -1 accetta qualsiasi tipo nella posizione.
- `x` — Coordinata X del mondo.
- `y` — Coordinata Y del mondo.
- `z` — Altezza Z; la forma breve usa 0.

Configurare il prefisso in C# Scripts IDE; # è un esempio. Separare i parametri con spazi e racchiudere il testo fra virgolette. id significa serial, type significa graphic. xy x y [z] seleziona il primo oggetto caricato nel punto; type da solo il primo risultato. Il terzo argomento di InfoTile(x,y,map) è la mappa, non Z.

## Comandi chat

```text
#info
#UO.Info id 0x40001234
#info type 0x0EED
#info xy 1450 1690
#info type 0x0EED xy 1450 1690 0
```

## Esempi C# completi

Ogni blocco è un .csx completo. Sostituire serial, tipi e coordinate di esempio. Ordine e argomenti C# nominati seguono la firma.

### 1

```csharp
string report = UO.Info(0x40001234);
UO.Print(report);
```

### 2

```csharp
string InspectSelf() => UO.Info("self");
UO.Print(InspectSelf());
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
{
    string report = UO.Info(serial);
    UO.Print(report);
}
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        string report = api.Info(0x40001234);
        api.Print(report);
    }
}
```

## Chiamate interne

```text
CSharpGameApi.Info
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Info
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
