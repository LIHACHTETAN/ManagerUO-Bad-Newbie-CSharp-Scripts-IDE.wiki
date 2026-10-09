# UO.AttackNearest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Seleziona un bersaglio di combattimento adatto e lo passa al gestore dell'attacco. I filtri limitano i caratteri accettabili; classMask personalizzato imposta la priorità dell'attrezzatura e della classe, nearest: scelta all'interno di una classe.

## Sintassi esatta

```text
UO.AttackNearest(notoriety:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any) -> Integer
UO.AttackNearest(notoriety:Any, distance:Any, body:Any, maxZ:Any, nearest:Any, color:Any, classMask:Any, aliveOnly:Any, visibleOnly:Any) -> Integer
```

## Parametri

- `notoriety` — Stato della relazione del personaggio ricevuto dal server: 0 - sconosciuto, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Il numero indica uno stato; "5|6" o una serie di numeri: uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "any", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona Enemy e non seleziona automaticamente alcun NPC/mostro; i valori effettivi dipendono dal server.
- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `body` — Corpo del personaggio Graphic/NPC, non ID di un personaggio specifico e non type dell'armatura indossata. Un numero, una stringa hex, una stringa "0x0190|0x0191" o una matrice di numeri. 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. La maschera unisce entrambi i corpi. L'elenco non include automaticamente altre razze, fantasmi o trasformazioni; [tabella corpi standard](API-human). Un numero negativo (-1 per impostazione predefinita), 0xFFFF, "any", una stringa vuota o un array vuoto separatamente - qualsiasi corpo. Il testo sconosciuto senza un numero valido produce un risultato vuoto.
- `maxZ` — Massimo abs (bersaglio Z - Z del tuo personaggio) compreso, in unità del mondo Z. Questo non è il numero di piani o celle X/Y. maxZ=4 con il lettore Z 10 consente a Z di colpire 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene utilizzato UO.FindVertical(). Sulle scale, pari a Z puoi eliminare il bersaglio desiderato. Anche una piccola differenza Z non dimostra l'accessibilità del pavimento.
- `nearest` — true/1 utilizza per impostazione predefinita il carattere corrispondente più vicino; la stessa distanza è consentita dai serial più piccoli. false/0 salva il primo oggetto adatto nell'ordine dell'elenco dei clienti, non seleziona quello più lontano. Con classMask vale prima la priorità della classe e poi la distanza all'interno della classe.
- `color` — Hue di mobile stesso: Integer o stringa numerica/hex. Numero negativo (-1 per impostazione predefinita) e 0xFFFF: qualsiasi hue; 0 è esattamente hue 0 e nessun valore. Non il colore della striscia notoriety o la tonalità dei vestiti. Questo parametro non controlla il colore del capo indossato.
- `classMask` — Nomi di regole predefinite da UO.SetClassMask nello stesso script runtime. Ad esempio, "DTMH|hunter|spare" - priorità da sinistra a destra; è consentito anche un array di stringhe. Qualsiasi nome, il caso non è importante. Separatori di riga: |, virgola o ;. Qualsiasi nome sconosciuto/elemento vuoto all'interno dell'elenco deseleziona l'intera selezione: risultato 0, nessun attacco. Questa non è una maschera di bit numerica: 7 non significa tre classi. Un argomento mancante, -1, "-1", "any", "all" o una stringa vuota disabilita separatamente il filtro della classe. Mage/Tank/Archer non sono integrati: senza registrare tali regole non ci saranno corrispondenze.
- `aliveOnly` — true/1 esclude mobiles con IsDead != 0; false/0 non aggiunge questa condizione per impostazione predefinita. Non confrontare HP con zero, non cercare oggetti cadaveri e non garantire che il bersaglio rimanga in vita dopo essere stato evocato.
- `visibleOnly` — true/1 richiede IsVisible=1 in base allo stato attuale di ClassicUO; false/0 non aggiunge una condizione per impostazione predefinita. Questa è la visibilità dell'oggetto caricato per il client, non un controllo della linea di vista/muro. Per il controllo geometrico è disponibile uno UO.CheckLOS separato con coordinate; il server potrebbe ancora rifiutare l'azione.

## Restituisce

