# UO.GetYellowBar

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla il flag giallo della barra della salute mobile.

## Sintassi esatta

```text
UO.GetYellowBar(id:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.
- `MobID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target. L'argomento è obbligatorio; per te, trasmetti self.

## Restituisce

Integer 1 - mobile caricato ha l'attributo IsYellowHits. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Questo è un flag server/compatibile, non un colore del tema IDE o una quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questo è un flag server/compatibile, non il colore del tema IDE o la quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetYellowBar

Controlla il flag giallo della barra della salute mobile.

Moduli registrati:
```text
UO.GetYellowBar(id:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
public int GetYellowBar(InjectionValue id) => bridge.GetYellowBar(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetYellowBar`.

#### 2. GetYellowBar

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetYellowBar`.

Integer 1 - mobile caricato ha l'attributo IsYellowHits. Integer 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o cancellato. Questo è un flag server/compatibile, non un colore del tema IDE o una quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.


## Esempi

### Controlla la tua condizione

```vb
# Controlla la tua condizione
#
# Controlla il flag giallo della barra della salute mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsYellowHits. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Questo è un flag server/compatibile, non un colore
# argomenti IDE e non quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server sì
# designare la protezione in modo diverso.

SUB Main()
    # L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
    # Questo è un flag server/compatibile, non il colore del tema IDE o la quantità HP. Nessuna bandiera
    # dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

    VAR state = UO.GetYellowBar('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento self sceglie chiaramente il suo carattere. state - solo 1/0.
- Questo è un flag server/compatibile, non il colore del tema IDE o la quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

### Controlla mobile selezionato

```vb
# Controlla mobile selezionato
#
# Controlla il flag giallo della barra della salute mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsYellowHits. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Questo è un flag server/compatibile, non un colore
# argomenti IDE e non quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server sì
# designare la protezione in modo diverso.

SUB Main()
    # IsNpc esclude articolo e oggetto sconosciuto. target salva uno serial, non un collegamento live
    # al mutevole lasttarget.
    # Il risultato si riferisce al campo IsYellowHits. I dati vengono aggiornati solo dopo la ricezione
    # stato corrispondente da parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.GetYellowBar(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- IsNpc esclude articolo e oggetto sconosciuto. target memorizza uno serial, anziché un collegamento live a uno lasttarget che cambia.
- Il risultato si riferisce al campo IsYellowHits. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

### Confronta lo stato prima e dopo la pausa

```vb
# Confronta lo stato prima e dopo la pausa
#
# Controlla il flag giallo della barra della salute mobile.
#
# Integer 1 - mobile caricato ha l'attributo IsYellowHits. Integer 0 - nessun segno,
# l'oggetto non è mobile, sconosciuto o eliminato. Questo è un flag server/compatibile, non un colore
# argomenti IDE e non quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server sì
# designare la protezione in modo diverso.

SUB Main()
    # WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
    # Vengono confrontate due fotografie. I cambiamenti intermedi possono essere persi e non è continuo
    # iscrizione agli eventi del server.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.GetYellowBar(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.GetYellowBar(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT(500) — pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due fotografie. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

---

[ru](API-UO-GetYellowBar) · [en](API-UO-GetYellowBar-en) · [uk](API-UO-GetYellowBar-uk) · [de](API-UO-GetYellowBar-de) · [fr](API-UO-GetYellowBar-fr) · [it](API-UO-GetYellowBar-it) · [es](API-UO-GetYellowBar-es) · [zh-tw](API-UO-GetYellowBar-zh-tw) · [ja](API-UO-GetYellowBar-ja) · [ko](API-UO-GetYellowBar-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
