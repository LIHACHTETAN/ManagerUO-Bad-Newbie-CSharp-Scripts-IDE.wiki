# UO.AllPrice

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità, quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del server. Il secondo parametro filtra lo TYPE dell'articolo.

## Sintassi esatta

```text
UO.AllPrice() -> Unit
UO.AllPrice(price:Any) -> Unit
UO.AllPrice(price:Any, type:Any) -> Unit
```

## Parametri

- `price` — Il primo parametro è il prezzo intero per l'intero item/stack esposto, da 0 a 2147483647. 125 significa che il prezzo è 125. 0 - prezzo chiaramente zero (gratuito se consentito dal server), nessuno spegnimento. Un valore negativo disattiva la modalità; Si consiglia UO.AllPrice() senza argomenti.
- `type` — Il secondo parametro opzionale è TYPE/Graphic da 0 a 65535, un numero o una stringa hex, ad esempio 0x0EED. 0 o assenza: qualsiasi tipo. Serial dell'articolo e il nome dell'oggetto non corrispondono. Il colore non viene filtrato.

## Restituisce

Unit: nessun valore. Activate AllPrice segnala l'accensione. La riga sent price riporta la risposta inviata, non l'accettazione del prezzo confermato dal server.

## Comportamento

- Moduli: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). In chat con il prefisso standard: ,allprice 125 0x0EED. Per la chiave, utilizzare Basic Command.
- La modalità si applica ai trasferimenti successivi finché non viene disattivata. Una richiesta di prezzo già in sospeso prima dell'inclusione/trasferimento non viene soddisfatta automaticamente. Non risponde alle richieste di ridenominazione del fornitore/negozio.
- Richiede che il contenitore appartenga ad un altro personaggio noto al client/NPC. Il diritto di gestire il venditore e l'accettabilità del prezzo vengono controllati dal server. Lo zaino normale del personaggio, il baule a terra e il terreno non ricevono un prezzo automatico.
- Per un fornitore standard, la richiesta di prezzo cliloc 1043303 viene riconosciuta indipendentemente dalla lingua del cliente. Sono supportati anche i messaggi di testo del sistema che iniziano con Type in a price, Enter a price, Enter the price, Inserisci prezzo o Inserisci prezzo. Viene lasciato un invito sconosciuto per la risposta manuale.
- Sono supportate le richieste server ASCII e Unicode. Se l'invito non arriva entro 10 secondi, la risposta differita viene annullata. Durante un trasferimento collettivo anche la coda si ferma. Le risposte già inviate non verranno ritirate.
- Un altro articolo di TYPE non riceve un prezzo. Se MassMove è abilitato, l'invio successivo attende l'elaborazione della richiesta di prezzo; una richiesta sconosciuta o inappropriata interrompe la coda per evitare di confondere gli elementi.
- AllPrice() cancella i prezzi in sospeso e disattiva la modalità. TerminateAll(), abbandonare, morire o cambiare carta ripristinano anche il prezzo automatico. Questo comando non modifica i prezzi dei prodotti già elencati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità, quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del server. Il secondo parametro filtra il TYPE dell'articolo. In questa fase vengono chiamati `AllPrice`. Moduli: UO.AllPrice(), UO.AllPrice(price), UO.AllPrice(price,type). In chat con il prefisso standard: ,allprice 125 0x0EED. Per la chiave, utilizzare Basic Command. La modalità si applica ai trasferimenti successivi finché non viene disattivata. Una richiesta di prezzo già in sospeso prima dell'inclusione/trasferimento non viene soddisfatta automaticamente. Non risponde alle richieste di ridenominazione del fornitore/negozio. Richiede che il contenitore appartenga ad un altro personaggio noto al client/NPC. Il diritto di gestire il venditore e l'accettabilità del prezzo vengono controllati dal server. Lo zaino normale del personaggio, il baule a terra e il terreno non ricevono un prezzo automatico. Per un fornitore standard, la richiesta di prezzo cliloc 1043303 viene riconosciuta indipendentemente dalla lingua del cliente. Sono supportati anche i messaggi di testo del sistema che iniziano con Type in a price, Enter a price, Enter the price, Inserisci prezzo o Inserisci prezzo. Viene lasciato un invito sconosciuto per la risposta manuale. Sono supportate le richieste server ASCII e Unicode. Se l'invito non arriva entro 10 secondi, la risposta ritardata viene annullata. Durante un trasferimento collettivo anche la coda si ferma. Le risposte già inviate non verranno ritirate. Un altro articolo TYPE non riceve un prezzo. Se MassMove è abilitato, l'invio successivo attende l'elaborazione della richiesta di prezzo; una richiesta sconosciuta o inappropriata interrompe la coda per evitare di confondere gli elementi. AllPrice() cancella i prezzi in sospeso e disattiva la modalità. TerminateAll(), abbandonare, morire o cambiare carta ripristinano anche il prezzo automatico. Questo comando non modifica i prezzi dei prodotti già elencati.

```csharp
case "allprice":
                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,
                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. AllPrice

Il metodo `AllPrice` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void AllPrice(int price, int type)
            => Invoke(() => _manager.VendorPricer.Configure(price, type));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AllPrice`.