Integer - serial dello mobile selezionato, o 0 quando non esiste un target adatto o classMask non è valido. Questa non è la bandiera 1/0, non lo body/type, non la distanza o la conferma del colpo. Dai un'occhiata a enemy <> 0; enemy = true confronta ID con 1 e qui non è corretto. Se ID è diverso da zero, il gestore ClassicUO può ancora mostrare la conferma dell'attacco Innocent; il server può rifiutare l'azione.

## Comportamento

- Ricerca locale: solo mobiles già scaricato. Viene preso in considerazione Ignore; self è escluso, ad eccezione dell'esplicito includeSelf=true nei comandi che lo supportano. I contenitori e gli articoli non sono mobiles.
- Le condizioni si applicano insieme (AND). Le alternative valide all'interno di body/notoriety sono combinate tramite OR. La ricerca non cambia FindItem, FindCount e GetFoundItems.
- In body/notoriety la maschera con i numeri validi utilizza esattamente questi: "any|5" la limita comunque al valore 5. Gli elementi vuoti/non validi accanto ai numeri validi vengono ignorati. Per nessuna limitazione, trasferire -1 separatamente. Non trasferire questa regola a classMask: un nome di classe sconosciuto rifiuta l'intero elenco.
- Le squadre non aprono un'area del mondo, non corrono verso la meta e non controllano la percorribilità del percorso. Tra la selezione e l'elaborazione del server, lo stato del mondo può cambiare.
- La trasmissione di true e 1 è equivalente anche per i flag, false e 0. Anche altri numeri diversi da zero vengono convertiti in true, ma 8/9 non sono modalità separate; utilizzare true/false trasparenti.
- Il nome è un'etichetta personalizzata, non una professione di server. Puoi chiamare la regola DTMH, my_group o qualsiasi altra parola. Il motore non determina le abilità/classi sul server in base al nome del personaggio.
- In required, uno type o un flat array significa almeno una cosa dall'elenco. Un array di gruppi significa: hai bisogno di almeno una cosa da CIASCUN gruppo. Ad esempio, [cuoio, doghe] richiede pelle E un bastone. Si tratta di un insieme di alternative e non di un obbligo di indossare l'intero guardaroba elencato.
- Qualsiasi oggetto equipaggiato da forbidden esclude il personaggio da questa regola, anche con required completato. La pelle più lo chain proibito non supera la regola della pelle. Altre regole continuano a essere testate.
- Vengono presi in considerazione solo i capi caricati indossati sugli strati 1..24 ad eccezione dello zaino 21. Il contenuto dello zaino/baule, del supporto 25, del negozio 26..28 e della banca 29 non è considerato abbigliamento. Confronta graphic/type; Qui non vengono utilizzati gli elementi serial, nome e hue.
- L'elenco non corrisponde senza l'attrezzatura adeguata caricata. L'assenza di un articolo proibito nei dati locali non dimostra la sua assenza sul server se il server non ha ancora inviato l'apparecchiatura. Il client non indovina i dati nascosti.
- Le regole appartengono a uno script runtime, comprese le sue funzioni e Include; non vengono trasferiti ad altri lanci indipendenti e non vengono salvati nel profilo. Quando si ricomincia, definirli nuovamente, ad esempio mediante la procedura di configurazione generale. SetClassMask ripetuto sostituisce la regola con lo stesso nome, solo dopo che i nuovi dati sono stati completamente verificati.
- Gli array vengono copiati durante la registrazione. La modifica dell'array originale non cambia la regola: ripeti SetClassMask. Più regole di corrispondenza vengono risolte in base all'ordine dei nomi in classMask. Non esistono tabelle standard per l'abbigliamento del server.
- Sono supportati gli argomenti posizionali 1..9. Puoi saltare la coda; per specificare classMask, è necessario passare i primi sei argomenti. Utilizzare il nome VAR per vedere il significato di ciascuna posizione.
- Viene selezionato un bersaglio e l'attacco viene inviato una volta. Questo non è un ciclo di combattimento automatico. Senza classMask, il filtro dell'apparecchiatura e la lettura dell'articolo non vengono eseguiti.
- Prima i filtri generali, poi la priorità da sinistra a destra, poi nearest. nearest=false mantiene ancora la priorità della classe, ma all'interno della prima classe corrispondente seleziona il primo mobile nell'elenco del client.
- Il vecchio tentativo di cercare una sottostringa in un nome/titolo è stato sostituito dalle regole dell'equipaggiamento. Sposta tali script in SetClassMask esplicito; Il nome del personaggio non lo identifica più come una classe specifica.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. CompactAttackNearest

