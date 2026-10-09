# UO.Move

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge se esiste un percorso automatico o passaggi di caratteri che non sono stati ancora completati.

## Sintassi esatta

```text
UO.Move() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer 1 - Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - mancano entrambi oppure il carattere non è caricato. Questo non è il numero di passi, il risultato del raggiungimento di un obiettivo precedente o il segno di come si tiene premuto il mouse.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Il comando legge solo lo stato. Se il risultato è diverso da zero, viene aggiornato il timer compatibile TicksAnim. Vengono conteggiati anche i passaggi richiesti dal mouse/tasti mentre rimangono in coda.
- Per interrompere il percorso automatico, utilizzare MoverStop. MoveOff controlla altri passaggi della tastiera.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Move

Legge se esiste un percorso automatico o passaggi di caratteri che non sono stati ancora completati.

Moduli registrati:
```text
UO.Move() -> Integer
```

Il comando legge solo lo stato. Se il risultato è diverso da zero, viene aggiornato il timer compatibile TicksAnim. Vengono conteggiati anche i passaggi richiesti dal mouse/tasti mentre rimangono in coda.

Frammento testato C#:
```csharp
public int Move()
        {
            int result = bridge.Move();
            if (result != 0)
                ticksAnim = Timer();
            return result;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Move`.

#### 2. Move

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per interrompere il percorso automatico, utilizzare MoverStop. MoveOff controlla altri passaggi della tastiera.

Frammento testato C#:
```csharp
public int Move() => IsMoving();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Move`.

Integer 1 - Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - mancano entrambi oppure il carattere non è caricato. Questo non è il numero di passi, il risultato del raggiungimento di un obiettivo precedente o il segno di come si tiene premuto il mouse.


## Esempi

### Mostra lo stato

```vb
# Mostra lo stato
#
# Legge se esiste un percorso automatico o passaggi di caratteri che non sono stati ancora completati.
#
# Integer 1 - Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - entrambi
# mancano o il carattere non è caricato. Questo non è il numero di passaggi, non il risultato del raggiungimento del precedente
# bersagli e non un segno di trattenimento del mouse.

SUB Main()
    # Non ci sono argomenti.
    # 0 non dimostra che l'obiettivo sia stato raggiunto: il percorso avrebbe potuto essere cancellato.

    UO.Print('Movement active or queued: ' + STR(UO.Move()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti.
- 0 non dimostra che l'obiettivo sia stato raggiunto: il percorso avrebbe potuto essere cancellato.

### Attesa limitata per la sosta

```vb
# Attesa limitata per la sosta
#
# Legge se esiste un percorso automatico o passaggi di caratteri che non sono stati ancora completati.
#
# Integer 1 - Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - entrambi
# mancano o il carattere non è caricato. Questo non è il numero di passaggi, non il risultato del raggiungimento del precedente
# bersagli e non un segno di trattenimento del mouse.

SUB Main()
    # 100 attende 50 ms imposta il limite approssimativo di 5 secondi.
    # Effettuare questa prova non avvia né arresta di per sé il movimento.

    VAR attempts = 0
    WHILE UO.Move() AND attempts < 100
        WAIT(50)
        attempts = attempts + 1
    WEND
    UO.Print('Still moving: ' + STR(UO.Move()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 100 attende 50 ms imposta il limite approssimativo di 5 secondi.
- Effettuare questa prova non avvia né arresta di per sé il movimento.

### Interrompi il percorso attivo

```vb
# Interrompi il percorso attivo
#
# Legge se esiste un percorso automatico o passaggi di caratteri che non sono stati ancora completati.
#
# Integer 1 - Pathfinder è attivo o i passaggi rimangono nella coda di animazione del personaggio; 0 - entrambi
# mancano o il carattere non è caricato. Questo non è il numero di passaggi, non il risultato del raggiungimento del precedente
# bersagli e non un segno di trattenimento del mouse.

SUB Main()
    # Move() controlla l'attività, MoverStop() rimuove il percorso.
    # I pacchetti già inviati possono ancora essere confermati dal server.

    IF UO.Move() THEN
        UO.MoverStop()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Move() controlla l'attività, MoverStop() rimuove il percorso.
- I pacchetti già inviati possono ancora essere confermati dal server.

---

[ru](API-UO-Move) · [en](API-UO-Move-en) · [uk](API-UO-Move-uk) · [de](API-UO-Move-de) · [fr](API-UO-Move-fr) · [it](API-UO-Move-it) · [es](API-UO-Move-es) · [zh-tw](API-UO-Move-zh-tw) · [ja](API-UO-Move-ja) · [ko](API-UO-Move-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