Risultato del comando esterno: Unit: nessun valore. Activate AllPrice segnala l'accensione. La riga sent price riporta la risposta inviata, non l'accettazione del prezzo confermato dal server.


## Esempi

### Un prezzo per gli articoli successivi di qualsiasi tipo

```vb
# Un prezzo per gli articoli successivi di qualsiasi tipo
#
# Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del
# tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità,
# quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del
# server. Il secondo parametro filtra lo TYPE dell'articolo.
#
# Unit: nessun valore. Activate AllPrice segnala l'accensione. La riga sent price riporta la
# risposta inviata, non l'accettazione del prezzo confermato dal server.

# price=125 - il prezzo di ciascun item nella sua interezza. Manca type: qualsiasi tipo è
# adatto.
# Dopo il lancio, aggiungi manualmente l'articolo all'inventario del tuo fornitore. Il cliente
# risponderà a una richiesta di prezzo con 125. Ogni articolo successivo riceve lo stesso prezzo
# finché non viene spento.
# Print assomiglia solo all'azione; Questa procedura in sé non trasferisce nulla.

SUB PriceNewGoods()
    UO.AllPrice(125)
    UO.Print('Drop goods into your vendor inventory')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- price=125 - il prezzo di ciascun item nella sua interezza. Manca type: qualsiasi tipo è adatto.
- Dopo il lancio, aggiungi manualmente l'articolo all'inventario del tuo fornitore. Il cliente risponderà a una richiesta di prezzo con 125. Ogni articolo successivo riceve lo stesso prezzo finché non viene spento.
- Print assomiglia solo all'azione; Questa procedura in sé non trasferisce nulla.

### Prezzo automatico solo per una determinata tipologia

```vb
# Prezzo automatico solo per una determinata tipologia
#
# Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del
# tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità,
# quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del
# server. Il secondo parametro filtra lo TYPE dell'articolo.
#
# Unit: nessun valore. Activate AllPrice segnala l'accensione. La riga sent price riporta la
# risposta inviata, non l'accettazione del prezzo confermato dal server.

# salePrice viene trasmesso come price=250. itemType viene trasmesso come type=0x0F7A, non
# serial di un prodotto separato.
# Il prezzo 250 si riferisce all'intera pila esposta. Il comando non moltiplica il prezzo per il
# numero di unità al suo interno.
# Altri tipi rimangono senza risposta automatica. Per loro, inserisci il prezzo manualmente o
# includi AllPrice con un filtro diverso.

SUB PriceOnlyOneType()
    VAR itemType = '0x0F7A'
    VAR salePrice = 250
    UO.AllPrice(salePrice, itemType)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- salePrice viene trasmesso come price=250. itemType viene trasmesso come type=0x0F7A, non serial di un prodotto separato.
- Il prezzo 250 si riferisce all'intera pila esposta. Il comando non moltiplica il prezzo per il numero di unità al suo interno.
- Altri tipi rimangono senza risposta automatica. Per loro, inserisci il prezzo manualmente o includi AllPrice con un filtro diverso.

### Visualizza esplicitamente gli articoli gratuitamente

```vb
# Visualizza esplicitamente gli articoli gratuitamente
#
# Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del
# tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità,
# quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del
# server. Il secondo parametro filtra lo TYPE dell'articolo.
#
# Unit: nessun valore. Activate AllPrice segnala l'accensione. La riga sent price riporta la
# risposta inviata, non l'accettazione del prezzo confermato dal server.

# price=0: invia la stringa 0 al server come prezzo. Questo non significa cancellare il dialogo
# o spegnere il sistema.
# type=0x0F7A limita il prezzo gratuito a questa tipologia. Il comportamento della vendita
# gratuita dipende dalle regole del server.

SUB FreeGoods()
    UO.AllPrice(0, '0x0F7A')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- price=0: invia la stringa 0 al server come prezzo. Questo non significa cancellare il dialogo o spegnere il sistema.
- type=0x0F7A limita il prezzo gratuito a questa tipologia. Il comportamento della vendita gratuita dipende dalle regole del server.

### Disabilita la tariffazione automatica

```vb
# Disabilita la tariffazione automatica
#
# Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del
# tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità,
# quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del
# server. Il secondo parametro filtra lo TYPE dell'articolo.
#
# Unit: nessun valore. Activate AllPrice segnala l'accensione. La riga sent price riporta la
# risposta inviata, non l'accettazione del prezzo confermato dal server.

# Nessun argomento: la modalità è disattivata e le risposte in sospeso vengono eliminate.
# Il prezzo già impostato dal server non cambia. L'utente compila personalmente la successiva
# richiesta di prezzo.

SUB StopPricing()
    UO.AllPrice()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento: la modalità è disattivata e le risposte in sospeso vengono eliminate.
- Il prezzo già impostato dal server non cambia. L'utente compila personalmente la successiva richiesta di prezzo.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-AllPrice) · [en](API-UO-AllPrice-en) · [uk](API-UO-AllPrice-uk) · [de](API-UO-AllPrice-de) · [fr](API-UO-AllPrice-fr) · [it](API-UO-AllPrice-it) · [es](API-UO-AllPrice-es) · [zh-tw](API-UO-AllPrice-zh-tw) · [ja](API-UO-AllPrice-ja) · [ko](API-UO-AllPrice-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