Analizza nove valori posizionali e i relativi valori predefiniti.

Non crea un proprio ciclo di combattimento.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactAttackNearest`.

#### 2. TryResolveClassRules

Risolve tutti i nomi nello snapshot delle regole una volta. Un nome sconosciuto rifiuta l'intero elenco.

Nessuna sostituzione con filtro vuoto o ricerca per nome mobile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `TryResolveClassRules`.

#### 3. FilterMobiles

Escluso self/Ignore; controlla distance, notoriety, body, maxZ, color, aliveOnly, visibleOnly.

I filtri vengono applicati fino alla priorità della classe.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 4. GetWornTypes

In uno streaming di gioco, in una chiamata, rimuove graphic di oggetti usurati.

Passa attraverso l'attrezzatura di uno mobile, non tutti gli articoli del mondo; non richiede nulla dal server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetWornTypes`.

#### 5. SelectClassCandidate

Un passaggio tra i candidati: il numero della classe inferiore, quindi la distanza e serial.

Non è necessario ordinare completamente l'elenco. Quando nearest=false viene salvato il primo all'interno della classe.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SelectClassCandidate`.

#### 6. Attack

Chiamate GameActions.Attack, inclusa la conferma di routine di un attacco potenzialmente criminale.

Il risultato ID indica la selezione del bersaglio, non un colpo andato a segno.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Il costo dipende dal numero di candidati caricati, dai loro effetti personali e dalle regole. Non ci sono nuovi thread, attese o polling di rete per le apparecchiature.


## Esempi

### Enemy più vicino in cinque celle: forma abbreviata

```vb
SUB Main()
    # 5 = Enemy per notoriety; secondo 5 = raggio, questi sono parametri diversi.
    VAR enemy = UO.AttackNearest(5, 5)
    IF enemy = 0 THEN
        # In questo caso non c'è stato nessun attacco.
        RETURN
    END IF
    # Ricordiamo ID del target già selezionato per le prossime azioni dello script.
    UO.AddObject("combat_target", enemy)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- body=-1, maxZ=FindVertical(), nearest=true, color=-1, classMask disabilitato, aliveOnly=false, visibleOnly=false. Per essere sicuri di escludere le persone morte, utilizza il modulo completo sottostante.

### Solo dati corpi e stessa altezza: tutte le bandiere senza classi

```vb
SUB Main()
    # Ciascuna variabile corrisponde a una posizione di chiamata di seguito.
    VAR status = "5|6"          # Articolo Enemy o Murderer, non 5th/6th.
    VAR radius = 8              # Celle Radius 8, nessun ritardo.
    VAR bodies = "0x0190|0x0191" # Solo questi due body; non un tipo di armatura.
    VAR heightTolerance = 0     # Lo Z del bersaglio deve corrispondere allo Z del giocatore.
    VAR chooseNearest = true    # Filtrato più vicino.
    VAR bodyHue = -1            # I corpi Hue non sono limitati; 0 significherebbe hue 0.
    VAR equipmentClasses = -1   # Nessun filtro prioritario per abbigliamento/classe.
    VAR requireAlive = true
    VAR requireVisible = true
    VAR enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible)
    IF enemy <> 0 THEN
        UO.AddObject("enemy_same_height", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- maxZ=0 è utile per confronti rigorosi di altezza, ma potrebbe tagliare il bersaglio su un gradino. visibleOnly non controlla il muro. Tutti e nove gli argomenti sono firmati; restituisce ID, non true.

### I vostri nomi, le vostre cose e l'ordine di attacco

```vb
FUNCTION Gear(ParamArray values())
    # Restituisce un array di valori passati, senza effettuare ricerche nel gioco.
    RETURN values
END FUNCTION

