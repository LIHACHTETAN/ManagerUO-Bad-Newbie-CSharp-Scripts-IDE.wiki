# UO.AddType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Memorizza un nome descrittivo per il tipo grafico di un oggetto o corpo mobile. Ad esempio, dopo UO.AddType("bandage", 0x0E21), è possibile cercare o utilizzare le bende tramite il nome "bandage" senza ripetere il numerico type su ogni riga. Si tratta di un'impostazione di mappatura del nome → Graphic, non della creazione di un elemento o del ricordo di uno ID specifico.

## Sintassi esatta

```text
UO.AddType(name:Any) -> Unit
UO.AddType(name:Any, type:Any) -> Unit
```

## Parametri

- `name` — La stringa richiesta tra virgolette è il nome del tipo. Gli spazi sul bordo vengono rimossi, le maiuscole e minuscole non sono importanti: "Bandage" e "bandage" sono una voce. Stringa vuota, nome numerico, parola any, carattere | e i caratteri di controllo sono vietati. Questo è un valore di parametro, non una nuova variabile o un comando UO: anche le chiamate successive richiedono virgolette.
- `type` — Opzionale Integer 0..65535: Graphic/type, ad esempio 0x0E21 o 3617. È accettabile una stringa con un numero decimale/esadecimale o il nome di un tipo già salvato; quest'ultimo copia il suo numero attuale, non crea un collegamento tra i nomi. Non sono accettati ID della forma 0x40001001, numero negativo, frazione e nome sconosciuto. Se non ci sono argomenti, appare un cursore di selezione: cliccare sull'oggetto caricato, anche all'interno del contenitore, oppure mobile. Graphic dell'oggetto selezionato viene salvato; la superficie del terreno e la piastrella statica non sono adatte.

## Restituisce

Unit - Non esiste alcun valore restituito. Scrivere su una riga separata, senza VAR result = e senza confronto con True/1. Il comando non restituisce lo type, serial selezionato o un flag di successo. Annullando con il mouse viene mantenuta la vecchia voce; se prima non c'era un nome, rimane indefinito. La riga successiva dello script viene eseguita dopo un normale annullamento, quindi non attivare automaticamente l'azione presupponendo che l'utente abbia definitivamente selezionato un nuovo elemento.

## Comportamento

- La forma AddType(name, type) memorizza il numero immediatamente, senza cursore e senza un'azione di rete. Una ripetizione con lo stesso nome ne sostituisce il tipo. Un valore errato non distrugge la voce precedente. Il modulo AddType(name) è in attesa di essere selezionato; Esc, la sostituzione del cursore con un'altra azione o un bersaglio inappropriato lascia la voce invariata. L'arresto forzato dello script interrompe l'attesa e libera solo il cursore che gli appartiene.
- I nomi dei tipi sono mantenuti separati da AddObject: la stessa parola può rappresentare type in FindType e serial in UseObject. AddType("supply", 0x0E21) non rende di per sé valido UseObject("supply"). Per un articolo specifico, utilizzare AddObject/GetSerial; per una famiglia di articoli: AddType e parametro type.
- I nomi vengono risolti nei parametri type per FindType (tutti i moduli), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround e WaitTargetObjectType. Nelle maschere del tipo GetMobiles/FindAnyType/WaitTarget è possibile combinare i nomi tramite | o matrice; le regole notoriety rimangono separate. Le parole human/near e altri filtri FindMobile non vengono sovrascritti.
- Sono supportate anche le opzioni grafiche MassMove, MassPriceMove, AllPrice, MoveItems, AddIgnoreList/DeleteIgnoreList, SetBadObject, WaitTargetTile, Target completo, GetStaticArt e Morph. Questa non sostituisce alcun argomento numerico: quantità, prezzo, colore, livello, coordinate, distanza, serial e Basic GetType non leggere questa tabella. Wildcard -1 e 0xFFFF nei comandi di ricerca mantengono il proprio significato; AddType non modifica le condizioni di ricerca.
- Viene salvato solo Graphic, nessun colore, quantità, contenitore, nome oggetto, livello o proprietà. Due articoli dello stesso tipo di colori diversi richiedono uno color separato nella ricerca. La voce non conferma che l'elemento esiste attualmente, è disponibile o che il server consentirà l'azione.
- Nel client la tabella si riferisce allo stato attuale Basic di questo profilo ed è inclusa nel normale salvataggio del profilo. Un nuovo profilo pulito non riceve i nomi di altre persone. I nomi sono disponibili per gli script che utilizzano questo stato; Il dizionario è protetto durante la lettura e la scrittura simultanee. Le vecchie voci corrette AddType con un numero vengono trasferite automaticamente; la vecchia voce di solo nome non conteneva lo type selezionato e non può essere ripristinata.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Elabora esattamente una o due posizioni di AddType e le trasferisce a AddType.

Il comando restituisce Unit; non aggiunge più righe inutilizzate a un elenco comune.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. AddType

