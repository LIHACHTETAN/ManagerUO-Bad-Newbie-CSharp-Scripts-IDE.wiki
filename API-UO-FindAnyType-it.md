# UO.FindAnyType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova lo mobile caricato più vicino con uno dei corpi graphic indicati. Utilizzato per cercare un tipo specifico di creatura. Questa squadra non cerca oggetti nel baule o per terra: richiedono FindType/FindList.

## Sintassi esatta

```text
UO.FindAnyType(distance:Any, type:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any) -> Integer
UO.FindAnyType(distance:Any, type:Any, type2:Any, type3:Any, type4:Any, type5:Any, type6:Any, type7:Any, type8:Any, type9:Any, type10:Any, type11:Any, type12:Any, type13:Any, type14:Any, type15:Any, type16:Any, type17:Any, type18:Any, type19:Any, type20:Any, type21:Any, type22:Any, type23:Any, type24:Any, type25:Any, type26:Any, type27:Any, type28:Any, type29:Any, type30:Any, type31:Any) -> Integer
```

## Parametri

- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `type` — Graphic corpo mobile, non serial e non graphic articolo. Numero 0..65534 o stringa hex, ad esempio 0x003B. Più valori vengono combinati come OR: il numero 5, la stringa "5|6" o un array semplice di numeri/stringhe numeriche. È possibile combinare array flat e argomenti individuali. L’ordine dei valori non dà priorità. Sono esclusi i token non numerici; una maschera completamente errata non trova nulla. Gli array nidificati non sono numeri e vengono ignorati come elementi non validi; le maschere multidimensionali non sono supportate.
- `type2` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type3` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type4` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type5` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type6` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type7` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type8` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type9` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type10` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type11` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type12` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type13` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type14` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type15` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type16` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type17` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type18` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type19` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type20` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type21` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type22` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type23` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type24` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type25` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type26` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type27` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type28` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type29` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type30` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.
- `type31` — Maschera aggiuntiva opzionale type; stesse forme di type. Si combina con i precedenti tramite OR, non imposta un raggio separato, hue, Z o priorità.

## Restituisce

Integer - serial dello mobile o 0 selezionato, se non ce n'è uno adatto. Questo è ID, non graphic/type, il numero di oggetti trovati o TRUE/FALSE: usa IF found <> 0 THEN, non found = TRUE. Una volta trovato, ID può essere passato a UO.AddObject, UO.Attack o UO.Follow, ma ogni azione di gioco viene chiamata separatamente.

## Comportamento

- La ricerca legge solo mobiles già scaricato dal client; Sono esclusi i record distrutti e Ignore. La chiamata in sé non apre target, non attacca, non raggiunge il bersaglio e non richiede oggetti remoti dal server.
- La distanza è geometrica max(abs(dx),abs(dy)), non la lunghezza del percorso. La vicinanza non garantisce l'assenza di un muro o l'accessibilità ad un altro piano. Le condizioni possono cambiare al momento della restituzione.
- La vita, la furtività e la linea di vista non vengono controllate automaticamente. Se sono importanti, usa GetMobiles con aliveOnly/visibleOnly o i tuoi assegni. Lo stato Enemy di un server non rende idoneo alcun NPC.
- Non cambia FindItem, FindCount o GetFoundItems. Questi campi possono contenere i risultati di un altro comando precedente: utilizzare direttamente lo ID restituito.
- Da 2 a 32 argomenti: distance e a 31 maschere type. Un array piatto consente di passare più valori. Ogni valore successivo dopo type è ancora body/type, non hue o notoriety.
- Questa squadra non ha un filtro Z, notoriety, razza del giocatore o classe di abbigliamento. Self NON è escluso: se il tuo graphic è incluso nella maschera e self non è in Ignore, puoi ottenere il tuo serial ad una distanza di 0.
- Seleziona quello più vicino; la stessa distanza è consentita dai serial più piccoli. -1/any/0xFFFF/una maschera vuota senza tipi concreti fornisce 0: Il comando richiede almeno uno type esplicito. Vicino allo specifico type wildcard viene ignorato.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. RegisterCompactSearchApi

Registra il numero esatto di argomenti e nomi di parametri.

Le opzioni non diventano opzioni per un altro comando con un nome simile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. FindAnyType

Prepara la maschera di richiesta e i vincoli.

Restituisce il primo serial o Integer 0 corrispondente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindAnyType`.

#### 3. ParseIntMask

Converte gli elementi scalari e della maschera piatta in un insieme di numeri interi.

Una maschera completamente errata riceve un indicatore di non corrispondenza; l'array nidificato non diventa 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. CombineMask

Espande le singole maschere piatte in un unico array di valori.

Non crea coppie body/hue; il numero di argomenti è limitato dalla registrazione.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CombineMask`.

#### 5. GetMobiles

Restituisce serial di mobiles caricato e non eliminato, incluso self.

FindAnyType controlla Ignore, raggio e graphic, quindi ordina per distanza e serial.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetMobiles`.

Gli esempi mostrano procedure già pronte e funzioni complete definite dall'utente; i metodi interni C# non vengono chiamati separatamente da BASIC.


## Esempi

### Salva la creatura più vicina del tipo desiderato

```vb
SUB Main()
    # Sostituisci 0x003B con graphic sul corpo della creatura del tuo server.
    VAR creature = UO.FindAnyType(10, 0x003B)
    IF creature <> 0 THEN
        UO.AddObject("creature", creature)
        UO.Print("Distance: " + CStr(UO.GetDistance(creature)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x003B - body, non ID. Restituisce creature - ID dello specifico mobile trovato. La squadra non controlla Z, salute o aggressività.

### Matrice di viste e vista aggiuntiva

```vb
SUB Main()
    DIM bodies[0]
    bodies[0] = 0x003B
    VAR creature = UO.FindAnyType(18, bodies, 0x000C)
    # Protezione dal proprio ID se la maschera viene successivamente cambiata.
    IF creature <> 0 AndAlso creature <> ASC(UO.GetSerial("self"), 0) THEN
        UO.AddObject("observed_creature", creature)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- bodies e 0x000C separati sono combinati. Se viene trovato self, questo esempio salterà semplicemente l'azione; non sta cercando il prossimo candidato. Per escludere self nella query stessa, utilizzare il filtro GetMobiles corrispondente.

### Restituisce la distanza alla vista desiderata più vicina

```vb
SUB Main()
    VAR distance = DistanceToBody(0x003B, 8)
    # -1 è un aiuto in questo caso e non è un ritorno di FindAnyType.
    IF distance >= 0 AndAlso distance <= 3 THEN
        UO.Print("Creature is within three cells")
    END IF
END SUB

FUNCTION DistanceToBody(body, radius)
    VAR found = UO.FindAnyType(radius, body)
    IF found = 0 THEN
        RETURN -1
    END IF
    RETURN UO.GetDistance(found)
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- body - graphic, radius - limite di ricerca X/Y. L'assistente restituisce la distanza o il proprio codice -1; UO.FindAnyType stesso restituisce serial o 0.

---

[ru](API-UO-FindAnyType) · [en](API-UO-FindAnyType-en) · [uk](API-UO-FindAnyType-uk) · [de](API-UO-FindAnyType-de) · [fr](API-UO-FindAnyType-fr) · [it](API-UO-FindAnyType-it) · [es](API-UO-FindAnyType-es) · [zh-tw](API-UO-FindAnyType-zh-tw) · [ja](API-UO-FindAnyType-ja) · [ko](API-UO-FindAnyType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
