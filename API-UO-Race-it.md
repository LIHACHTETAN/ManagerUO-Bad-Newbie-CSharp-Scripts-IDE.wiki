# UO.Race

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la razza del personaggio dal modello client.

## Sintassi esatta

```text
UO.Race() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun carattere caricato. Questo non è body/graphic e nemmeno serial.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge la razza del personaggio dal modello client.

Moduli registrati:
```text
UO.Race() -> Any
```

I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.

Frammento testato C#:
```csharp
case "race": return new InjectionValue(bridge.Race);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun carattere caricato. Questo non è body/graphic e nemmeno serial.


## Esempi

### Mostra il valore attuale del tuo personaggio

```vb
# Mostra il valore attuale del tuo personaggio
#
# Legge la razza del personaggio dal modello client.
#
# Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa non caricato
# carattere. Questo non è body/graphic e nemmeno serial.

SUB Main()
    # La chiamata senza argomenti si riferisce a self. La razza del personaggio viene salvata in value.
    # STR converte il numero per l'output e non modifica il significato del risultato.

    VAR value = UO.Race()
    UO.Print('Race: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata senza argomenti si riferisce a self. La razza del personaggio viene salvata in value.
- STR converte il numero per l'output e non modifica il significato del risultato.

### Utilizzare il valore nella convalida dell'applicazione

```vb
# Utilizzare il valore nella convalida dell'applicazione
#
# Legge la razza del personaggio dal modello client.
#
# Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa non caricato
# carattere. Questo non è body/graphic e nemmeno serial.

SUB Main()
    # Il valore viene letto una volta senza argomenti. La razza del personaggio viene utilizzata nel calcolo mostrato
    # o condizione.
    # Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo salva server
    # unità e limitazioni sopra descritte.

    VAR value = UO.Race()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore viene letto una volta senza argomenti. La razza del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

### Vedi il cambiamento in un secondo

```vb
# Vedi il cambiamento in un secondo
#
# Legge la razza del personaggio dal modello client.
#
# Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa non caricato
# carattere. Questo non è body/graphic e nemmeno serial.

SUB Main()
    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) dà una pausa in millisecondi
    # tra le immagini.
    # Cambiamento rispetto: razza del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito.
    # Gli eventi entro questo secondo potrebbero essere persi.

    VAR before = UO.Race()
    WAIT(1000)
    VAR after = UO.Race()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
- Cambiamento rispetto: razza del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

---

[ru](API-UO-Race) · [en](API-UO-Race-en) · [uk](API-UO-Race-uk) · [de](API-UO-Race-de) · [fr](API-UO-Race-fr) · [it](API-UO-Race-it) · [es](API-UO-Race-es) · [zh-tw](API-UO-Race-zh-tw) · [ja](API-UO-Race-ja) · [ko](API-UO-Race-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