Controlla la stringa name. Nella seconda forma consente un numero/nome già pronto; il primo richiede IApiTypeSelectionBridge.SelectType.

Salva la voce solo dopo un valore o una selezione corretta. La cancellazione non cancella il precedente Graphic.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddType`.

#### 3. SelectType

Utilizza SelectObject con il cursore appartenente alla richiesta. Legge Graphic dell'oggetto live selezionato Entity nel flusso del gioco.

Restituisce nullable Integer: Graphic o nessuna scelta. Questo è un risultato interno, non un risultato UO.AddType.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectType`.

#### 4. ResolveType

Nei parametri specifici, type cerca prima il nome della stringa in state.Types, altrimenti utilizza una conversione numerica.

Restituisce Graphic. Non cambia la conversione generale dei numeri, delle funzioni serial e Basic.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ResolveType`.

#### 5. ParseTypeMask

Consente nomi all'interno di stringhe con | e matrici, quindi applica l'analisi della maschera esistente.

Non mescola la tabella dei tipi con notoriety; la maschera sconosciuta non si trasforma in una ricerca di tutti gli oggetti.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseTypeMask`.

I nomi vengono risolti nelle opzioni grafiche, quindi si applicano le normali regole del comando corrispondente. La creazione di un nome non esegue un'azione di gioco.


## Esempi

### Raccogli una pila d'oro trovata

```vb
SUB Main()
    # Il nome si riferisce al tipo di tutti questi stack, non solo a uno ID.
    UO.AddType("gold_stack", 0x0EED)
    VAR item = UO.FindType("gold_stack", -1, "ground", 2)
    IF item = "" THEN
        UO.Print("No loaded gold stack within 2 tiles")
        RETURN
    END IF
    # 0 significa l'intero stack; il risultato della ricerca è uno serial specifico.
    VAR moved = UO.MoveItem(item, 0, "backpack")
    IF moved = 0 THEN
        UO.Print("Move request failed")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- gold_stack - nome; 0x0EED - Graphic oro. FindType: -1 - qualsiasi colore, ground - terra, 2 - raggio di ricerca. Viene restituita la stringa serial o una stringa vuota.
- MoveItem riceve i dati serial, 0 trovati per l'intero stack e backpack come destinazione. Questo è uno stack, non tutti gli stack nel raggio. La disponibilità del trasferimento e il risultato effettivo dipendono dal server; la definizione del tipo in sé non contiene nulla.

### Usa la benda solo se hai poca salute

```vb
SUB Main()
    UO.AddType("bandage", "0x0E21")
    IF UO.Life() >= UO.MaxHP() THEN
        RETURN
    END IF
    VAR bandage = UO.FindType("bandage", -1, "backpack", -1, TRUE)
    IF bandage = "" THEN
        UO.Print("No loaded bandages in backpack")
        RETURN
    END IF
    # Prima tocca a self, poi usa l'oggetto trovato.
    UO.WaitTargetObject("self")
    UO.UseObject(bandage)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero di stringa 0x0E21 viene memorizzato come Integer Graphic. Life/MaxHP confronta il carattere HP. FindType cerca ricorsivamente qualsiasi colore nello zaino; Da -1 a distance utilizza il comportamento di ricerca standard.
- self è lo scopo dell'applicazione, bandage dopo FindType è una variabile con serial. La coda del bersaglio viene preparata prima di utilizzare l'oggetto. Lo script invia l'utilizzo e non afferma che il trattamento sia già terminato; Le regole del timer/trattamento dipendono dal server.

### Assegna il tuo strumento al mouse, applicalo come una procedura separata

```vb
SUB Main()
    # L'unica impostazione qui è fare clic sullo strumento nel contenitore.
    # Esc mantiene la stessa assegnazione; non c'è alcuna azione automatica.
    UO.AddType("my_tool")
END SUB

SUB UseSavedTool()
    # Eseguilo separatamente dopo aver configurato con successo my_tool.
    VAR used = UO.UseType("my_tool", -1, "backpack")
    IF used = 0 THEN
        UO.Print("No matching loaded tool in backpack")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Main elenca solo name, quindi il cursore si apre. Viene salvato il tipo di utensile, non il suo ID e non il suo colore. UseSavedTool è una normale procedura autonoma BASIC, non un comando integrato.
- UseType cerca un'istanza di un tipo salvato di qualsiasi colore nello zaino e lo utilizza; restituisce Integer serial o 0 se mancante. Se il nome non è mai stato definito, si tratta di un errore di argomento, non del risultato di 0. Dopo l'annullamento dell'assegnazione, Main non chiama UseSavedTool.

---

[ru](API-UO-AddType) · [en](API-UO-AddType-en) · [uk](API-UO-AddType-uk) · [de](API-UO-AddType-de) · [fr](API-UO-AddType-fr) · [it](API-UO-AddType-it) · [es](API-UO-AddType-es) · [zh-tw](API-UO-AddType-zh-tw) · [ja](API-UO-AddType-ja) · [ko](API-UO-AddType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
