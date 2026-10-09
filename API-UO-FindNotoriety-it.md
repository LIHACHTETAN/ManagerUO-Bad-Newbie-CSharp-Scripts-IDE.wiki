# UO.FindNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca un altro mobile, uno body/type e lo notoriety consentito. Adatto quando serve un certo tipo di carattere con l'atteggiamento giusto; le forme avanzate consentono di limitare il raggio, l'altezza e hue. Questa è solo una selezione di oggetti, non un attacco.

## Sintassi esatta

```text
UO.FindNotoriety(type:Any, notoriety:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any) -> Any
UO.FindNotoriety(type:Any, notoriety:Any, distance:Any, nearest:Any, maxZ:Any, color:Any, container:Any) -> Any
```

## Parametri

- `type` — Un corpo numerico graphic o stringa hex; non serial, non type del capo indossato e non un array. 0x0190 (400) - essere umano maschio, 0x0191 (401) - essere umano femmina; Questi sono filtri di precisione diversi. Due body richiedono chiamate separate oppure GetMobiles con maschera. -1 o 0xFFFF - qualsiasi carrozzeria.
- `notoriety` — Stato della relazione del personaggio ricevuto dal server: 0 - sconosciuto, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Il numero indica uno stato; "5|6" o una serie di numeri: uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "any", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona Enemy e non seleziona automaticamente alcun NPC/mostro; i valori effettivi dipendono dal server. Più valori vengono combinati come OR: il numero 5, la stringa "5|6" o un array semplice di numeri/stringhe numeriche. È possibile combinare array flat e argomenti individuali. L’ordine dei valori non dà priorità. Sono esclusi i token non numerici; una maschera completamente errata non trova nulla. Gli array nidificati non sono numeri e vengono ignorati come elementi non validi; le maschere multidimensionali non sono supportate. Caratteristica della forma numerica a due argomenti: solo un codice negativo disabilita il filtro, il numerico 0xFFFF è considerato un codice letterale e solitamente non trova nessuno.
- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `nearest` — Impostazione predefinita FALSE/0: prima corrispondenza nell'ordine di elenco mondiale, nessuna garanzia dello ID più vicino o più piccolo. TRUE/1: serial più vicino, se uguale, più piccolo.
- `maxZ` — Massimo abs (bersaglio Z - Z del tuo personaggio) compreso, in unità del mondo Z. Questo non è il numero di piani o celle X/Y. maxZ=4 con il lettore Z 10 consente a Z di colpire 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene utilizzato UO.FindVertical(). Sulle scale, pari a Z puoi eliminare il bersaglio desiderato. Anche una piccola differenza Z non dimostra l'accessibilità del pavimento.
- `color` — Hue di mobile stesso: Integer o stringa numerica/hex. Numero negativo (-1 per impostazione predefinita) e 0xFFFF: qualsiasi hue; 0 è esattamente hue 0 e nessun valore. Non il colore della striscia notoriety o la tonalità dei vestiti. Questo parametro non controlla il colore del capo indossato.
- `container` — Assente per impostazione predefinita: mondo. Quando specificati, ground/"ground"/UO.Ground(), i numeri 0/1 e -1/"my" sono accettabili come designazioni di mondo compatibili in questo particolare comando. Un contenitore serial o "backpack" esplicito restituisce 0: non c'è mobiles all'interno del contenitore. Non aggiunge la ricerca di cose.

## Restituisce

Integer - serial dello mobile o 0 selezionato, se non ce n'è uno adatto. Questo è ID, non graphic/type, il numero di oggetti trovati o TRUE/FALSE: usa IF found <> 0 THEN, non found = TRUE. Una volta trovato, ID può essere passato a UO.AddObject, UO.Attack o UO.Follow, ma ogni azione di gioco viene chiamata separatamente.

## Comportamento

- La ricerca legge solo mobiles già scaricato dal client; Sono esclusi i record distrutti e Ignore. La chiamata in sé non apre target, non attacca, non raggiunge il bersaglio e non richiede oggetti remoti dal server.
- La distanza è geometrica max(abs(dx),abs(dy)), non la lunghezza del percorso. La vicinanza non garantisce l'assenza di un muro o l'accessibilità ad un altro piano. Le condizioni possono cambiare al momento della restituzione.
- La vita, la furtività e la linea di vista non vengono controllate automaticamente. Se sono importanti, usa GetMobiles con aliveOnly/visibleOnly o i tuoi assegni. Lo stato Enemy di un server non rende idoneo alcun NPC.
- Dagli argomenti 2 a 7. Per trasferire maxZ è necessario specificare i precedenti distance e nearest. Per più notoriety in questo comando, utilizzare una singola maschera "5|6" o un array piatto nel secondo argomento; il terzo argomento è distance, non il secondo stato.
- Un'importante differenza nella forma: due argomenti NUMERICI notoriety chiamano bridge.FindNotoriety, ripristinano il vecchio FindItem/FindCount/GetFoundItems e registrano tutte le corrispondenze. Due argomenti STRINGA/ARAY, così come qualsiasi modulo con argomenti 3..7, restituiscono solo ID, mantenendo i precedenti campi Find*. Non leggere FindCount come risultato di una query estesa.
- Tutte le forme escludono self e Ignore, utilizzare il limite Z; filtri live/visibili e nessuna linea di vista. Nessuna corrispondenza restituisce 0. type/distance/maxZ/color illeggibili causano un errore di conversione.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. RegisterCompactSearchApi

