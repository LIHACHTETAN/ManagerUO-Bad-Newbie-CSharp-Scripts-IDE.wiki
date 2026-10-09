# UO.FindMan

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova uno serial in base a notoriety, distanza, altezza, corpo e hue. Utilizzato per preselezionare un bersaglio senza attacco automatico.

## Sintassi esatta

```text
UO.FindMan() -> Unit
UO.FindMan(notoriety:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any) -> Any
UO.FindMan(notoriety:Any, distance:Any, nearest:Any, maxZ:Any, body:Any, color:Any, includeSelf:Any) -> Any
```

## Parametri

- `notoriety` — Stato della relazione del personaggio ricevuto dal server: 0 - sconosciuto, 1 - Innocent, 2 - Ally, 3 - Gray, 4 - Criminal, 5 - Enemy, 6 - Murderer, 7 - Invulnerable. Il numero indica uno stato; "5|6" o una serie di numeri: uno qualsiasi dei precedenti. Non è il colore dei vestiti o la classe. Un numero negativo (solitamente -1), 0xFFFF, "any", una stringa vuota o un array vuoto disabilitano separatamente questo filtro. Una stringa non valida senza numeri validi non trova nessuno. L'ordine degli stati non stabilisce la priorità. Il filtro 5 seleziona Enemy e non seleziona automaticamente alcun NPC/mostro; i valori effettivi dipendono dal server.
- `distance` — Raggio orizzontale nelle celle compreso: 5 consente la distanza 0..5. La distanza è max(abs(dx),abs(dy)), quindi anche la diagonale adiacente è 1. Per impostazione predefinita o se il numero è negativo, viene utilizzato UO.FindDistance() anziché la ricerca illimitata. 0 lascia la stessa cella X/Y. Non la lunghezza del percorso; gli ostacoli e i pavimenti non vengono controllati da questo parametro.
- `nearest` — true/1 per impostazione predefinita: il più vicino, a parità di distanza, il più piccolo serial; false/0 è il primo nell'elenco dei clienti, non il più lontano.
- `maxZ` — Massimo abs (bersaglio Z - Z del tuo personaggio) compreso, in unità del mondo Z. Questo non è il numero di piani o celle X/Y. maxZ=4 con il lettore Z 10 consente a Z di colpire 6..14; 0 richiede esattamente la stessa altezza. Per impostazione predefinita/per un numero negativo, viene utilizzato UO.FindVertical(). Sulle scale, pari a Z puoi eliminare il bersaglio desiderato. Anche una piccola differenza Z non dimostra l'accessibilità del pavimento.
- `body` — Corpo del personaggio Graphic/NPC, non ID di un personaggio specifico e non type dell'armatura indossata. Un numero, una stringa hex, una stringa "0x0190|0x0191" o una matrice di numeri. 0x0190 (400) - maschio umano; 0x0191 (401) - donna umana. La maschera unisce entrambi i corpi. L'elenco non include automaticamente altre razze, fantasmi o trasformazioni; [tabella corpi standard](API-human). Un numero negativo (-1 per impostazione predefinita), 0xFFFF, "any", una stringa vuota o un array vuoto separatamente - qualsiasi corpo. Il testo sconosciuto senza un numero valido produce un risultato vuoto.
- `color` — Hue di mobile stesso: Integer o stringa numerica/hex. Numero negativo (-1 per impostazione predefinita) e 0xFFFF: qualsiasi hue; 0 è esattamente hue 0 e nessun valore. Non il colore della striscia notoriety o la tonalità dei vestiti. Questo parametro non controlla il colore del capo indossato.
- `includeSelf` — true/1 consente self se sono soddisfatti altri filtri; false/0 esclude per impostazione predefinita. Ignore vale anche per self.

## Restituisce

Integer serial o 0 senza risultato. Dai un'occhiata a id <> 0; questo non è Boolean e non è una quantità. Non cambia FindItem/FindCount/GetFoundItems e non inizia un attacco.

## Comportamento

