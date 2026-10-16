[Українська](API-UO-InfoGump) · [Русский](RU-API-UO-InfoGump) · [English](EN-API-UO-InfoGump) · [Deutsch](DE-API-UO-InfoGump) · [Français](FR-API-UO-InfoGump) · [Italiano](IT-API-UO-InfoGump) · [Español](ES-API-UO-InfoGump) · [繁體中文](ZH-TW-API-UO-InfoGump) · [日本語](JA-API-UO-InfoGump) · [한국어](KO-API-UO-InfoGump)

# UO.InfoGump

## Firme C#

```csharp
string UO.InfoGump();
string UO.InfoGump(object? gump);
```

## Comportamento e risultato

Le query Info restituiscono dati allo script e, con la finestra di gioco collegata, aprono anche una tabella con campi e valori separati, divisori, selezione, Ctrl+C e scorrimento. Senza renderer non vengono creati controlli grafici. Sono disponibili soltanto dati noti al client.

InfoGump() e InfoGump last / Info Gump Last Gump leggono l’ultima finestra server attiva. Un ID seleziona una finestra precisa. L’ispettore non sostituisce l’ultimo gump server. InfoGumps restituisce l’elenco e lo mostra quando il renderer è collegato.

## Parametri

- `gump` — ID o indice finestra server; -1 seleziona l’ultima attiva.

Configurare il prefisso in C# Scripts IDE; # è un esempio. Separare i parametri con spazi e racchiudere il testo fra virgolette. id significa serial, type significa graphic. xy x y [z] seleziona il primo oggetto caricato nel punto; type da solo il primo risultato. Il terzo argomento di InfoTile(x,y,map) è la mappa, non Z.

## Comandi chat

```text
#infogump
#infogump last
#info gump last gump
#infogump 0x12345678
```

## Esempi C# completi

Ogni blocco è un .csx completo. Sostituire serial, tipi e coordinate di esempio. Ordine e argomenti C# nominati seguono la firma.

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

## Chiamate interne

```text
CSharpGameApi.InfoGump
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoGump
```

```text
ClassicUOInjectionApiBridge -> YokoInfoReport -> YokoInfoGump
```
