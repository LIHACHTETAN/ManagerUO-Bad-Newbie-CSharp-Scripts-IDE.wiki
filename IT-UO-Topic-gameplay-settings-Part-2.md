[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# Stato di esecuzione e impostazioni di gioco — 2

[Home](IT-Home) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings)

[1](IT-UO-Topic-gameplay-settings) · [2](IT-UO-Topic-gameplay-settings-Part-2) · [3](IT-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) — ritardo degli acquisti automatici.
- [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) — acquisto automatico.
- [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) — elenchi di regole di acquisto.
- [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) — regole di acquisto.
- [UO.AutoLootBagSerial](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) — borsa di destinazione del bottino.
- [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) — ritardo di raccolta del bottino.
- [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) — raccolta automatica del bottino.
- [UO.AutoLootFromGround](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) — raccolta da terra.
- [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) — elenchi di regole del bottino.
- [UO.AutoLootRange](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) — raggio di raccolta.
- [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) — regole del bottino.
- [UO.AutoSellDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) — ritardo delle vendite automatiche.
- [UO.AutoSellEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) — vendita automatica.
- [UO.AutoSellLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) — elenchi di regole di vendita.
- [UO.AutoSellRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) — regole di vendita.

---

<a name="uo-autobuydelay"></a>
## UO.AutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="uo-autobuydelay-signatures"></a>
### Firme C#

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="uo-autobuydelay-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — ritardo degli acquisti automatici.

<a name="uo-autobuydelay-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | ritardo degli acquisti automatici. millisecondi. Il valore è limitato a 0…65535. |

Nessun parametro. → getter.

<a name="uo-autobuydelay-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `3`.

<a name="uo-autobuydelay-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autobuydelay-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autobuydelay-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-autobuydelay-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="uo-autobuydelay-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuyenabled"></a>
## UO.AutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="uo-autobuyenabled-signatures"></a>
### Firme C#

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="uo-autobuyenabled-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — acquisto automatico.

<a name="uo-autobuyenabled-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-autobuyenabled-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-autobuyenabled-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autobuyenabled-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-autobuyenabled-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autobuyenabled-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="uo-autobuyenabled-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autobuylists"></a>
## UO.AutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="uo-autobuylists-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autobuylists-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — elenchi di regole di acquisto.

<a name="uo-autobuylists-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-autobuylists-returns"></a>
### Valore restituito