- Ricerca locale: solo mobiles già scaricato. Viene preso in considerazione Ignore; self è escluso, ad eccezione dell'esplicito includeSelf=true nei comandi che lo supportano. I contenitori e gli articoli non sono mobiles.
- Le condizioni si applicano insieme (AND). Le alternative valide all'interno di body/notoriety sono combinate tramite OR. La ricerca non cambia FindItem, FindCount e GetFoundItems.
- In body/notoriety la maschera con i numeri validi utilizza esattamente questi: "any|5" la limita comunque al valore 5. Gli elementi vuoti/non validi accanto ai numeri validi vengono ignorati. Per nessuna limitazione, trasferire -1 separatamente. Non trasferire questa regola a classMask: un nome di classe sconosciuto rifiuta l'intero elenco.
- Le squadre non aprono un'area del mondo, non corrono verso la meta e non controllano la percorribilità del percorso. Tra la selezione e l'elaborazione del server, lo stato del mondo può cambiare.
- La trasmissione di true e 1 è equivalente anche per i flag, false e 0. Anche altri numeri diversi da zero vengono convertiti in true, ma 8/9 non sono modalità separate; utilizzare true/false trasparenti.
- Ordine esatto: notoriety, distance, nearest, maxZ, body, color, includeSelf. Diverso da AttackNearest e GetMobiles.
- Non sono presenti parametri classMask, aliveOnly o visibleOnly. Se necessario, controllare separatamente lo ID trovato; per selezionare tra tutti quelli vivi/visibili, utilizzare GetMobiles in modo che quello morto più vicino non oscuri il resto.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. CompactFindMan

Analizza gli argomenti 1..7.

Applica filtri generali tramite FilterMobiles.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CompactFindMan`.

#### 2. FilterMobiles

Restituisce mobiles corrispondente.

Quando nearest=true ordina per distanza e serial; FirstOrDefault restituisce ID/0.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FilterMobiles`.

La ricerca non ha l'effetto collaterale di un attacco.


## Esempi

### Trova e salva l'alleato più vicino

```vb
SUB Main()
    # La ricerca non attacca nulla: salviamo il risultato per l'azione successiva.
    VAR ally = UO.FindMan(2, 12)
    IF ally = 0 THEN
        RETURN
    END IF
    UO.AddObject("ally_nearby", ally)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 2 - Ally, 12 - raggio. Il resto: nearest=true, maxZ=FindVertical(), qualsiasi body/hue, self escluso. La squadra salva solo il bersaglio, non attacca.

### Specificare ciascuna condizione prima di procedere ulteriormente

```vb
SUB Main()
    # Qui nearest arriva terzo: l'ordine è diverso da AttackNearest.
    VAR status = 5
    VAR radius = 8
    VAR nearest = true
    VAR height = 4
    VAR bodies = "0x0190|0x0191"
    VAR bodyHue = -1
    VAR includeMe = false
    VAR enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe)
    IF enemy <> 0 THEN
        IF UO.IsDead(enemy) = 0 THEN
            UO.Attack(enemy)
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsDead è stato controllato separatamente. body specifica i corpi; bodyHue=-1 non li limita a hue. Questa squadra non si classifica in base all'abbigliamento.

### Trova il primo mobile con uno hue specifico

```vb
SUB Main()
    VAR chosenHue = 0x0455 # Esempio hue CORPO; sostituire con il valore desiderato.
    VAR mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false)
    IF mobile = 0 THEN
        RETURN
    END IF
    # Lo salviamo per ispezione/ulteriore script, non vi è alcun attacco.
    UO.AddObject("body_hue_match", mobile)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo -1 disabilita notoriety, il secondo -1 disabilita body. false nella terza posizione disattiva l'ordinamento; l'ultimo false esclude self. I vestiti Hue non vengono controllati.

---

[ru](API-UO-FindMan) · [en](API-UO-FindMan-en) · [uk](API-UO-FindMan-uk) · [de](API-UO-FindMan-de) · [fr](API-UO-FindMan-fr) · [it](API-UO-FindMan-it) · [es](API-UO-FindMan-es) · [zh-tw](API-UO-FindMan-zh-tw) · [ja](API-UO-FindMan-ja) · [ko](API-UO-FindMan-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
