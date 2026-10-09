# UO.FindMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trova il personaggio/creatura caricato più vicino utilizzando filtri di stringhe congiunte. Escluso il giocatore stesso.

## Sintassi esatta

```text
UO.FindMobile() -> Integer
UO.FindMobile(stateFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionFilter:Any, kindFilter:Any) -> Integer
UO.FindMobile(stateFilter:Any, rangeFilter:Any, verticalFilter:Any, directionOrKind:Any) -> Integer
```

## Parametri

- `stateFilter` — Di solito all / alive / dead; opzionale. Tutti gli argomenti nell'implementazione sono stringhe di filtro, quindi è accettabile combinare più parole in un unico argomento.
- `rangeFilter` — Tipicamente all / near (0..4) / medium (5..9) / far (da 10 al raggio totale). Il raggio numerico non è accettato in questa posizione; il limite generale cambia attraverso UO.FindDistance(value).
- `verticalFilter` — all / above / below. above: candidate.Z > self.Z, below: candidate.Z < self.Z. Questo non è un pavimento o una tolleranza numerica Z.
- `directionOrKind` — La quarta posizione del modulo con quattro argomenti: all, north/south/east/west o human/npc/mob. Può essere una stringa composta.
- `directionFilter` — La quarta posizione del modulo con cinque argomenti: all o confronto X/Y north/south/east/west. Questa è la posizione relativa a self, non la direzione della visuale.
- `kindFilter` — Quinta posizione: all / human / npc / mob. human include corpi maschili e femminili: 0x0190 - maschio-umano, 0x0191 - femmina-umana, così come i corpi standard di elfo/gargoyle e fantasma. Elenco completo: [human](API-human). npc - IsNpc e human; mob - IsNpc e NON human. Le parole monster e female non sono accettate.

## Restituisce

Integer: serial di uno mobile, o 0 se non ci sono corrispondenze. Questa non è una quantità, non un array, non type e non Boolean. Il controllo di found <> 0 significa la presenza di un risultato; confronto found = TRUE confronterebbe ID con 1 e qui non è corretto.

## Comportamento

- Si applica a UO.FindMobile: argomenti da 0 a 5. Gli argomenti di coda mancanti sono all. Ogni argomento può contenere una o più parole separate da spazio, tabulazione, virgola, punto e virgola, | o +. Tutte le condizioni sono combinate tramite AND; simbolo | qui non significa OR.
- La ricerca considera solo mobiles caricato, esclude self e limita la distanza a max(1, UO.FindDistance()). La distanza viene misurata secondo la regola max(abs(dx), abs(dy)); un quadrato diagonale conta come uno. Per gli oggetti in movimento, la distanza può tenere conto della coda di passi e i confronti X/Y/Z leggono le coordinate attuali.
- Si seleziona quello più vicino tra quelli idonei; a uguale distanza - serial più piccolo. Restituisce Integer serial o 0, non true/false, conteggio o matrice.
- UO.FindMobile non modifica FindItem/FindCount/GetFoundItems, non applica Ignore e UO.FindVertical e non controlla la visibilità, la passabilità o la linea di vista. Non si sposta, non seleziona target, né carica oggetti remoti.
- Raggi numerici/Z/direzioni, parole monster, northeast, northwest, southeast, southwest non sono filtri. Una parola sconosciuta provoca un errore durante il controllo di un candidato; in assenza di candidati la presente sezione potrebbe non essere eseguita. Per l'area diagonale, combinare north east, ecc.; per la verifica numerica utilizzare le proprietà degli oggetti trovati oppure UO.GetMobiles().

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. AddFilterValue

Registri che leggono il nome bare senza parentesi.

Restituisce String con il nome scritto in minuscolo. Questa è una stringa di selezione, non una procedura da eseguire.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `AddFilterValue`.

#### 2. FindMobile

Completa gli argomenti mancanti con il valore all; ottiene l'elenco mobiles, coordinate self e FindDistance.

Elimina self e candidati oltre il confine orizzontale.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

#### 3. ExpandMobileFilters

Divide le stringhe utilizzando i delimitatori supportati.

