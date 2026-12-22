<a name="uo-singleprocedureperfile"></a>
# UO.SingleProcedurePerFile

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-singleprocedureperfile)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
## Firme C#

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
## Scopo

Leggere senza argomenti; modificare con un argomento — esecuzione sequenziale delle procedure di un file.

<a name="uo-singleprocedureperfile-parameters"></a>
## Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-singleprocedureperfile-returns"></a>
## Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
## Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

Queste opzioni API appartengono al contesto di esecuzione dello script. Le tre caselle dell’interfaccia seguono [regole di avvio di AutoLoad](IT-AutoLoad-and-Macros#autoload-launch-rules) separate.

<a name="uo-singleprocedureperfile-behavior"></a>
## Comportamento reale

Le procedure gestite di un file usano una coda di ammissione annullabile. L’attesa non blocca il thread del gioco. Le normali chiamate dirette di metodi C# restano normali chiamate.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
## Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
## Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
## Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)
