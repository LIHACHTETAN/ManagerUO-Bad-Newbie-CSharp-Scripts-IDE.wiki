# UO.Buy

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea, aggiorna o cancella una regola di acquisto automatico nella lista principale Default del profilo corrente Bad Newbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; lei stessa non pronuncia buy/sell, non apre il negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](Shop-Lists).

## Sintassi esatta

```text
UO.Buy(type:Any) -> Unit
UO.Buy(type:Any, color:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any) -> Unit
UO.Buy(type:Any, color:Any, quantity:Any, maxPrice:Any, name:Any) -> Unit
```

## Parametri

- `type` — Graphic prodotto 0..65535: ad esempio 0x0F7A - Black Pearl, 0x0F51 - pugnale. Questo non è un venditore/oggetto serial o un personaggio body. Un numero negativo o un numero maggiore di 65535 viene rifiutato. Qui 0xFFFF è uno graphic specifico, non una maschera di tutti i prodotti.
- `color` — Hue del prodotto: numero negativo oppure 0xFFFF - qualsiasi; 0 - solo articoli non verniciati. Per hue esatto utilizzare 0..65534. Non utilizzare colori al di fuori di questo intervallo: un valore positivo viene convertito in ushort. -1 predefinito.
- `quantity` — Il numero di UNITÀ di merce per offerta di negozio ricevuta, non il numero di pile e non il saldo desiderato nello zaino. Il positivo è limitato a 65535. 0/negativo rimuove la regola corrispondente type+color da Default; non è “l’intera quantità”. 1 predefinito.
- `maxPrice` — Prezzo massimo di UNA unità, non dell'intera transazione. 0/negativo - nessun tetto massimo di prezzo. Sono ammessi i prodotti più costosi rispetto al limite positivo. Il prezzo non viene scambiato o modificato sul server. L'impostazione predefinita è 0.
- `name` — Sottostringa del nome PRODOTTO, senza distinzione tra maiuscole e minuscole; gli spazi sul bordo vengono rimossi, linea vuota - nessun filtro. Questo non è il nome del venditore o il nome dell'inserzione. Ad esempio, "Black Pearl" controlla il testo della posizione del negozio se il server ha inviato esattamente tale nome. L'impostazione predefinita è una stringa vuota.

## Restituisce

Unit - nessun valore. Chiamata come linea separata, senza VAR result = e senza IF. La fine della chiamata significa la fine della configurazione, non una transazione riuscita. Se non è presente alcun profilo o graphic non valido, la regola non viene creata; Non esiste un risultato numerico dell'errore. Controlla l'effettiva transazione in base al contenuto dello zaino, dell'oro e della risposta del server.

## Comportamento

- Buy accetta argomenti da 1 a 5; mancante da destra color=-1, quantity=1, maxPrice=0, name="".
- La chiave della regola è graphic e la maschera hue in Default. La chiamata ripetuta sostituisce la quantità e gli altri campi di questa regola; non aggiunge un altro limite al precedente. Senza prezzo/nome, le precedenti restrizioni su questi campi vengono rimosse.
- Regola nuova/aggiornata Enabled=true. Il cambio generale di acquisto/vendita viene impostato in base alla presenza di regole e il profilo viene salvato. L'elenco Default disabilitato stesso non si attiva automaticamente: sia la modalità generale che l'elenco devono essere abilitati nelle impostazioni. Gli altri elenchi nominati non vengono modificati.
- La lavorazione inizia quando arriva una lista di merci. Il limite viene speso in totale tra le righe corrispondenti a una regola. Per ciascuna posizione viene utilizzata la prima regola corrispondente abilitata. La riapertura del negozio dà una nuova offerta e un nuovo limite mentre la regola è attiva.
- Funziona in Full con Bad Newbie; in Classic questa automazione è disabilitata. Non sostituire nei parametri il nome NPC o il nome della lista salvata. [AutoBuyEx](API-UO-AutoBuyEx-it) aggiunge filtri prezzo/nome al momento dell'acquisto; [ClearShopList](API-UO-ClearShopList-it) ripristina completamente entrambe le automazioni.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Legge gli argomenti posizionali e li passa a SetAutoBuyRule o SetAutoSellRule.

Lo script restituisce Unit; la parola e l'anticipazione non vengono evocate.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetAutoShopRule

Trova la regola corrispondente Default, la aggiorna/elimina, salva il profilo.

La quantità <=0 cancella, >0 include la regola.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetAutoShopRule`.

#### 3. SelectVendorItems

Successivamente abbina le stringhe ricevute da NPC alle regole abilitate rispetto al limite totale per regola.

Seleziona serial e quantità da richiedere; il risultato della transazione è determinato dal server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BackNewbieAutomationManager.cs`; функция `SelectVendorItems`.

L'installazione e la transazione successiva sono fasi diverse. Lo script seguente non attende il risultato fittizio Buy/Sell.


## Esempi

### Preparare l'acquisto di una unità di reagente

```vb
SUB Main()
    # Standard type Black Pearl; la squadra mantiene la regola.
    UO.Buy(0x0F7A)
    # Ora vai su NPC e apri Buy tramite il suo menu/discorso.
    # Il completamento dello script non rimuove la regola dal profilo.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0F7A - Reagente graphic, non ID NPC. Quantità: 1; colore: qualsiasi. Non è specificato alcun tetto massimo di prezzo in questo modulo. Lo script in sé non dice nulla e non apre il negozio. La regola continua ad applicarsi per le frasi successive finché non la modifichi/disattivi.

### Imposta una fornitura di reagenti per un'offerta del negozio

```vb
SUB Main()
    # hue 0 esatto, limite 20 in totale per le linee adatte.
    UO.Buy(0x0F7A, 0, 20, 5, "Black Pearl")
    # Per fare trading, apri Buy; poi controlla l'oro e lo zaino.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 20 - massimo in una risposta dal negozio e non "portare la quantità a 20". 5 è il prezzo per unità, "Black Pearl" è una sottostringa del nome del prodotto. Se il server chiama il reagente in modo diverso, cambiare il filtro o passare "". La mancanza di beni, denaro e regole del server determinano il risultato.

### Elimina le regole selezionate senza reimpostare gli elenchi rimanenti

```vb
SUB DisableReagentRule(itemType)
    # 0: elimina la regola di questo type con una maschera di qualsiasi hue.
    UO.Buy(itemType, -1, 0)
END SUB

SUB Main()
    DisableReagentRule(0x0F7A) # Black Pearl.
    DisableReagentRule(0x0F84) # Garlic.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'assistente accetta graphic. Vengono eliminate solo le regole Default con AnyHue; le singole regole hue=0 vengono mantenute. Ciò non annulla un accordo già inviato al server. Per rimuovere un colore esatto, passa lo stesso hue con cui hai creato la regola.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Buy) · [en](API-UO-Buy-en) · [uk](API-UO-Buy-uk) · [de](API-UO-Buy-de) · [fr](API-UO-Buy-fr) · [it](API-UO-Buy-it) · [es](API-UO-Buy-es) · [zh-tw](API-UO-Buy-zh-tw) · [ja](API-UO-Buy-ja) · [ko](API-UO-Buy-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
