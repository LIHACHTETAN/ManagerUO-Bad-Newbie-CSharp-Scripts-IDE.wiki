[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Negozi e venditori

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Acquisto, vendita, elenchi di negozi, ritardi e prezzi commerciali personali. AllPrice e MassPriceMove utilizzano type dell'elemento dove specificato nelle loro opzioni.

## Comprare e vendere: procedura

[Apri catalogo completo ed esempi](IT-Shop-Lists)

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Buy | [UO.Buy](IT-UO-Topic-shops-vendors#uobuy) |
| Sell | [UO.Sell](IT-UO-Topic-shops-vendors#uosell) |
| AutoBuy | [UO.AutoBuy](IT-UO-Topic-shops-vendors#uoautobuy) |
| AutoSell | [UO.AutoSell](IT-UO-Topic-shops-vendors#uoautosell) |
| Shop List | [UO.GetShopList](IT-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](IT-UO-Topic-shops-vendors#uoclearshoplist) · [UO.Shop](IT-UO-Topic-shops-vendors#uoshop) |
| Prices | [UO.GetPrice](IT-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](IT-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](IT-UO-Topic-shops-vendors#uomasspricemove-1) |
| VendorMenu | [UO.VendorMenu](IT-UO-Topic-shops-vendors#uovendormenu) |
| SendShopReply | [UO.SendShopReply](IT-UO-Topic-shops-vendors#uosendshopreply) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Comprare/Vendere

[UO.Buy](IT-UO-Topic-shops-vendors#uobuy) · [UO.Sell](IT-UO-Topic-shops-vendors#uosell) · [UO.AutoBuy](IT-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](IT-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](IT-UO-Topic-shops-vendors#uoautosell) · [UO.Shop](IT-UO-Topic-shops-vendors#uoshop) · [UO.GetShopList](IT-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](IT-UO-Topic-shops-vendors#uoclearshoplist) · [UO.VendorMenu](IT-UO-Topic-shops-vendors#uovendormenu) · [UO.SendShopReply](IT-UO-Topic-shops-vendors#uosendshopreply)

### Prezzi

[UO.GetPrice](IT-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](IT-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](IT-UO-Topic-shops-vendors#uomasspricemove-1)

### Ritardi

[UO.GetAutoBuyDelay](IT-UO-Topic-shops-vendors#uogetautobuydelay) · [UO.GetAutoSellDelay](IT-UO-Topic-shops-vendors#uogetautoselldelay) · [UO.SetAutoBuyDelay](IT-UO-Topic-shops-vendors#uosetautobuydelay) · [UO.SetAutoSellDelay](IT-UO-Topic-shops-vendors#uosetautoselldelay)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.AllPrice

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-shops-vendors#uoallprice-1)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-shops-vendors#uomasspricemove-1)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Riferimento completo dei comandi

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uoallprice-1) · [Русский](RU-UO-Topic-shops-vendors#uoallprice-1) · [English](EN-UO-Topic-shops-vendors#uoallprice-1) · [Deutsch](DE-UO-Topic-shops-vendors#uoallprice-1) · [Français](FR-UO-Topic-shops-vendors#uoallprice-1) · [Italiano](IT-UO-Topic-shops-vendors#uoallprice-1) · [Español](ES-UO-Topic-shops-vendors#uoallprice-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoallprice-1) · [日本語](JA-UO-Topic-shops-vendors#uoallprice-1) · [한국어](KO-UO-Topic-shops-vendors#uoallprice-1)

<a name="uo-allprice-firme-c"></a>
### Firme C#

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità, quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del server. Il secondo parametro filtra il TYPE dell'articolo.

<a name="uo-allprice-parametri"></a>
### Parametri

- `price` — Il primo parametro è il prezzo intero per l'intero articolo/stack esposto, da 0 a 2147483647. 125 significa prezzo 125. 0 - prezzo chiaramente zero (gratuito se consentito dal server), nessun arresto. Un valore negativo disattiva la modalità; Si consiglia UO.AllPrice() senza argomenti.
- `type` — Il secondo parametro opzionale è TYPE/Grafico da 0 a 65535, un numero o una stringa esadecimale, ad esempio 0x0EED. 0 o assenza - qualsiasi tipo. Il numero di serie dell'articolo e il nome dell'oggetto non sono appropriati. Il colore non viene filtrato.

<a name="uo-allprice-valore-restituito"></a>
### Valore restituito

void: nessun valore. Attiva AllPrice segnala l'attivazione. La riga di prezzo inviata indica che la risposta è stata inviata, non l'accettazione del prezzo confermato dal server.

<a name="uo-allprice-comportamento"></a>
### Comportamento

- La modalità si applica ai trasferimenti successivi finché non viene disattivata. Una richiesta di prezzo già in sospeso prima dell'inclusione/trasferimento non viene soddisfatta automaticamente. Non risponde alle richieste di ridenominazione del fornitore/negozio.
- Richiede che il contenitore appartenga ad un altro carattere/NPC noto al client. Il diritto di gestire il venditore e l'accettabilità del prezzo vengono controllati dal server. Lo zaino normale del personaggio, il baule a terra e il terreno non ricevono un prezzo automatico.
- Per un venditore standard, la richiesta di prezzo cliloc 1043303 viene riconosciuta indipendentemente dalla lingua del cliente. Sono supportati anche i messaggi di testo del sistema che iniziano con Digita un prezzo, Inserisci un prezzo, Inserisci il prezzo, Inserisci un prezzo o Inserisci un prezzo. Viene lasciato un invito sconosciuto per la risposta manuale.
- Sono supportate le query del server ASCII e Unicode. Se l'invito non arriva entro 10 secondi, la risposta ritardata viene annullata. Durante un trasferimento collettivo anche la coda si ferma. Le risposte già inviate non verranno ritirate.
- L'altro articolo TYPE non riceve un prezzo. Se MassMove è abilitato, l'invio successivo attende l'elaborazione della richiesta di prezzo; una richiesta sconosciuta o inappropriata interrompe la coda per evitare di confondere gli elementi.
- AllPrice() cancella i prezzi in sospeso e disattiva la modalità. TerminateAll(), abbandonare, morire o cambiare carta ripristinano anche il prezzo automatico. Questo comando non modifica i prezzi dei prodotti già elencati.

<a name="uo-allprice-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-allprice-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-un-prezzo-per-gli-articoli-successivi-di-qualsiasi-tipo---sceneggiatura-diretta"></a>
#### 1. Un prezzo per gli articoli successivi di qualsiasi tipo - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- price=125 — il prezzo intero di ciascun articolo. type assente: sono adatti tutti i tipi.
- Dopo il lancio, aggiungi manualmente l'articolo all'inventario del tuo fornitore. Il cliente risponderà a una richiesta di prezzo con 125. Ogni articolo successivo riceve lo stesso prezzo finché non viene spento.
- Print assomiglia solo all'azione; Questa procedura in sé non trasferisce nulla.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-prezzo-automatico-solo-per-un-determinato-tipo---funzione-script"></a>
#### 2. Prezzo automatico solo per un determinato tipo - funzione script

**Parametri e flusso di esecuzione:**

- salePrice viene trasmesso come prezzo=250. itemType viene trasmesso come type=0x0F7A, non serial di un prodotto separato.
- Il prezzo 250 si riferisce all'intero stack visualizzato. Il comando non moltiplica il prezzo per il numero di unità al suo interno.
- Altri tipi rimangono senza risposta automatica. Per questi, inserisci il prezzo manualmente o includi AllPrice con un filtro diverso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-esponi-esplicitamente-gli-elementi-gratuitamente-classe-di-script"></a>
#### 3. Esponi esplicitamente gli elementi gratuitamente: classe di script

**Parametri e flusso di esecuzione:**

- price=0 — invia la stringa 0 al server come prezzo. Questo non significa cancellare il dialogo o spegnersi.
- type=0x0F7A limita il prezzo gratuito a questo tipo. Il comportamento della vendita gratuita dipende dalle regole del server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-disabilita-la-determinazione-del-prezzo-automatica---script-diretto"></a>
#### 4. Disabilita la determinazione del prezzo automatica - script diretto

**Parametri e flusso di esecuzione:**

- Nessun argomento: la modalità è disattivata e le risposte in sospeso vengono eliminate.
- Il prezzo già impostato dal server non cambia. L'utente compila personalmente la successiva richiesta di prezzo.

<a name="uo-allprice-elenchi-shop--elenchi-di-acquisto-e-vendita"></a>
### Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Parametri:** `price` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Parametri:** `price` (Any), `type` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uoautobuy) · [English](EN-UO-Topic-shops-vendors#uoautobuy) · [Русский](RU-UO-Topic-shops-vendors#uoautobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuy) · [Français](FR-UO-Topic-shops-vendors#uoautobuy) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuy) · [Español](ES-UO-Topic-shops-vendors#uoautobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuy) · [日本語](JA-UO-Topic-shops-vendors#uoautobuy) · [한국어](KO-UO-Topic-shops-vendors#uoautobuy)

### Firme C#

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

### Scopo

Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione. Una nuova regola è abilitata, ma un elenco disabilitato non viene abilitato automaticamente. Il profilo grafico non cambia.

### Parametri

- `type` / `itemType` — Grafica/tipo esatto dell’oggetto, 0…65535, non il serial.
- `color` / `itemColor` — -1 o 65535 indica ogni colore;0 indica senza tinta. Per un colore esatto usare 0…65534.
- `quantity` — Limite positivo di unità per offerta, massimo 65535. Zero o valori negativi eliminano la regola, diversamente da Amount=0 nel DTO tipizzato. Non è una scorta desiderata nello zaino.

### Valore restituito

`void`. La lettura consulta solo lo stato. La scrittura configura le successive azioni pertinenti e non conferma risultati del server.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoBuy 0x0E21 -1 10
```

[Acquisto e vendita: proprietari delle regole e offerte del venditore](IT-Shop-Lists)

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uoautobuyex) · [English](EN-UO-Topic-shops-vendors#uoautobuyex) · [Русский](RU-UO-Topic-shops-vendors#uoautobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuyex) · [Français](FR-UO-Topic-shops-vendors#uoautobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuyex) · [Español](ES-UO-Topic-shops-vendors#uoautobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuyex) · [日本語](JA-UO-Topic-shops-vendors#uoautobuyex) · [한국어](KO-UO-Topic-shops-vendors#uoautobuyex)

### Firme C#

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

### Scopo

Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione. Una nuova regola è abilitata, ma un elenco disabilitato non viene abilitato automaticamente. Il profilo grafico non cambia.

### Parametri

- `type` / `itemType` — Grafica/tipo esatto dell’oggetto, 0…65535, non il serial.
- `color` / `itemColor` — -1 o 65535 indica ogni colore;0 indica senza tinta. Per un colore esatto usare 0…65534.
- `quantity` — Limite positivo di unità per offerta, massimo 65535. Zero o valori negativi eliminano la regola, diversamente da Amount=0 nel DTO tipizzato. Non è una scorta desiderata nello zaino.
- `maxPrice` / `price` — Prezzo unitario massimo nell’offerta del venditore; 0 significa illimitato. Non usato per il bottino.
- `name` — Parte facoltativa del nome senza distinzione tra maiuscole e minuscole; vuoto accetta ogni nome.

### Valore restituito

`void`. La lettura consulta solo lo stato. La scrittura configura le successive azioni pertinenti e non conferma risultati del server.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Acquisto e vendita: proprietari delle regole e offerte del venditore](IT-Shop-Lists)

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uoautosell) · [English](EN-UO-Topic-shops-vendors#uoautosell) · [Русский](RU-UO-Topic-shops-vendors#uoautosell) · [Deutsch](DE-UO-Topic-shops-vendors#uoautosell) · [Français](FR-UO-Topic-shops-vendors#uoautosell) · [Italiano](IT-UO-Topic-shops-vendors#uoautosell) · [Español](ES-UO-Topic-shops-vendors#uoautosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautosell) · [日本語](JA-UO-Topic-shops-vendors#uoautosell) · [한국어](KO-UO-Topic-shops-vendors#uoautosell)

### Firme C#

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

### Scopo

Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione. Una nuova regola è abilitata, ma un elenco disabilitato non viene abilitato automaticamente. Il profilo grafico non cambia.

### Parametri

- `type` / `itemType` — Grafica/tipo esatto dell’oggetto, 0…65535, non il serial.
- `color` / `itemColor` — -1 o 65535 indica ogni colore;0 indica senza tinta. Per un colore esatto usare 0…65534.
- `quantity` — Limite positivo di unità per offerta, massimo 65535. Zero o valori negativi eliminano la regola, diversamente da Amount=0 nel DTO tipizzato. Non è una scorta desiderata nello zaino.

### Valore restituito

`void`. La lettura consulta solo lo stato. La scrittura configura le successive azioni pertinenti e non conferma risultati del server.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AutoSell 0x0F51 -1 3
```

[Acquisto e vendita: proprietari delle regole e offerte del venditore](IT-Shop-Lists)

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uobuy) · [English](EN-UO-Topic-shops-vendors#uobuy) · [Русский](RU-UO-Topic-shops-vendors#uobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uobuy) · [Français](FR-UO-Topic-shops-vendors#uobuy) · [Italiano](IT-UO-Topic-shops-vendors#uobuy) · [Español](ES-UO-Topic-shops-vendors#uobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uobuy) · [日本語](JA-UO-Topic-shops-vendors#uobuy) · [한국어](KO-UO-Topic-shops-vendors#uobuy)

### Firme C#

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

### Scopo

Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione. Una nuova regola è abilitata, ma un elenco disabilitato non viene abilitato automaticamente. Il profilo grafico non cambia.

### Parametri

- `type` / `itemType` — Grafica/tipo esatto dell’oggetto, 0…65535, non il serial.
- `color` / `itemColor` — -1 o 65535 indica ogni colore;0 indica senza tinta. Per un colore esatto usare 0…65534.
- `quantity` — Limite positivo di unità per offerta, massimo 65535. Zero o valori negativi eliminano la regola, diversamente da Amount=0 nel DTO tipizzato. Non è una scorta desiderata nello zaino.
- `maxPrice` / `price` — Prezzo unitario massimo nell’offerta del venditore; 0 significa illimitato. Non usato per il bottino.
- `name` — Parte facoltativa del nome senza distinzione tra maiuscole e minuscole; vuoto accetta ogni nome.

Valore iniziale: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

### Valore restituito

`void`. La lettura consulta solo lo stato. La scrittura configura le successive azioni pertinenti e non conferma risultati del server.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Acquisto e vendita: proprietari delle regole e offerte del venditore](IT-Shop-Lists)

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uoclearshoplist) · [English](EN-UO-Topic-shops-vendors#uoclearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uoclearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uoclearshoplist) · [Français](FR-UO-Topic-shops-vendors#uoclearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uoclearshoplist) · [Español](ES-UO-Topic-shops-vendors#uoclearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoclearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uoclearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uoclearshoplist)

### Firme C#

```csharp
void UO.ClearShopList();
```

### Scopo

Svuota le regole di acquisto/vendita del proprietario e disabilita entrambi gli automatismi. Definizioni degli elenchi e regole del bottino restano. Le richieste già inviate al server non vengono annullate.

### Parametri

Nessun parametro.

### Valore restituito

`void`. La lettura consulta solo lo stato. La scrittura configura le successive azioni pertinenti e non conferma risultati del server.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.BackNewbieAutoBuyEnabled());
UO.Print("Sell enabled: " + UO.BackNewbieAutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,ClearShopList
```

[Acquisto e vendita: proprietari delle regole e offerte del venditore](IT-Shop-Lists)

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uogetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uogetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uogetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uogetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautobuydelay)

### Firme C#

```csharp
dynamic UO.GetAutoBuyDelay();
```

### Scopo

ritardo degli acquisti automatici.

### Parametri

Nessun parametro.

### Valore restituito

`dynamic` → CLR `int`.

Valore iniziale: `3`.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,GetAutoBuyDelay
```

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uogetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uogetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uogetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uogetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautoselldelay)

### Firme C#

```csharp
dynamic UO.GetAutoSellDelay();
```

### Scopo

ritardo delle vendite automatiche.

### Parametri

Nessun parametro.

### Valore restituito

`dynamic` → CLR `int`.

Valore iniziale: `3`.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,GetAutoSellDelay
```

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uogetprice) · [Русский](RU-UO-Topic-shops-vendors#uogetprice) · [English](EN-UO-Topic-shops-vendors#uogetprice) · [Deutsch](DE-UO-Topic-shops-vendors#uogetprice) · [Français](FR-UO-Topic-shops-vendors#uogetprice) · [Italiano](IT-UO-Topic-shops-vendors#uogetprice) · [Español](ES-UO-Topic-shops-vendors#uogetprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetprice) · [日本語](JA-UO-Topic-shops-vendors#uogetprice) · [한국어](KO-UO-Topic-shops-vendors#uogetprice)

<a name="uo-getprice-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetPrice(object? objID);
```

Legge l'Item.Price noto al client per l'articolo serial.

<a name="uo-getprice-parametri"></a>
### Parametri

- `objID` — Numero seriale dell'oggetto o nome supportato di self/backpack/lasttarget/oggetto salvato; le stringhe numeriche e le stringhe 0x vengono risolte dal runtime.

<a name="uo-getprice-valore-restituito"></a>
### Valore restituito

int: conversione non controllata di uint Item.Price in int. Un elemento mancante dà 0; i prezzi superiori a 2147483647 vengono visualizzati come int negativi.

<a name="uo-getprice-comportamento"></a>
### Comportamento

- Il team non richiede una proposta al fornitore. Il valore dipende dai dati precedentemente ricevuti dal client. Zero può indicare un prezzo sconosciuto/zero o l'assenza di un articolo; per verificare un oggetto utilizzare Exists.

<a name="uo-getprice-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getprice-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-prezzo-dellarticolo-selezionato---sceneggiatura-diretta"></a>
#### 1. Prezzo dell'articolo selezionato - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il risultato è un Item.Price memorizzato nella cache.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-zero-serial--funzione-dello-script"></a>
#### 2. Zero serial – funzione dello script

**Parametri e flusso di esecuzione:**

- Un elemento mancante dà 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-istantanea-del-prezzo---classe-di-script"></a>
#### 3. Istantanea del prezzo - Classe di script

**Parametri e flusso di esecuzione:**

- Solo una nuova chiamata rilegge il modello; la pausa in sé non chiede prezzo.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Parametri:** `objID` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](IT-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetprice): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uogetshoplist) · [Русский](RU-UO-Topic-shops-vendors#uogetshoplist) · [English](EN-UO-Topic-shops-vendors#uogetshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uogetshoplist) · [Français](FR-UO-Topic-shops-vendors#uogetshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uogetshoplist) · [Español](ES-UO-Topic-shops-vendors#uogetshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetshoplist) · [日本語](JA-UO-Topic-shops-vendors#uogetshoplist) · [한국어](KO-UO-Topic-shops-vendors#uogetshoplist)

<a name="uo-getshoplist-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetShopList();
```

Legge i prodotti dell'ultima offerta attiva del venditore NPC. Ti consente di controllare il tipo, la quantità e il prezzo prima di acquistare o vendere.

<a name="uo-getshoplist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-getshoplist-valore-restituito"></a>
### Valore restituito

Array of string — array di stringhe, indici da 0. Ogni riga: serial|graphic|hue|importo|prezzo|nome. Seriale - ID posizione specifica, graphic - tipo, hue - colore; i primi tre campi sono scritti in formato 0x. Importo: unità disponibili meno la bozza nella finestra, prezzo: prezzo di una unità, nome: nome. Questo non è un elenco serial e nemmeno un elenco bool. Se non è presente alcuna offerta, l'array è vuoto. Il nome può contenere |: i primi cinque delimitatori definiscono i campi, il resto è il nome.

<a name="uo-getshoplist-comportamento"></a>
### Comportamento

- Innanzitutto, come normale azione di gioco, apri un acquisto o una vendita dal NPC desiderato e attendi che il server offra. Queste squadre stesse non cercano un venditore, non aprono scambi, non stabiliscono un prezzo per un venditore personale e non trasferiscono oggetti tra i forzieri. Non viene passato come parametro il ID del venditore: in caso di più offerte viene utilizzata l'ultima.
- Nel manager l'offerta viene memorizzata nella sessione di gioco. Chiudendo il client grafico si salva la proposta e la bozza, aprendolo si ripristina la finestra. Chiudendo il negozio stesso, rispondendo, chiudendo il server o disconnettendo la connessione si rimuove l'offerta. Autobuy/autosell Bad Newbie può elaborarlo prima dello script.
- La lettura non invia richieste al server. Questa è un'istantanea della fornitura già ricevuta, non una garanzia dello stock attuale di NPC. Il campo quantità riflette le unità, non il numero di righe/pile. ArrayLength(righe) conta le posizioni. I prezzi qui sono GetShopList; SendShopReply non accetta il prezzo.
- L'elenco esplicito sostituisce la bozza e non viene aggiunto ad essa. Ripetendo uno serial si somma la quantità; il totale è limitato dalla quantità totale dell'articolo nell'offerta. Sconosciuto serial, quantità errata o non positiva rifiuta l'intera risposta prima di inviarla, salvando l'offerta. Se non è presente alcuna frase, SendShopReply segnala un errore. La riga "0" non è un comando di annullamento; utilizzo "".

<a name="uo-getshoplist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getshoplist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-analizza-la-prima-posizione-script-diretto"></a>
#### 1. Analizza la prima posizione: script diretto

**Parametri e flusso di esecuzione:**

- GetWord utilizza l'indice di 0: 0 - serial, 1 - graphic, 2 - hue, 3 - quantità, 4 - prezzo. Prima di righe[0] viene controllata la lunghezza dell'array.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-getshoplist-2-acquista-fino-a-dieci-bende-ad-un-prezzo-limitato---funzione-script"></a>
#### 2. Acquista fino a dieci bende ad un prezzo limitato - funzione script

**Parametri e flusso di esecuzione:**

- Solo per l'offerta ACQUISTA pre-apertura. 0x0E21 — bende, 5 — prezzo unitario massimo, 10 — quantità richiesta. Viene assunta la prima posizione idonea; esatto serial viene letto dalla frase. Il codice non avvia l'acquisto stesso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-getshoplist-3-calcola-lo-stock-disponibile-del-tipo-selezionato---classe-di-scenario"></a>
#### 3. Calcola lo stock disponibile del tipo selezionato - classe di scenario

**Parametri e flusso di esecuzione:**

- La funzione ausiliaria è riportata per intero: somma il campo importo di tutte le posizioni del tipo specificato. Se la clausola è vuota, restituisce 0; questo è il numero di unità disponibili, non il numero di animali o oggetti sul personaggio.

<a name="uo-getshoplist-elenchi-shop--elenchi-di-acquisto-e-vendita"></a>
### Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetshoplist).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](IT-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uomasspricemove-1) · [Русский](RU-UO-Topic-shops-vendors#uomasspricemove-1) · [English](EN-UO-Topic-shops-vendors#uomasspricemove-1) · [Deutsch](DE-UO-Topic-shops-vendors#uomasspricemove-1) · [Français](FR-UO-Topic-shops-vendors#uomasspricemove-1) · [Italiano](IT-UO-Topic-shops-vendors#uomasspricemove-1) · [Español](ES-UO-Topic-shops-vendors#uomasspricemove-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uomasspricemove-1) · [日本語](JA-UO-Topic-shops-vendors#uomasspricemove-1) · [한국어](KO-UO-Topic-shops-vendors#uomasspricemove-1)

<a name="uo-masspricemove-firme-c"></a>
### Firme C#

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Abilita il trasferimento di massa di articoli di un TYPE con prezzi automatici nell'inventario del tuo fornitore. La fonte è determinata dal primo trasferimento manuale. Ciascuna pila viene trasferita interamente ed è considerata un elemento; dopo la sua richiesta di prezzo, il cliente risponde e solo dopo continua la coda.

<a name="uo-masspricemove-parametri"></a>
### Parametri

- `delay` — Il primo parametro è il ritardo tra le richieste di trasferimento in millisecondi, un numero intero da 0 a 2147483647. 350 significa 0,35 secondi. Con 0 non viene inviato più di un carry successivo per frame di gioco. Nessun ritardo viene aggiunto a GrabDelay. Un valore negativo disabilita la modalità e cancella la coda; per lo spegnimento è preferibile una chiara notazione UO.MassPriceMove().
- `quantity` - Il secondo parametro è il limite TOTALE dei singoli articoli (articoli), compreso il primo trasferimento manuale. Una pila/pila è considerata un articolo, indipendentemente dalla quantità contenuta. 50 significa fino a 50 pile intere o 50 singoli elementi. Lo stack NON viene diviso a questo limite. 0 - tutti gli articoli adatti. Non sono ammessi valori negativi.
- `type` - Il terzo parametro è il codice del tipo di oggetto (Grafico/Tipo), il numero intero 0..65535, ad esempio 0x0EED o la stringa "0x0EED" per l'oro. Questo NON è serial/ID e NON il nome AddObject. 0 determina il tipo mediante il primo trasferimento manuale. Con un tipo esplicito, il trascinamento di un altro tipo non attiva la coda; La modalità continua ad attendere un elemento adatto.
- `price` — Il quarto parametro richiesto è il prezzo intero 0..2147483647 per ogni articolo/pila completo visualizzato. 0 significa libero, senza spegnimento. Il prezzo negativo viene rifiutato.
- `destination` - Il quinto parametro opzionale è serial o il nome salvato del contenitore nell'inventario del tuo fornitore. Se assente viene prelevato dal reset manuale. Uno zaino normale, una cassa a terra e destinazione=0 qui vengono deviati: è impossibile stabilire un prezzo a terra.
- `x` - Sesto parametro - X all'interno del contenitore del venditore: -1 o 65535 per il posizionamento automatico, altrimenti 0..65535. Indicato solo insieme a Y e Z.
- `y` - Settimo parametro - Y all'interno del contenitore del venditore: -1/65535 per il posizionamento automatico, altrimenti 0..65535. Indicato solo insieme a X e Z.
- `z` — L'ottavo parametro è l'altezza -128..127, all'interno del contenitore solitamente 0. Senza X/Y/Z espliciti, con una determinata destinazione, vengono utilizzati -1,-1,0; Quando si assegna manualmente, viene presa la posizione di ripristino.

<a name="uo-masspricemove-valore-restituito"></a>
### Valore restituito

void: nessun valore. Attiva MassPriceMove abilita l'attesa manuale del campione. I messaggi di trasferimento e di prezzo indicano le richieste inviate e non una garanzia di accettazione da parte del server.

<a name="uo-masspricemove-comportamento"></a>
### Comportamento

- Forme con argomenti 0, 4, 5 o 8. Ordine esatto: ritardo, quantità, type, prezzo, destinazione, x, y, z. Le triple di coordinate parziali non sono supportate.
- Innanzitutto, chiama il comando, quindi prendi e trascina l'intero elemento appropriato. Digita 0 lo ricorda TYPE; un tipo esplicito ignora gli avvolgimenti manuali di altri tipi. La fonte è sempre tratta dal primo elemento idoneo.
- La quantità comprende il primo articolo manuale. 50 significa 50 pile piene da 100, non 50 unità dallo stack. 0 - tutti gli oggetti diritti adatti. Il colore non viene filtrato e i contenitori nidificati non vengono espansi.
- Si applicano le regole di riconoscimento della richiesta di prezzo AllPrice, tra cui ASCII/Unicode e 10-second wait. Ritardo pausa - intervallo minimo: un server lento lo aumenta per non confondere i prezzi.
- Non è necessario abilitare la modalità generale AllPrice. Il prezzo di questa operazione ha la precedenza su AllPrice. Non è consigliabile modificare il prezzo AllPrice o trasferire manualmente articoli aggiuntivi durante la coda: una risposta sconosciuta o un guasto del server interrompono la coda.
- MassPriceMove() disattiva la coda di trasferimento corrente e annulla la risposta del prezzo in sospeso; viene mantenuta la AllPrice generale, se abilitata separatamente. TerminateAll() disattiva entrambe le modalità. Questa è una coda in comune con MassMove: la nuova attivazione sostituisce quella vecchia.
- Se la richiesta di prezzo non viene riconosciuta, il comando lascia la finestra di dialogo per l'inserimento manuale e interrompe ulteriori trasferimenti. Anche il guasto del server, la morte, la modifica della mappa e l'oggetto/contenitore non disponibile smettono di funzionare.
- Richiamare correttamente lo stesso comando ripetutamente, mentre la modalità è ancora in attesa del primo trascinamento del mouse, disattiva l'attesa: Disattiva MassMove/MassPriceMove appare direttamente nella finestra di gioco. La chiamata successiva riattiva la modalità. Dopo il primo trasferimento, utilizza il modulo senza argomenti per interrompere la coda rimanente. Le richieste già inviate non vengono annullate.

<a name="uo-masspricemove-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-masspricemove-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-muovi-50-pile-con-prezzo-determinando-il-tipo-con-il-mouse---script-diretto"></a>
#### 1. Muovi 50 pile con prezzo, determinando il tipo con il mouse - script diretto

**Parametri e flusso di esecuzione:**

- ritardo=350 ms; quantità=50 dei singoli articoli, compreso il primo manuale; type=0 ricorda TYPE campione; prezzo=125 per ogni articolo intero.
- mancano destinazione e coordinate: trascina il campione direttamente nell'inventario del tuo venditore.
- Se gli stack originali sono 100, verrà trasferito un massimo di 50 stack completi. Ognuno riceve un prezzo 125 dopo la richiesta del server.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-tutti-gli-articoli-di-un-tipo-noto-nella-borsa-del-venditore-selezionata---funzione-script"></a>
#### 2. Tutti gli articoli di un tipo noto nella borsa del venditore selezionata - funzione script

**Parametri e flusso di esecuzione:**

- AddObject ti chiede di selezionare una borsa del venditore e la salva come borsa_venditore. Questa è la destinazione ID; type rimane il codice 0x0F7A.
- ritardo=500, quantità=0 senza limiti, type=0x0F7A, prezzo=250, destinazione=vendor_bag.
- X/Y/Z mancanti: -1,-1,0. Per avviare una coda, trascina manualmente un elemento del tipo appropriato; da esso si determina la borsa originaria.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-specificare-tutti-gli-otto-parametri-e-la-posizione-allinterno-della-borsa-classe-dello-scenario"></a>
#### 3. Specificare tutti gli otto parametri e la posizione all'interno della borsa: classe dello scenario

**Parametri e flusso di esecuzione:**

- ritardo=350 ms; quantità=10 articoli completi; type=itemType=0x0EED; prezzo=1000 per ogni stack completo.
- destinazione=vendorBag è il vero ID delle borse del tuo venditore, sostituisci l'esempio. Questo è il quinto parametro, non il quarto.
- x=60, y=70 è il posto all'interno di questa borsa, z=0. Queste non sono le coordinate del personaggio sulla mappa.
- Una volta richiamato, trascina e rilascia manualmente il campione appropriato dalla sorgente. Se il server rifiuta il posizionamento, ulteriori richieste vengono interrotte.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-annulla-coda-e-risposta-al-prezzo-in-attesa---script-diretto"></a>
#### 4. Annulla coda e risposta al prezzo in attesa - script diretto

**Parametri e flusso di esecuzione:**

- Senza argomenti, il comando disattiva la coda generale dei trasferimenti di massa e cancella la risposta sul prezzo in sospeso.
- I prezzi e i trasferimenti già accettati dal server non vengono ripristinati. Per interrompere altre procedure e abilitate separatamente AllPrice, utilizzare UO.TerminateAll().

<a name="uo-masspricemove-elenchi-shop--elenchi-di-acquisto-e-vendita"></a>
### Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Parametri:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Parametri:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](IT-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](IT-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uosell) · [English](EN-UO-Topic-shops-vendors#uosell) · [Русский](RU-UO-Topic-shops-vendors#uosell) · [Deutsch](DE-UO-Topic-shops-vendors#uosell) · [Français](FR-UO-Topic-shops-vendors#uosell) · [Italiano](IT-UO-Topic-shops-vendors#uosell) · [Español](ES-UO-Topic-shops-vendors#uosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosell) · [日本語](JA-UO-Topic-shops-vendors#uosell) · [한국어](KO-UO-Topic-shops-vendors#uosell)

### Firme C#

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

### Scopo

Crea, aggiorna o elimina una regola nell’elenco default di questa esecuzione. Una nuova regola è abilitata, ma un elenco disabilitato non viene abilitato automaticamente. Il profilo grafico non cambia.

### Parametri

- `type` / `itemType` — Grafica/tipo esatto dell’oggetto, 0…65535, non il serial.
- `color` / `itemColor` — -1 o 65535 indica ogni colore;0 indica senza tinta. Per un colore esatto usare 0…65534.
- `quantity` — Limite positivo di unità per offerta, massimo 65535. Zero o valori negativi eliminano la regola, diversamente da Amount=0 nel DTO tipizzato. Non è una scorta desiderata nello zaino.

Valore iniziale: `color=-1`, `quantity=1`.

### Valore restituito

`void`. La lettura consulta solo lo stato. La scrittura configura le successive azioni pertinenti e non conferma risultati del server.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

L’automazione dello script opera durante la sua esecuzione; il termine o Stop rimuove il controller. Nell’esempio 5000 è l’attesa in millisecondi durante cui aprire manualmente l’offerta del PNG desiderato. Configurare una regola non apre il negozio e non conferma una transazione.

Si applicano le regole di tutti gli elenchi abilitati (`Enabled=true`), indipendentemente dall’elenco aperto nell’editor grafico. L’elenco `default` viene mantenuto; i riferimenti mancanti vengono recuperati come elenchi disabilitati.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,Sell 0x0F51 -1 3
```

[Acquisto e vendita: proprietari delle regole e offerte del venditore](IT-Shop-Lists)

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uosendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uosendshopreply) · [English](EN-UO-Topic-shops-vendors#uosendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uosendshopreply) · [Français](FR-UO-Topic-shops-vendors#uosendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uosendshopreply) · [Español](ES-UO-Topic-shops-vendors#uosendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uosendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uosendshopreply)

<a name="uo-sendshopreply-firme-c"></a>
### Firme C#

```csharp
void UO.SendShopReply(object? reply);
```

Invia la selezione del prodotto all'ultima offerta attiva del venditore NPC. La direzione della transazione è determinata dall'offerta: acquistare da NPC o vendergli.

<a name="uo-sendshopreply-parametri"></a>
### Parametri

- `reply` — Stringa: "serial:quantità"; più posizioni sono separate da |, ; o virgola. Invece di: diciamo =. Seriale: posizioni ID da GetShopList, decimale o 0x, non graphic e non ID venditore. La quantità è un numero intero positivo di unità, non il numero di pile; senza di essa, viene preso 1. "accetta" non fa distinzione tra maiuscole e minuscole o "1" conferma la bozza della finestra; una riga vuota annulla la transazione con una risposta vuota.

<a name="uo-sendshopreply-valore-restituito"></a>
### Valore restituito

void - Non è previsto alcun valore di restituzione: né true/false, né l'importo, né la conferma dell'acquisto. Il server decide se la transazione è valida. Dopo l'invio, controlla gli articoli aggiornati, l'oro o il messaggio del server.

<a name="uo-sendshopreply-comportamento"></a>
### Comportamento

- Innanzitutto, come normale azione di gioco, apri un acquisto o una vendita dal NPC desiderato e attendi che il server offra. Queste squadre stesse non cercano un venditore, non aprono scambi, non stabiliscono un prezzo per un venditore personale e non trasferiscono oggetti tra i forzieri. Non viene passato come parametro il ID del venditore: in caso di più offerte viene utilizzata l'ultima.
- Nel manager l'offerta viene memorizzata nella sessione di gioco. Chiudendo il client grafico si salva la proposta e la bozza, aprendolo si ripristina la finestra. Chiudendo il negozio stesso, rispondendo, chiudendo il server o disconnettendo la connessione si rimuove l'offerta. Autobuy/autosell Bad Newbie può elaborarlo prima dello script.
- La lettura non invia richieste al server. Questa è un'istantanea della fornitura già ricevuta, non una garanzia dello stock attuale di NPC. Il campo quantità riflette le unità, non il numero di righe/pile. ArrayLength(righe) conta le posizioni. I prezzi qui sono GetShopList; SendShopReply non accetta il prezzo.
- L'elenco esplicito sostituisce la bozza e non viene aggiunto ad essa. Ripetendo uno serial si somma la quantità; il totale è limitato dalla quantità totale dell'articolo nell'offerta. Sconosciuto serial, quantità errata o non positiva rifiuta l'intera risposta prima di inviarla, salvando l'offerta. Se non è presente alcuna frase, SendShopReply segnala un errore. La riga "0" non è un comando di annullamento; utilizzo "".

<a name="uo-sendshopreply-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-sendshopreply-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-seleziona-fino-a-tre-unità-della-prima-posizione---sceneggiatura-diretta"></a>
#### 1. Seleziona fino a tre unità della prima posizione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Sono selezionate fino a 3 unità di prima posizione; serial non ha la pelle dura. Per una proposta di acquisto si tratta di un acquisto, per una proposta di vendita è una vendita. Controlla quale offerta hai aperto.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-sendshopreply-2-seleziona-un-elemento-alla-volta-allinterno-della-funzione-budget---script"></a>
#### 2. Seleziona un elemento alla volta all'interno della funzione budget - script

**Parametri e flusso di esecuzione:**

- Solo per l'offerta ACQUISTA: budget 30, digitare 0x0E21. Viene selezionata un'unità da ciascun articolo idoneo se il prezzo è positivo e rientra nel budget rimanente. La stringa viene concatenata utilizzando |; uno SendShopReply invia l'intera selezione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-sendshopreply-3-conferma-bozza-finestra---classe-script"></a>
#### 3. Conferma bozza finestra - Classe script

**Parametri e flusso di esecuzione:**

- Preseleziona le quantità nella vetrina del negozio. "accetta" invia esattamente questa bozza; Dopo aver chiuso la finestra del gioco viene salvata. Se non viene selezionato nulla, verrà inviata una risposta vuota. "1" è sinonimo di conferma, non di serial soggetto.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-annulla-offerta---sceneggiatura-diretta"></a>
#### 4. Annulla offerta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Una riga vuota invia una risposta vuota e chiude l'offerta attiva. Il controllo GetShopList evita di essere chiamato quando non ci sono beni, ma non distingue tra frase vuota e frase assente.

<a name="uo-sendshopreply-elenchi-shop--elenchi-di-acquisto-e-vendita"></a>
### Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Parametri:** `reply` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuosendshopreply).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](IT-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgesendshopreply): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `reply.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uosetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uosetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uosetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uosetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautobuydelay)

### Firme C#

```csharp
void UO.SetAutoBuyDelay(object? value);
```

### Scopo

ritardo degli acquisti automatici.

### Parametri

`value` — ritardo degli acquisti automatici. millisecondi. `0…65535`.

### Valore restituito

`void`.

Valore iniziale: `3`.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,SetAutoBuyDelay 0
```

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uosetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uosetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uosetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uosetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautoselldelay)

### Firme C#

```csharp
void UO.SetAutoSellDelay(object? value);
```

### Scopo

ritardo delle vendite automatiche.

### Parametri

`value` — ritardo delle vendite automatiche. millisecondi. `0…65535`.

### Valore restituito

`void`.

Valore iniziale: `3`.

### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

### Comportamento reale

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Il controller gestisce una vera offerta del venditore ricevuta dal server, applica limiti di quantità/prezzo e invia richieste di acquisto/vendita. La lettura non apre il commercio. Il ritardo è pianificato dopo la richiesta, non è Wait e non cambia una scadenza esistente. L’automazione dello script termina quando l’esecuzione finisce o viene fermata con Stop. Mantenere attiva l’esecuzione per le azioni desiderate; uno script che imposta soltanto regole e termina non lascia un controller in background.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,SetAutoSellDelay 0
```

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uoshop) · [Русский](RU-UO-Topic-shops-vendors#uoshop) · [English](EN-UO-Topic-shops-vendors#uoshop) · [Deutsch](DE-UO-Topic-shops-vendors#uoshop) · [Français](FR-UO-Topic-shops-vendors#uoshop) · [Italiano](IT-UO-Topic-shops-vendors#uoshop) · [Español](ES-UO-Topic-shops-vendors#uoshop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoshop) · [日本語](JA-UO-Topic-shops-vendors#uoshop) · [한국어](KO-UO-Topic-shops-vendors#uoshop)

<a name="uo-shop-firme-c"></a>
### Firme C#

```csharp
void UO.Shop();
```

Stampa un elenco locale delle linee commerciali.

<a name="uo-shop-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-shop-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-shop-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le righe tramite "|" per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

<a name="uo-shop-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-shop-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Stampa un elenco locale delle linee commerciali.

```csharp
UO.Shop();
```

<a name="uo-shop-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le righe tramite "|" per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](IT-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uovendormenu) · [Русский](RU-UO-Topic-shops-vendors#uovendormenu) · [English](EN-UO-Topic-shops-vendors#uovendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uovendormenu) · [Français](FR-UO-Topic-shops-vendors#uovendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uovendormenu) · [Español](ES-UO-Topic-shops-vendors#uovendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uovendormenu) · [日本語](JA-UO-Topic-shops-vendors#uovendormenu) · [한국어](KO-UO-Topic-shops-vendors#uovendormenu)

<a name="uo-vendormenu-firme-c"></a>
### Firme C#

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Utilizza un venditore o registra un hook di menu permanente.

<a name="uo-vendormenu-parametri"></a>
### Parametri

- `vendor` — Modulo con un argomento: serial/alias dell'oggetto venditore.
- `menu` — Un modulo con due argomenti: un titolo e un elemento di menu, entrambi come testo. Questa è un'operazione diversa; il primo argomento non è serial.
- `choice` — Un modulo con due argomenti: un titolo e un elemento di menu, entrambi come testo. Questa è un'operazione diversa; il primo argomento non è serial.

<a name="uo-vendormenu-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-vendormenu-comportamento"></a>
### Comportamento

- Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true indica un hook ripetibile.
- Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; l'hook registrato agisce sui successivi menù abbinati fino alla cancellazione.
- Per i moduli di menu/scelta, il gestore seleziona il primo menu il cui titolo contiene prompt, senza distinzione tra maiuscole e minuscole; SessionMenu seleziona il primo elemento il cui nome contiene una scelta, anch'essa senza distinzione tra maiuscole e minuscole. Il testo vuoto è adatto a chiunque; il testo numerico è un frammento del nome, non un indice. Una selezione riuscita invia una risposta e chiude il menu locale. Un hook singolo viene eliminato solo dopo una selezione riuscita; rimane un gancio permanente.

<a name="uo-vendormenu-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-vendormenu-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Utilizza un venditore o registra un hook di menu permanente.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true indica un hook ripetibile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; l'hook registrato agisce sui successivi menù abbinati fino alla cancellazione.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Parametri:** `vendor` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](IT-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](IT-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Parametri:** `menu` (Any), `choice` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](IT-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](IT-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](IT-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
