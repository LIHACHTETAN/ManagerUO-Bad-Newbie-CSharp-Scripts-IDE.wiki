[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# Stato di esecuzione e impostazioni di gioco — 3

[Home](IT-Home) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

[1](IT-UO-Topic-gameplay-settings) · [2](IT-UO-Topic-gameplay-settings-Part-2) · [3](IT-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](#uoautoloadfile) — selezione del file iniziale.
- [UO.KeepGumpOpen](#uokeepgumpopen) — mantenimento di una finestra di gioco aperta.
- [UO.YokoAutoloadFile](#uoyokoautoloadfile) — selezione del file iniziale.
- [UO.YokoCommandPrefix](#uoyokocommandprefix) — prefisso dei comandi in chat.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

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

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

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

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.YokoAutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen)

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

<a name="uo-yokoautoloadfile"></a>
## UO.YokoAutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

<a name="uo-yokoautoloadfile-signatures"></a>
### Firme C#

```csharp
string UO.YokoAutoloadFile();
void UO.YokoAutoloadFile(string path);
```

<a name="uo-yokoautoloadfile-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — selezione del file iniziale.

<a name="uo-yokoautoloadfile-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `path` | `string` | Nome di un file esistente e supportato nella cartella Autoload della sessione. Il selettore del gestore convalida e salva la scelta senza eseguire o riavviare il file. |

Nessun parametro. → getter.

<a name="uo-yokoautoloadfile-returns"></a>
### Valore restituito

`string` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `"autoload.csx"`.

<a name="uo-yokoautoloadfile-ownership"></a>
### Ambito

Questa è un’impostazione condivisa dell’host per il personaggio o la sessione corrente, un’eccezione esplicita alle impostazioni locali di esecuzione. Script e chat modificano la stessa configurazione convalidata.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-yokoautoloadfile-behavior"></a>
### Comportamento reale

Sono supportati file esistenti `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` nello spazio Autoload del gestore. La selezione salva la scelta iniziale senza riavviare script attivi. Un file assente genera un errore.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-yokoautoloadfile-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
string selected = UO.YokoAutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.YokoAutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.YokoAutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.YokoAutoloadFile());
}
```

<a name="uo-yokoautoloadfile-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,YokoAutoloadFile
,YokoAutoloadFile "Autoload.csx"
```

<a name="uo-yokoautoloadfile-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoloadFile](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

---

<a name="uo-yokocommandprefix"></a>
## UO.YokoCommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix)

<a name="uo-yokocommandprefix-signatures"></a>
### Firme C#

```csharp
string UO.YokoCommandPrefix();
void UO.YokoCommandPrefix(string value);
```

<a name="uo-yokocommandprefix-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — prefisso dei comandi in chat.

<a name="uo-yokocommandprefix-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `string` | Da 1 a 8 caratteri, non soltanto spazi, senza CR/LF/TAB. Il nuovo prefisso vale dal prossimo messaggio della chat. |

Nessun parametro. → getter.

<a name="uo-yokocommandprefix-returns"></a>
### Valore restituito

`string` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `","`.

<a name="uo-yokocommandprefix-ownership"></a>
### Ambito

Questa è un’impostazione condivisa dell’host per il personaggio o la sessione corrente, un’eccezione esplicita alle impostazioni locali di esecuzione. Script e chat modificano la stessa configurazione convalidata.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-yokocommandprefix-behavior"></a>
### Comportamento reale

Il prefisso seleziona il parser esistente della chat. La modifica non invia discorsi al server e non trasforma testo normale in codice C#.

`Profile.YokoCommandPrefix → YokoInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-yokocommandprefix-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
string prefix = UO.YokoCommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.YokoCommandPrefix();
try
{
    UO.YokoCommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.YokoCommandPrefix());
}
finally
{
    UO.YokoCommandPrefix(previous);
}
```

<a name="uo-yokocommandprefix-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,YokoCommandPrefix
,YokoCommandPrefix "!"
```

<a name="uo-yokocommandprefix-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
