[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# Stato di esecuzione e impostazioni di gioco — 2

[Home](IT-Home) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

[1](IT-UO-Topic-gameplay-settings) · [2](IT-UO-Topic-gameplay-settings-Part-2) · [3](IT-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — ritardo degli acquisti automatici.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — acquisto automatico.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — elenchi di regole di acquisto.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — regole di acquisto.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — borsa di destinazione del bottino.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — ritardo di raccolta del bottino.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — raccolta automatica del bottino.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — raccolta da terra.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — elenchi di regole del bottino.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — raggio di raccolta.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — regole del bottino.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — ritardo delle vendite automatiche.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — vendita automatica.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — elenchi di regole di vendita.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — regole di vendita.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### Firme C#

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — ritardo degli acquisti automatici.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | ritardo degli acquisti automatici. millisecondi. Il valore è limitato a 0…65535. |

Nessun parametro. → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuydelay-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### Firme C#

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — acquisto automatico.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.BackNewbieAutoBuyEnabled();
UO.Print("BackNewbieAutoBuyEnabled: " + current);
```

```csharp
UO.BackNewbieAutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.BackNewbieAutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautobuyenabled-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — elenchi di regole di acquisto.

<a name="uo-backnewbieautobuylists-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### Valore restituito

`GameplayRuleList[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuylists-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-backnewbieautobuylists-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `Id` / `id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Enabled` / `enabled` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |


<a name="uo-backnewbieautobuylists-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
foreach (var list in UO.BackNewbieAutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoBuyLists().Length);
```

<a name="uo-backnewbieautobuylists-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — regole di acquisto.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### Valore restituito

`GameplayItemRule[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyrules-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-backnewbieautobuyrules-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Graphic` / `graphic` | `ushort` | Grafica/tipo esatto dell’oggetto, 0…65535, non il serial. |
| `Hue` / `hue` | `ushort` | Colore esatto 0…65535 se AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accetta qualsiasi colore. |
| `Amount` / `amount` | `ushort` | 0 indica l’intera pila disponibile, altrimenti un limite di quantità. Dal venditore il limite copre le righe di questa regola nella stessa offerta. |
| `MaxPrice` / `max_price` | `uint` | Prezzo unitario massimo nell’offerta del venditore; 0 significa illimitato. Non usato per il bottino. |
| `MatchName` / `match_name` | `string` | Parte facoltativa del nome senza distinzione tra maiuscole e minuscole; vuoto accetta ogni nome. |
| `Enabled` / `enabled` | `bool` | La regola si applica solo con true e con Enabled=true anche nel relativo elenco. |


<a name="uo-backnewbieautobuyrules-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.BackNewbieAutoBuyRules().Length);
```

<a name="uo-backnewbieautobuyrules-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### Firme C#

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — borsa di destinazione del bottino.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `uint` | Serial di un contenitore caricato; `0` indica lo zaino attuale. Impostare una borsa sconosciuta o non adatta non la rende accessibile. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### Valore restituito

`uint` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
uint current = UO.BackNewbieAutoLootBagSerial();
UO.Print("BackNewbieAutoLootBagSerial: " + current);
```

```csharp
UO.BackNewbieAutoLootBagSerial(0u);
uint configuredBag = UO.BackNewbieAutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-backnewbieautolootbagserial-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### Firme C#

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — ritardo di raccolta del bottino.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | ritardo di raccolta del bottino. millisecondi. Il valore è limitato a 0…10000. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootdelay-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### Firme C#

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — raccolta automatica del bottino.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootenabled-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.BackNewbieAutoLootEnabled();
UO.Print("BackNewbieAutoLootEnabled: " + current);
```

```csharp
UO.BackNewbieAutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.BackNewbieAutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautolootenabled-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### Firme C#

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — raccolta da terra.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootfromground-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.BackNewbieAutoLootFromGround();
UO.Print("BackNewbieAutoLootFromGround: " + current);
```

```csharp
UO.BackNewbieAutoLootFromGround(true);
UO.BackNewbieAutoLootRange(2);
UO.Print("Ground sources: " + UO.BackNewbieAutoLootFromGround());
```

<a name="uo-backnewbieautolootfromground-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — elenchi di regole del bottino.

<a name="uo-backnewbieautolootlists-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### Valore restituito

`GameplayRuleList[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootlists-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-backnewbieautolootlists-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `Id` / `id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Enabled` / `enabled` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |


<a name="uo-backnewbieautolootlists-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
foreach (var list in UO.BackNewbieAutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoLootLists().Length);
```

<a name="uo-backnewbieautolootlists-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### Firme C#

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — raggio di raccolta.

<a name="uo-backnewbieautolootrange-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | raggio di raccolta. caselle del mondo. Il valore è limitato a 0…30. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrange-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — regole del bottino.

<a name="uo-backnewbieautolootrules-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### Valore restituito

`GameplayItemRule[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrules-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-backnewbieautolootrules-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Graphic` / `graphic` | `ushort` | Grafica/tipo esatto dell’oggetto, 0…65535, non il serial. |
| `Hue` / `hue` | `ushort` | Colore esatto 0…65535 se AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accetta qualsiasi colore. |
| `Amount` / `amount` | `ushort` | 0 indica l’intera pila disponibile, altrimenti un limite di quantità. Dal venditore il limite copre le righe di questa regola nella stessa offerta. |
| `MaxPrice` / `max_price` | `uint` | Prezzo unitario massimo nell’offerta del venditore; 0 significa illimitato. Non usato per il bottino. |
| `MatchName` / `match_name` | `string` | Parte facoltativa del nome senza distinzione tra maiuscole e minuscole; vuoto accetta ogni nome. |
| `Enabled` / `enabled` | `bool` | La regola si applica solo con true e con Enabled=true anche nel relativo elenco. |


<a name="uo-backnewbieautolootrules-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.BackNewbieAutoLootRules().Length);
```

<a name="uo-backnewbieautolootrules-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### Firme C#

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — ritardo delle vendite automatiche.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | ritardo delle vendite automatiche. millisecondi. Il valore è limitato a 0…65535. |

Nessun parametro. → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselldelay-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### Firme C#

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — vendita automatica.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellenabled-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.BackNewbieAutoSellEnabled();
UO.Print("BackNewbieAutoSellEnabled: " + current);
```

```csharp
UO.BackNewbieAutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.BackNewbieAutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautosellenabled-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — elenchi di regole di vendita.

<a name="uo-backnewbieautoselllists-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### Valore restituito

`GameplayRuleList[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselllists-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-backnewbieautoselllists-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `Id` / `id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Enabled` / `enabled` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |


<a name="uo-backnewbieautoselllists-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
foreach (var list in UO.BackNewbieAutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoSellLists().Length);
```

<a name="uo-backnewbieautoselllists-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — regole di vendita.

<a name="uo-backnewbieautosellrules-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### Valore restituito

`GameplayItemRule[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellrules-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-backnewbieautosellrules-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Graphic` / `graphic` | `ushort` | Grafica/tipo esatto dell’oggetto, 0…65535, non il serial. |
| `Hue` / `hue` | `ushort` | Colore esatto 0…65535 se AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true accetta qualsiasi colore. |
| `Amount` / `amount` | `ushort` | 0 indica l’intera pila disponibile, altrimenti un limite di quantità. Dal venditore il limite copre le righe di questa regola nella stessa offerta. |
| `MaxPrice` / `max_price` | `uint` | Prezzo unitario massimo nell’offerta del venditore; 0 significa illimitato. Non usato per il bottino. |
| `MatchName` / `match_name` | `string` | Parte facoltativa del nome senza distinzione tra maiuscole e minuscole; vuoto accetta ogni nome. |
| `Enabled` / `enabled` | `bool` | La regola si applica solo con true e con Enabled=true anche nel relativo elenco. |


<a name="uo-backnewbieautosellrules-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.BackNewbieAutoSellRules().Length);
```

<a name="uo-backnewbieautosellrules-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