La stringa vuota viene sostituita con all. Restituisce una sequenza di parole per testare un candidato.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExpandMobileFilters`.

#### 4. MatchesMobileFilters

Controlla condizioni, distanza, Z, X/Y e tipo di carrozzeria.

Ogni candidato deve soddisfare tutte le parole. above/below confronta rigorosamente le altezze, near/medium/far hanno limiti fissi.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `MatchesMobileFilters`.

#### 5. FindMobile

FindMobile utilizza l'ordinamento standard LINQ per distanza e ThenBy per serial.

FirstOrDefault prende il primo serial. Il campione vuoto dà Integer 0. Queste sono operazioni C# standard, non comandi BASIC.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `FindMobile`.

La sequenza di ricerca può essere vista nell'helper FindAndDescribe completo di seguito. Si tratta di un wrapper personalizzato attorno al comando effettivo, non di una promessa di accesso a tutti i metodi interni.


## Esempi

### Cerca e controlla il risultato

```vb
SUB Main()
    # L'altezza dell'oggetto è strettamente maggiore della Z del personaggio. Uguale a Z non è adatto.
    VAR found = UO.FindMobile(all, all, above)
    IF found = 0 THEN
        UO.Print("No matching mobile")
        RETURN
    END IF
    # found è ID, non graphic/type e non è un valore booleano.
    UO.Print("ID: " + CStr(found) + " | Name: " + UO.GetName(found))
    UO.Print("Z: " + CStr(UO.GetZ(found)) + " | Self Z: " + CStr(UO.GetZ(self)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Trasmesso da all, all, above: L'altezza dell'oggetto è strettamente maggiore della Z del personaggio. Uguale a Z non è adatto.
- 0 viene elaborato prima che le proprietà vengano lette. Print mostra ID, nome e altezze; non viene attivata alcuna azione di gioco.

### Combinazione di condizioni con un raggio temporale

```vb
SUB Main()
    # Raggio comune per FindMobile; salvare le impostazioni dello script.
    VAR previous = UO.FindDistance()
    TRY
        UO.FindDistance(18)
        VAR found = UO.FindMobile(alive, near, all, all, mob)
        IF found <> 0 THEN
            UO.Print("Match: " + CStr(found))
            UO.Print("Distance: " + CStr(UO.GetDistance(found)))
        ELSE
            UO.Print("No match in the loaded area")
        END IF
    FINALLY
        UO.FindDistance(previous)
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 18 - limite esterno; alive, near, all, all, mob impostano condizioni simultanee. near rimane la gamma fino a 4, medium - 5..9, far - da 10.
- Finally restituisce il raggio precedente in caso di completamento normale o di errore gestito. Lo script non espande il caricamento del mondo.

### Funzione completa per filtro composto

```vb
SUB Main()
    # Uno spazio unisce le condizioni tramite AND.
    VAR id = FindAndDescribe("north east")
    UO.Print("Returned ID: " + CStr(id))
END SUB

FUNCTION FindAndDescribe(filters)
    # filters è una stringa, ad esempio "north east".
    VAR id = UO.FindMobile(filters)
    IF id = 0 THEN
        UO.Print("Nothing matched: " + filters)
        RETURN 0
    END IF
    UO.Print(UO.GetName(id) + " | " + CStr(id))
    RETURN id
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- La stringa "north east" viene trasmessa a helper. Queste sono diverse condizioni di una richiesta e non una ricerca sequenziale di obiettivi diversi.
- FindAndDescribe è dichiarato integralmente. Restituisce ID/0 senza modificare target o il carattere.

### Trova la creatura e controlla separatamente la distanza esatta

```vb
SUB Main()
    # Questa sfida cerca lo NPC non umano vivente più vicino.
    VAR found = UO.FindMobile(alive, all, all, all, mob)
    IF found = 0 THEN
        UO.Print("No loaded creature")
        RETURN
    END IF
    # Il numero 2 è la condizione BASIC, non il filtro di stringa FindMobile.
    IF UO.GetDistance(found) <= 2 THEN
        UO.Print("Creature within two tiles: " + CStr(found))
    ELSE
        UO.Print("Nearest creature is farther away")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- alive/all/all/all/mob - cinque posizioni supportate. La distanza 2 viene controllata dopo aver ottenuto il risultato più vicino.
- Tale script non controlla il percorso verso la creatura e non inizia a muoversi.

---

[ru](API-UO-FindMobile) · [en](API-UO-FindMobile-en) · [uk](API-UO-FindMobile-uk) · [de](API-UO-FindMobile-de) · [fr](API-UO-FindMobile-fr) · [it](API-UO-FindMobile-it) · [es](API-UO-FindMobile-es) · [zh-tw](API-UO-FindMobile-zh-tw) · [ja](API-UO-FindMobile-ja) · [ko](API-UO-FindMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