Registra il numero esatto di argomenti e nomi di parametri.

Le opzioni non diventano opzioni per un altro comando con un nome simile.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterCompactSearchApi`.

#### 2. CompactFindNotoriety

Prepara la maschera di richiesta e i vincoli.

Restituisce il primo serial o Integer 0 corrispondente.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindNotoriety`.

#### 3. ParseIntMask

Converte gli elementi scalari e della maschera piatta in un insieme di numeri interi.

Una maschera completamente errata riceve un indicatore di non corrispondenza; l'array nidificato non diventa 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ParseIntMask`.

#### 4. FindNotoriety

Per due argomenti numerici, notoriety reimposta Find* e registra tutti gli mobiles corrispondenti.

Restituisce il primo ID trovato; tiene conto di FindDistance e FindVertical.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindNotoriety`.

#### 5. FindFilteredMobileSerial

La stringa/matrice notoriety o il formato esteso utilizza FilterMobiles e regole di confronto opzionali.

Restituisce ID/0 senza modificare i risultati complessivi Find*.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindFilteredMobileSerial`.

Gli esempi mostrano procedure già pronte e funzioni complete definite dall'utente; i metodi interni C# non vengono chiamati separatamente da BASIC.


## Esempi

### Conta uomini e donne con reputazione Enemy

```vb
SUB Main()
    # Numerico notoriety=5: ogni chiamata ricarica Find*.
    VAR man = UO.FindNotoriety(0x0190, 5)
    VAR menCount = UO.FindCount()
    # Salviamo la prima quantità PRIMA della seconda ricerca.
    VAR woman = UO.FindNotoriety(0x0191, 5)
    VAR womenCount = UO.FindCount()
    UO.Print("Male humans: " + CStr(menCount))
    UO.Print("Female humans: " + CStr(womenCount))
    UO.Print("Total humans: " + CStr(menCount + womenCount))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0190 (400) è un corpo umano maschile, 0x0191 (401) è un corpo umano femminile. 5 - Enemy. Ad ogni chiamata risponde UNO body; la stringa 0x0190|0x0191 non è supportata in questa posizione. Vengono utilizzati gli attuali FindDistance/FindVertical.
- Dopo la seconda chiamata, FindItem/FindCount/GetFoundItems si riferiscono solo ai corpi femminili; la prima quantità viene memorizzata in menCount. Restituito man/woman - primo serial o 0, non la quantità. Anche NPC con tali corpi può essere incluso nel risultato; i fantasmi e le altre razze non sono inclusi in questi due body.

### Il più vicino dei due stati con limitazione di altezza

```vb
SUB Main()
    # Qualsiasi body; Enemy/Murderer; raggio 12; più vicino; |dZ|<=4.
    VAR found = UO.FindNotoriety(-1, "5|6", 12, TRUE, 4, -1, ground)
    IF found <> 0 THEN
        UO.AddObject("near_enemy", found)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- -1 nel primo parametro è qualsiasi corpo; -1 nel sesto - qualsiasi hue. ground - pace. FindCount non è stato aggiornato dopo questo modulo; utilizzare found.

### Matrice di stati nel secondo parametro

```vb
SUB Main()
    DIM allowed[1]
    allowed[0] = 5
    allowed[1] = 6
    VAR found = UO.FindNotoriety(0x0191, allowed)
    # Questa opzione restituisce ID, ma non sostituisce il set generico Find*.
    IF found <> 0 THEN
        UO.AddObject("allowed_mobile", found)
        UO.Print("Selected ID: " + CStr(found))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'array contiene due codici. Gli argomenti di coda mancanti indicano il raggio corrente/Z, nearest=FALSE e qualsiasi hue. Questa non è la voce UO.FindNotoriety(type,5,6): lì 6 sarebbe il raggio.

---

[ru](API-UO-FindNotoriety) · [en](API-UO-FindNotoriety-en) · [uk](API-UO-FindNotoriety-uk) · [de](API-UO-FindNotoriety-de) · [fr](API-UO-FindNotoriety-fr) · [it](API-UO-FindNotoriety-it) · [es](API-UO-FindNotoriety-es) · [zh-tw](API-UO-FindNotoriety-zh-tw) · [ja](API-UO-FindNotoriety-ja) · [ko](API-UO-FindNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
