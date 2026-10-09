# UO.Sell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea, aggiorna o cancella una regola di vendita automatica nella lista principale Default del profilo corrente Bad Newbie. Il comando configura l'elaborazione futura dell'offerta del venditore NPC; lei stessa non pronuncia buy/sell, non apre il negozio e non conferma la transazione. Procedura completa: [elenchi dei negozi](Shop-Lists).

## Sintassi esatta

```text
UO.Sell(type:Any) -> Unit
UO.Sell(type:Any, color:Any) -> Unit
UO.Sell(type:Any, color:Any, quantity:Any) -> Unit
```

## Parametri

- `type` — Graphic prodotto 0..65535: ad esempio 0x0F7A - Black Pearl, 0x0F51 - pugnale. Questo non è un venditore/oggetto serial o un personaggio body. Un numero negativo o un numero maggiore di 65535 viene rifiutato. Qui 0xFFFF è uno graphic specifico, non una maschera di tutti i prodotti.
- `color` — Hue del prodotto: numero negativo oppure 0xFFFF - qualsiasi; 0 - solo articoli non verniciati. Per hue esatto utilizzare 0..65534. Non utilizzare colori al di fuori di questo intervallo: un valore positivo viene convertito in ushort. -1 predefinito.
- `quantity` — Il numero di UNITÀ di merce per offerta di negozio ricevuta, non il numero di pile e non il saldo desiderato nello zaino. Il positivo è limitato a 65535. 0/negativo rimuove la regola corrispondente type+color da Default; non è “l’intera quantità”. 1 predefinito.

## Restituisce

Unit - nessun valore. Chiamata come linea separata, senza VAR result = e senza IF. La fine della chiamata significa la fine della configurazione, non una transazione riuscita. Se non è presente alcun profilo o graphic non valido, la regola non viene creata; Non esiste un risultato numerico dell'errore. Controlla l'effettiva transazione in base al contenuto dello zaino, dell'oro e della risposta del server.

## Comportamento

- Sell accetta argomenti da 1 a 3; mancante da destra color=-1, quantity=1.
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

### Consenti la vendita di un pugnale

```vb
SUB Main()
    # Controllare il prodotto prima di accenderlo: la regola è salvata nel profilo.
    UO.Sell(0x0F51)
    # Ora apri Sell da NPC, che sta acquistando questo oggetto.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0F51 - Pugnale graphic, qualsiasi hue, 1 - uno per offerta. Il team non seleziona uno serial specifico e non testa l'utilità/il valore dell'oggetto. Seleziona l'esatto type/color del tuo articolo.

### Vendi solo abiti di un certo colore

```vb
SUB Main()
    # Abiti Graphic, hue esatto 0x0044, fino a unità 5 per offerta.
    UO.Sell(0x1F03, 0x0044, 5)
    # Apri Sell; la veste di un altro hue non rientra in questa regola.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x1F03 è un esempio di veste graphic standard, 0x0044 è un esempio di hue. Sostituiscili entrambi con il tuo prodotto. 5 - unità, non prezzo; il prezzo minimo e i parametri del nome Sell/AutoSell non sono accettati. Il server deve includere l'articolo nell'offerta di vendita.

### Disabilita due tipi di vendite prima di passare a NPC

```vb
SUB RemoveSaleRule(itemType, hue)
    # Un conteggio pari a zero rimuove esattamente la regola corrispondente.
    UO.Sell(itemType, hue, 0)
END SUB

SUB Main()
    RemoveSaleRule(0x0F51, -1)     # Pugnali di qualsiasi hue.
    RemoveSaleRule(0x1F03, 0x0044) # Solo il colore specificato della veste.
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nome della procedura è arbitrario; itemType e hue sono i suoi parametri. Vengono mantenute altre regole, acquisti ed elenchi con nomi personalizzati. Se anche un'altra lista abilitata vende questi articoli, disabilita la regola corrispondente in essa tramite le impostazioni.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-Sell) · [en](API-UO-Sell-en) · [uk](API-UO-Sell-uk) · [de](API-UO-Sell-de) · [fr](API-UO-Sell-fr) · [it](API-UO-Sell-it) · [es](API-UO-Sell-es) · [zh-tw](API-UO-Sell-zh-tw) · [ja](API-UO-Sell-ja) · [ko](API-UO-Sell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
