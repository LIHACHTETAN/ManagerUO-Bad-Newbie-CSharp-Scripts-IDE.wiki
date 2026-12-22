[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# Stato di esecuzione e impostazioni di gioco — 3

[Home](IT-Home) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

[1](IT-UO-Topic-gameplay-settings) · [2](IT-UO-Topic-gameplay-settings-Part-2) · [3](IT-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) — selezione del file iniziale.
- [UO.KeepGumpOpen](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) — mantenimento di una finestra di gioco aperta.
- [UO.CommandPrefix](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) — prefisso dei comandi in chat.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### Firme C#

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — selezione del file iniziale.

<a name="uo-autoloadfile-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `path` | `string` | Nome di un file esistente e supportato nella cartella Autoload della sessione. Il selettore del gestore convalida e salva la scelta senza eseguire o riavviare il file. |

Nessun parametro. → getter.

<a name="uo-autoloadfile-returns"></a>
### Valore restituito

`string` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### Ambito

Questa è un’impostazione condivisa dell’host per il personaggio o la sessione corrente, un’eccezione esplicita alle impostazioni locali di esecuzione. Script e chat modificano la stessa configurazione convalidata.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autoloadfile-behavior"></a>
### Comportamento reale

Sono supportati file esistenti `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` nello spazio Autoload del gestore. La selezione salva la scelta iniziale senza riavviare script attivi. Un file assente genera un errore.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### Firme C#

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### Scopo

mantenimento di una finestra di gioco aperta.

<a name="uo-keepgumpopen-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `selector` | `object` | `"last"` seleziona l’ultimo gump del server oppure l’ultimo contenitore logico se non esiste un gump. `"all"` include tutte le finestre pertinenti; un numero diverso da zero indica un ID gump o il serial di un contenitore. Una finestra sconosciuta genera un errore. |
| `enabled` | `bool` | `true` blocca soltanto la chiusura automatica locale dovuta alla distanza; `false` la ripristina. Se omesso, l’argomento vale `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### Valore restituito

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### Ambito

La politica appartiene alla sessione e a finestre concrete del server, non al Profile grafico. Rimane dopo la fine dello script e il distacco della GUI; il comando corrispondente, la chiusura della finestra o la reimpostazione del mondo la rimuove.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-keepgumpopen-behavior"></a>
### Comportamento reale

La politica logica delle finestre della sessione controlla le reali verifiche locali di distanza. `all` comprende anche finestre pertinenti successive; false per una finestra può creare un’eccezione ad all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Chiusure del server, eliminazioni degli oggetti e chiusure esplicite dell’utente restano valide. Una finestra conservata non autorizza azioni o contenuti aggiornati contro le regole del server.

<a name="uo-keepgumpopen-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

---

<a name="uo-commandprefix"></a>
## UO.CommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="uo-commandprefix-signatures"></a>
### Firme C#

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="uo-commandprefix-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — prefisso dei comandi in chat.

<a name="uo-commandprefix-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `string` | Da 1 a 8 caratteri, non soltanto spazi, senza CR/LF/TAB. Il nuovo prefisso vale dal prossimo messaggio della chat. |

Nessun parametro. → getter.

<a name="uo-commandprefix-returns"></a>
### Valore restituito

`string` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `","`.

<a name="uo-commandprefix-ownership"></a>
### Ambito

Questa è un’impostazione condivisa dell’host per il personaggio o la sessione corrente, un’eccezione esplicita alle impostazioni locali di esecuzione. Script e chat modificano la stessa configurazione convalidata.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-commandprefix-behavior"></a>
### Comportamento reale

Il prefisso seleziona il parser esistente della chat. La modifica non invia discorsi al server e non trasforma testo normale in codice C#.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-commandprefix-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="uo-commandprefix-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="uo-commandprefix-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