`GameplayRuleList[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autobuylists-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autobuylists-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-autobuylists-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `Id` / `id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Enabled` / `enabled` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |


<a name="uo-autobuylists-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="uo-autobuylists-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autobuylists-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autobuyrules"></a>
## UO.AutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="uo-autobuyrules-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autobuyrules-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — regole di acquisto.

<a name="uo-autobuyrules-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-autobuyrules-returns"></a>
### Valore restituito

`GameplayItemRule[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[]`.

<a name="uo-autobuyrules-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autobuyrules-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-autobuyrules-fields"></a>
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


<a name="uo-autobuyrules-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="uo-autobuyrules-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-autobuyrules-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

---

<a name="uo-autolootbagserial"></a>
## UO.AutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="uo-autolootbagserial-signatures"></a>
### Firme C#

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="uo-autolootbagserial-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — borsa di destinazione del bottino.

<a name="uo-autolootbagserial-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `uint` | Serial di un contenitore caricato; `0` indica lo zaino attuale. Impostare una borsa sconosciuta o non adatta non la rende accessibile. |

Nessun parametro. → getter.

<a name="uo-autolootbagserial-returns"></a>
### Valore restituito

`uint` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `0`.

<a name="uo-autolootbagserial-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootbagserial-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-autolootbagserial-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-autolootbagserial-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="uo-autolootbagserial-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootdelay"></a>
## UO.AutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="uo-autolootdelay-signatures"></a>
### Firme C#

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="uo-autolootdelay-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — ritardo di raccolta del bottino.

<a name="uo-autolootdelay-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | ritardo di raccolta del bottino. millisecondi. Il valore è limitato a 0…10000. |

Nessun parametro. → getter.

<a name="uo-autolootdelay-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `600`.

<a name="uo-autolootdelay-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootdelay-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autolootdelay-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="uo-autolootdelay-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="uo-autolootdelay-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootenabled"></a>
## UO.AutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="uo-autolootenabled-signatures"></a>
### Firme C#

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="uo-autolootenabled-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — raccolta automatica del bottino.

<a name="uo-autolootenabled-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-autolootenabled-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-autolootenabled-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootenabled-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-autolootenabled-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autolootenabled-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="uo-autolootenabled-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autolootfromground"></a>
## UO.AutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="uo-autolootfromground-signatures"></a>
### Firme C#

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="uo-autolootfromground-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — raccolta da terra.

<a name="uo-autolootfromground-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-autolootfromground-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-autolootfromground-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootfromground-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootfromground-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="uo-autolootfromground-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="uo-autolootfromground-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootlists"></a>
## UO.AutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="uo-autolootlists-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autolootlists-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — elenchi di regole del bottino.

<a name="uo-autolootlists-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-autolootlists-returns"></a>
### Valore restituito

`GameplayRuleList[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autolootlists-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootlists-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-autolootlists-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `Id` / `id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Enabled` / `enabled` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |


<a name="uo-autolootlists-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="uo-autolootlists-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autolootlists-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrange"></a>
## UO.AutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="uo-autolootrange-signatures"></a>
### Firme C#

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="uo-autolootrange-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — raggio di raccolta.

<a name="uo-autolootrange-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | raggio di raccolta. caselle del mondo. Il valore è limitato a 0…30. |

Nessun parametro. → getter.

<a name="uo-autolootrange-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `2`.

<a name="uo-autolootrange-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootrange-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-autolootrange-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="uo-autolootrange-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="uo-autolootrange-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

---

<a name="uo-autolootrules"></a>
## UO.AutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="uo-autolootrules-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autolootrules-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — regole del bottino.

<a name="uo-autolootrules-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-autolootrules-returns"></a>
### Valore restituito

`GameplayItemRule[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[]`.

<a name="uo-autolootrules-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autolootrules-behavior"></a>
### Comportamento reale

Un controller di sessione separato esamina oggetti già caricati e regole abilitate. Servono un contenitore/cadavere accessibile oppure la raccolta da terra consentita, e una borsa adatta. La lettura non carica contenuti nascosti; lo spostamento è confermato dal server. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-autolootrules-fields"></a>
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


<a name="uo-autolootrules-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="uo-autolootrules-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autolootrules-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoLootEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

---

<a name="uo-autoselldelay"></a>
## UO.AutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="uo-autoselldelay-signatures"></a>
### Firme C#

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="uo-autoselldelay-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — ritardo delle vendite automatiche.

<a name="uo-autoselldelay-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `int` | ritardo delle vendite automatiche. millisecondi. Il valore è limitato a 0…65535. |

Nessun parametro. → getter.

<a name="uo-autoselldelay-returns"></a>
### Valore restituito

`int` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `3`.

<a name="uo-autoselldelay-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autoselldelay-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-autoselldelay-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-autoselldelay-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="uo-autoselldelay-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellenabled"></a>
## UO.AutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="uo-autosellenabled-signatures"></a>
### Firme C#

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="uo-autosellenabled-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — vendita automatica.

<a name="uo-autosellenabled-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |

Nessun parametro. → getter.

<a name="uo-autosellenabled-returns"></a>
### Valore restituito

`bool` — Il valore corrente; la lettura non avvia azioni. Il setter non restituisce un valore.

Valore iniziale: `false`.

<a name="uo-autosellenabled-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autosellenabled-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-autosellenabled-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-autosellenabled-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="uo-autosellenabled-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autoselllists"></a>
## UO.AutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="uo-autoselllists-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-autoselllists-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — elenchi di regole di vendita.

<a name="uo-autoselllists-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-autoselllists-returns"></a>
### Valore restituito

`GameplayRuleList[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-autoselllists-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autoselllists-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-autoselllists-fields"></a>
### Campi dell’elemento

| C# / JSON | Tipo | Significato |
| --- | --- | --- |
| `Id` / `id` | `string` | ID dell’elenco; inizialmente default. |
| `Name` / `name` | `string` | Etichetta visualizzata, non filtro del nome. |
| `Enabled` / `enabled` | `bool` | `true` abilita la politica indicata; `false` la disabilita. |


<a name="uo-autoselllists-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="uo-autoselllists-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-autoselllists-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

---

<a name="uo-autosellrules"></a>
## UO.AutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="uo-autosellrules-signatures"></a>
### Firme C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-autosellrules-purpose"></a>
### Scopo

Leggere senza argomenti; modificare con un argomento — regole di vendita.

<a name="uo-autosellrules-parameters"></a>
### Parametri

| Parametro | Tipo | Significato |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case. |

Nessun parametro. → getter.

<a name="uo-autosellrules-returns"></a>
### Valore restituito

`GameplayItemRule[]` — C# usa un array tipizzato: la lettura restituisce una copia separata e la scrittura sostituisce l’intero array. Modificare solo l’oggetto restituito non cambia l’automazione. La chat passa JSON con nomi dei campi in snake_case.

Valore iniziale: `[]`.

<a name="uo-autosellrules-ownership"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="uo-autosellrules-behavior"></a>
### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

<a name="uo-autosellrules-fields"></a>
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


<a name="uo-autosellrules-examples"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="uo-autosellrules-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-autosellrules-related"></a>
### Comandi correlati

[Stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)
