# UO.SetClassMask

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea o sostituisce una classe di attrezzatura personalizzata per classMask in UO.AttackNearest. Scegli un nome e le cose graphic/type; i titoli di lavoro incorporati non sono richiesti.

## Sintassi esatta

```text
UO.SetClassMask(name:Any, required:Any) -> Integer
UO.SetClassMask(name:Any, required:Any, forbidden:Any) -> Integer
```

## Parametri

- `name` — Una stringa non vuota con il tuo nome, ad esempio "DTMH", "my_group", "archer_with_shield". Le maiuscole e minuscole non sono importanti, gli spazi attorno ai bordi vengono rimossi. | , ; proibito: questi sono separatori di priorità. any/all/-1 sono riservati per disabilitare il filtro.
- `required` — Uno type, una serie piatta di alternative o una serie di gruppi obbligatori. Ogni gruppo è type o un array piatto. Hai bisogno di almeno una cosa da ciascun gruppo; i gruppi obbligatori vuoti non sono consentiti. Ogni type è un Integer/numerico/hex-stringa 1..65534. Non è accettata la nidificazione più profonda di una serie di gruppi. Queste sono cose graphic, non serial e non il carattere body.
- `forbidden` — type opzionale o array piatto di tipi non validi. Per impostazione predefinita, non sono presenti articoli proibiti; è consentito anche un array vuoto. Se viene indossato uno di questi oggetti, la regola non corrisponde. Gli stessi confini 1..65534; -1/any non sono accettati qui. È impossibile vietare completamente tutte le alternative a un gruppo obbligatorio.

## Restituisce

Integer 1 - la regola è stata controllata e registrata. Un tipo/nome non valido/gruppo richiesto vuoto/incoerenza provoca un errore di script che può essere rilevato da TRY/CATCH; resta la regola precedente. Non restituisce serial né trova caratteri, non avvia un attacco.

## Comportamento

- Il nome è un'etichetta personalizzata, non una professione di server. Puoi chiamare la regola DTMH, my_group o qualsiasi altra parola. Il motore non determina le abilità/classi sul server in base al nome del personaggio.
- In required, uno type o un flat array significa almeno una cosa dall'elenco. Un array di gruppi significa: hai bisogno di almeno una cosa da CIASCUN gruppo. Ad esempio, [cuoio, doghe] richiede pelle E un bastone. Si tratta di un insieme di alternative e non di un obbligo di indossare l'intero guardaroba elencato.
- Qualsiasi oggetto equipaggiato da forbidden esclude il personaggio da questa regola, anche con required completato. La pelle più lo chain proibito non supera la regola della pelle. Altre regole continuano a essere testate.
- Vengono presi in considerazione solo i capi caricati indossati sugli strati 1..24 ad eccezione dello zaino 21. Il contenuto dello zaino/baule, del supporto 25, del negozio 26..28 e della banca 29 non è considerato abbigliamento. Confronta graphic/type; Qui non vengono utilizzati gli elementi serial, nome e hue.
- L'elenco non corrisponde senza l'attrezzatura adeguata caricata. L'assenza di un articolo proibito nei dati locali non dimostra la sua assenza sul server se il server non ha ancora inviato l'apparecchiatura. Il client non indovina i dati nascosti.
- Le regole appartengono a uno script runtime, comprese le sue funzioni e Include; non vengono trasferiti ad altri lanci indipendenti e non vengono salvati nel profilo. Quando si ricomincia, definirli nuovamente, ad esempio mediante la procedura di configurazione generale. SetClassMask ripetuto sostituisce la regola con lo stesso nome, solo dopo che i nuovi dati sono stati completamente verificati.
- Gli array vengono copiati durante la registrazione. La modifica dell'array originale non cambia la regola: ripeti SetClassMask. Più regole di corrispondenza vengono risolte in base all'ordine dei nomi in classMask. Non esistono tabelle standard per l'abbigliamento del server.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ReadClassName

Controlla il nome e i delimitatori riservati.

Nessun dizionario delle professioni fisse.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadClassName`.

#### 2. ReadEquipmentGroup

Controlla i tipi e crea set separati graphic.

Gli array di script non modificano la regola dopo essere stati chiamati.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `ReadEquipmentGroup`.

#### 3. SetClassMask

Verifica la presenza di incoerenze e sostituisce atomicamente la regola sotto il blocco del dizionario.

Restituisce 1; Se c'è un errore, non è prevista alcuna sostituzione.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.ClassMasks.cs`; функция `SetClassMask`.

Le regole vengono archiviate nell'istanza InjectionApiUO, senza pacchetti di rete e senza registrare le impostazioni del profilo.


## Esempi

### DTMH: la tua pelle senza chain

```vb
FUNCTION Gear(ParamArray values())
    # Restituisce un array di valori passati, senza effettuare ricerche nel gioco.
    RETURN values
END FUNCTION

SUB Main()
    VAR myLeather = Gear(0x13C4, 0x13C7)
    VAR forbiddenChain = Gear(0x13BF, 0x13C0)
    # Qualsiasi articolo in pelle elencato; nemmeno un chain dal divieto.
    UO.SetClassMask("DTMH", myLeather, forbiddenChain)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("leather_enemy", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DTMH - solo il tuo nome. I valori in myLeather/forbiddenChain sono esempi: sostituisci/integra con il vero graphic del tuo server. Una lista piatta significa OR, non un set completo.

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

### Set completo di tipi richiesti tramite DIM

```vb
SUB Main()
    # Due gruppi separati: è necessario indossare ENTRAMBI i tipi elencati.
    DIM required[1]
    DIM torso[0]
    DIM weapon[0]
    torso[0] = 0x13C4
    weapon[0] = 0x0DF0
    required[0] = torso
    required[1] = weapon
    UO.SetClassMask("мой_комплект", required)
    # Le cose nello zaino non sono adatte. Hue le cose non vengono prese in considerazione.
    VAR enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("outfit_enemy", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- DIM required[1] crea due elementi con indici 0 e 1. I due gruppi annidati richiedono torso AND weapon; piatto [torsoType,weaponType] significherebbe torso OR weapon.

### Cambia i vestiti secondo la regola prima del prossimo attacco

```vb
SUB Main()
    DIM allowed[0]
    allowed[0] = 0x13B2
    UO.SetClassMask("приоритетный", allowed)
    # Ora vogliamo cercare un altro graphic: cambiare solo l'array non è sufficiente.
    allowed[0] = 0x0F50
    UO.SetClassMask("приоритетный", allowed)
    VAR enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true)
    IF enemy <> 0 THEN
        UO.AddObject("updated_outfit", enemy)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La nuova registrazione sostituisce una copia della regola. Il vecchio nome rimane lo stesso, quindi non è necessario riscrivere la riga di priorità.

---

[ru](API-UO-SetClassMask) · [en](API-UO-SetClassMask-en) · [uk](API-UO-SetClassMask-uk) · [de](API-UO-SetClassMask-de) · [fr](API-UO-SetClassMask-fr) · [it](API-UO-SetClassMask-it) · [es](API-UO-SetClassMask-es) · [zh-tw](API-UO-SetClassMask-zh-tw) · [ja](API-UO-SetClassMask-ja) · [ko](API-UO-SetClassMask-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
