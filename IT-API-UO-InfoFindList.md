[Українська](API-UO-InfoFindList) · [Русский](RU-API-UO-InfoFindList) · [English](EN-API-UO-InfoFindList) · [Deutsch](DE-API-UO-InfoFindList) · [Français](FR-API-UO-InfoFindList) · [Italiano](IT-API-UO-InfoFindList) · [Español](ES-API-UO-InfoFindList) · [繁體中文](ZH-TW-API-UO-InfoFindList) · [日本語](JA-API-UO-InfoFindList) · [한국어](KO-API-UO-InfoFindList)

# UO.InfoFindList

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-infofindlist)

## Firme C#

```csharp
string UO.InfoFindList();
```

## Comportamento e risultato

Il contesto determina la visualizzazione: i comandi della chat grafica aprono una tabella con campi, valori, Ctrl+C e scorrimento. Gli script C# ricevono testo senza finestre o mirino, anche con il gioco aperto. Sono disponibili solo i dati noti al client.

Info e InfoTile senza argomenti attivano il mirino nella chat grafica. In uno script Info() legge l’ultimo oggetto bersaglio o il giocatore; InfoTile() il terreno sotto il giocatore. serial, type e coordinate selezionano un elemento preciso. Il terzo argomento di InfoTile(x,y,map) è la mappa.

## Parametri

Nessun parametro.

Configurare il prefisso in C# Scripts IDE; # è un esempio. Separare i parametri con spazi e racchiudere il testo fra virgolette. id significa serial, type significa graphic. xy x y [z] seleziona il primo oggetto caricato nel punto; type da solo il primo risultato. Il terzo argomento di InfoTile(x,y,map) è la mappa, non Z.

## Comandi chat

```text
#infofindlist
```

## Esempi C# completi

Ogni blocco è un .csx completo. Sostituire serial, tipi e coordinate di esempio. Ordine e argomenti C# nominati seguono la firma.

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

## Chiamate interne

```text
CSharpGameApi.InfoFindList
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.InfoFindList
```

```text
ClassicUOInjectionApiBridge -> BadNewbieInfoReport -> BadNewbieInfoGump
```
