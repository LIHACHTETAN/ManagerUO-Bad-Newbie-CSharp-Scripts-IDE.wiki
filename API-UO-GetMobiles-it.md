# UO.GetMobiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ottiene la matrice ID dei caratteri caricati corrispondenti/NPC. È necessario quando lo script deve controllare diversi target, selezionarne uno proprio, calcolare l'ambiente o aggiungere la propria condizione prima di un'azione.

## Sintassi esatta

```text
UO.GetMobiles() -> Any
UO.GetMobiles(distance:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any) -> Any
UO.GetMobiles(distance:Any, notoriety:Any, body:Any, maxZ:Any, nearest:Any, includeSelf:Any, aliveOnly:Any, visibleOnly:Any) -> Any
```

## Parametri

- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `notoriety` — Stato della relazione del personaggio ricevuto dal server: 0 - sconosciuto, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Il numero indica uno stato; "5|6" o una serie di numeri: uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "any", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona Enemy e non seleziona automaticamente alcun NPC/mostro; i valori effettivi dipendono dal server.
- `body` — Corpo del personaggio Graphic/NPC, non ID di un personaggio specifico e non type dell'armatura indossata. Un numero, una stringa hex, una stringa "0x0190|0x0191" o una matrice di numeri. 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. La maschera unisce entrambi i corpi. L'elenco non include automaticamente altre razze, fantasmi o trasformazioni; [tabella corpi standard](API-human). Un numero negativo (-1 per impostazione predefinita), 0xFFFF, "any", una stringa vuota o un array vuoto separatamente - qualsiasi corpo. Il testo sconosciuto senza un numero valido produce un risultato vuoto.
- `maxZ` — Massimo abs (bersaglio Z - Z del tuo personaggio) compreso, in unità del mondo Z. Questo non è il numero di piani o celle X/Y. maxZ=4 con il lettore Z 10 consente a Z di colpire 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene utilizzato UO.FindVertical(). Sulle scale, pari a Z puoi eliminare il bersaglio desiderato. Anche una piccola differenza Z non dimostra l'accessibilità del pavimento.
- `nearest` — true/1 ordina l'array dal più vicino al più lontano, quindi per serial se uguale. false/0 conserva l'ordine del cliente per impostazione predefinita. Questo non è un raggio aggiuntivo o la selezione di un oggetto.
- `includeSelf` — true/1 consente di abilitare self se tutti gli altri filtri e Ignore lo consentono. false/0 esclude self per impostazione predefinita. Di conseguenza, l'inclusione non garantisce la presenza di self.
- `aliveOnly` — true/1 esclude mobiles con IsDead != 0; false/0 non aggiunge questa condizione per impostazione predefinita. Non confrontare HP con zero, non cercare oggetti cadaveri e non garantire che il bersaglio rimanga in vita dopo essere stato evocato.
- `visibleOnly` — true/1 richiede IsVisible=1 in base allo stato attuale di ClassicUO; false/0 non aggiunge una condizione per impostazione predefinita. Questa è la visibilità dell'oggetto caricato per il client, non un controllo della linea di vista/muro. Per il controllo geometrico è disponibile uno UO.CheckLOS separato con coordinate; il server potrebbe ancora rifiutare l'azione.

## Restituisce

Array<Integer> - serial mobiles. Un array vuoto significa che non ci sono corrispondenze; controllare GetArrayLength prima di targets[0]. Non body/type, non HP totale, non 1/0. La forma senza argomenti si applica ancora a FindDistance/FindVertical/Ignore ed esclude self.

## Comportamento

- Ricerca locale: solo mobiles già scaricato. Viene preso in considerazione Ignore; self è escluso, ad eccezione dell'esplicito includeSelf=true nei comandi che lo supportano. I contenitori e gli articoli non sono mobiles.
- Le condizioni si applicano insieme (AND). Le alternative valide all'interno di body/notoriety sono combinate tramite OR. La ricerca non cambia FindItem, FindCount e GetFoundItems.
- In body/notoriety la maschera con i numeri validi utilizza esattamente questi: "any|5" la limita comunque al valore 5. Gli elementi vuoti/non validi accanto ai numeri validi vengono ignorati. Per nessuna limitazione, trasferire -1 separatamente. Non trasferire questa regola a classMask: un nome di classe sconosciuto rifiuta l'intero elenco.
- Le squadre non aprono un'area del mondo, non corrono verso la meta e non controllano la percorribilità del percorso. Tra la selezione e l'elaborazione del server, lo stato del mondo può cambiare.
- La trasmissione di true e 1 è equivalente anche per i flag, false e 0. Anche altri numeri diversi da zero vengono convertiti in true, ma 8/9 non sono modalità separate; utilizzare true/false trasparenti.
- Sono supportati gli argomenti posizionali 0..8. classMask e color non sono presenti in questo comando; non riportare qui l'ordine degli argomenti AttackNearest.
- Array: istantanea ID. Il bersaglio potrebbe scomparire in seguito; ricontrolla Exists se c'è stata un'attesa tra la ricerca e l'azione. Niente attacca da solo.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. CompactGetMobiles