SUB Main()
    # graphic/type approssimativo. Controlla i tuoi articoli utilizzando Info/GetType.
    # L'elenco contiene solo i tipi consentiti, non si tratta di elementi serial.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: un articolo da leather E uno da staves; chain è vietato.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # cacciatore: un oggetto da bows; Non limitiamo altre cose.
    UO.SetClassMask("охотник", bows)
    # pesante: almeno un piatto elencato.
    UO.SetClassMask("тяжёлый", plate)

    VAR notoriety = "5|6"     # Enemy O Murderer.
    VAR distance = 12         # Fino a 12 celle X/Y comprese.
    VAR body = -1             # Qualsiasi corpo, non solo human.
    VAR maxZ = 8              # La differenza di altezza non è superiore alle unità 8 Z.
    VAR nearest = true        # Prima classe disponibile INTERNA più vicina.
    VAR color = -1            # Qualsiasi corpo hue, i vestiti di hue non vengono filtrati.
    VAR classMask = "DTMH|тяжёлый|охотник"
    VAR aliveOnly = true      # Eliminiamo i morti mobiles.
    VAR visibleOnly = true    # Visibile al cliente; questo non è CheckLOS.
    VAR enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)
    IF enemy = 0 THEN
        UO.Print("No matching enemy; no attack sent")
        RETURN
    END IF
    # AttackNearest ha già inviato il bersaglio al gestore dell'attacco; il secondo Attack non è necessario.
    UO.AddObject("selected_enemy", enemy)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DTMH viene selezionato per primo; solo se non ci sono DTMH adatti - pesanti, allora cacciatore. DTMH su celle 10 ha la priorità rispetto a quello pesante su celle 2. Per invertire l'ordine modificare la riga classMask. Dei due DTMH viene selezionato quello più vicino.
- Gear è una funzione utente completamente ridotta BASIC, non un comando separato UO. I due array in Gear(leather, staves) formano due gruppi richiesti. L'aggiunta della tipologia a leather amplia le alternative; non richiede di indossare due articoli in pelle.

### nearest=false: il primo della lista, non il più lontano

```vb
SUB Main()
    # Non è necessario ordinare in base alla distanza; chiediamo Enemy, vivo e visibile.
    VAR sortByDistance = false
    VAR target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true)
    IF target = 0 THEN
        RETURN
    END IF
    UO.AddObject("current_enemy", target)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 10 - raggio, 4 - differenza consentita Z, entrambi -1 dopo il flag disabilitano color e classMask. L'ordine dell'elenco dei clienti non è garantito tra gli aggiornamenti mondiali. Per una prossimità prevedibile, utilizzare true.

### Riordina i gruppi personalizzati

```vb
FUNCTION Gear(ParamArray values())
    # Restituisce un array di valori passati, senza effettuare ricerche nel gioco.
    RETURN values
END FUNCTION

SUB Main()
    # graphic/type approssimativo. Controlla i tuoi articoli utilizzando Info/GetType.
    # L'elenco contiene solo i tipi consentiti, non si tratta di elementi serial.
    VAR leather = Gear(0x13C4, 0x13C7)
    VAR staves = Gear(0x0DF0, 0x0E81)
    VAR chain = Gear(0x13BF, 0x13C0)
    VAR plate = Gear(0x1415, 0x1411)
    VAR bows = Gear(0x13B2, 0x0F50)
    # DTMH: un articolo da leather E uno da staves; chain è vietato.
    UO.SetClassMask("DTMH", Gear(leather, staves), chain)
    # cacciatore: un oggetto da bows; Non limitiamo altre cose.
    UO.SetClassMask("охотник", bows)
    # pesante: almeno un piatto elencato.
    UO.SetClassMask("тяжёлый", plate)

    # Stessi vestiti, ma ora il cacciatore è più importante di DTMH.
    VAR priority = "охотник|DTMH|тяжёлый"
    VAR enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true)
    IF enemy <> 0 THEN
        UO.AddObject("priority_enemy", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cambia solo l'ordine delle etichette: non è necessario aggiungere nuove tabelle o nomi di abbigliamento al cliente. Per impedire a fallback di essere pesante, rimuovilo da priority.

---

[ru](API-UO-AttackNearest) · [en](API-UO-AttackNearest-en) · [uk](API-UO-AttackNearest-uk) · [de](API-UO-AttackNearest-de) · [fr](API-UO-AttackNearest-fr) · [it](API-UO-AttackNearest-it) · [es](API-UO-AttackNearest-es) · [zh-tw](API-UO-AttackNearest-zh-tw) · [ja](API-UO-AttackNearest-ja) · [ko](API-UO-AttackNearest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