Analizza gli argomenti 0..8; Per impostazione predefinita nearest è false.

Passa i filtri senza parametri classMask e color.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

#### 2. FilterMobiles

Scorre lo mobiles caricato e applica le condizioni.

Non costruisce un percorso né invia un attacco.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

#### 3. CompactGetMobiles

Quando nearest=true ordina per distanza e serial, crea una matrice di valori Integer.

Una ricerca vuota restituisce un array di lunghezza 0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactGetMobiles`.

Questo è un elenco locale di oggetti, non una richiesta lato server per l'intera popolazione della mappa.


## Esempi

### Seleziona l'alleato più vicino e abilita il seguito

```vb
SUB Main()
    VAR radius = 12
    VAR allyStatus = 2    # Ally; assegnato dal server.
    VAR anyBody = -1
    VAR maxHeight = 8
    VAR nearestFirst = true
    VAR includeMe = false
    VAR livingOnly = true
    VAR visibleOnly = true
    VAR allies = UO.GetMobiles(radius, allyStatus, anyBody, maxHeight, nearestFirst, includeMe, livingOnly, visibleOnly)
    IF GetArrayLength(allies) = 0 THEN
        RETURN
    END IF
    UO.AddObject("leader", allies[0])
    # La distanza Follow=2 è un'impostazione separata dalla ricerca radius=12.
    UO.Follow(allies[0], 2, false)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- nearestFirst=true rende allies[0] l'alleato più vicino. Follow include la camminata in background; UO.Follow(0) si ferma. Il nome/classe dell'alleato non è determinato da questo comando.

### Conta i bersagli pericolosi e scegli un'azione in base al loro numero

```vb
SUB Main()
    # Stati 5/6, raggio 5, qualsiasi corpo, differenza da Z a 4, senza ordinamento/self.
    VAR enemies = UO.GetMobiles(5, "5|6", -1, 4, false, false, true, true)
    VAR count = GetArrayLength(enemies)
    IF count = 1 THEN
        UO.Attack(enemies[0])
    ELSEIF count > 1 THEN
        # Con bersagli multipli, questo scenario non avvia un attacco.
        UO.Alarm()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Qui è appropriato nearest=false: il contatore è importante. GetArrayLength è il numero di mobiles, non il numero di elementi nella pila. Alarm stampa una notifica sul giornale.

### Elenco sulla stessa cella e altezza incluso se stesso

```vb
SUB Main()
    # Limitiamo sia X/Y che Z, dopodiché contiamo i caratteri rimanenti.
    VAR sameCell = UO.GetMobiles(0, -1, "0x0190|0x0191", 0, false, true, true, false)
    VAR i = 0
    VAR others = 0
    WHILE i < GetArrayLength(sameCell)
        IF sameCell[i] <> UO.GetSerial("self") THEN
            others += 1
        END IF
        i += 1
    WEND
    IF others > 0 THEN
        UO.Alarm()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- distance=0 - identico X/Y, maxZ=0 - identico Z. body è limitato a due graphic. includeSelf=true consente self, ma deve comunque adattarsi a body e aliveOnly. L'esempio riporta altri personaggi sulla stessa casella.

---

[ru](API-UO-GetMobiles) · [en](API-UO-GetMobiles-en) · [uk](API-UO-GetMobiles-uk) · [de](API-UO-GetMobiles-de) · [fr](API-UO-GetMobiles-fr) · [it](API-UO-GetMobiles-it) · [es](API-UO-GetMobiles-es) · [zh-tw](API-UO-GetMobiles-zh-tw) · [ja](API-UO-GetMobiles-ja) · [ko](API-UO-GetMobiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
