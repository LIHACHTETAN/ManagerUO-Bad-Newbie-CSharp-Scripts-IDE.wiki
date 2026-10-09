# UO.WorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il numero della carta corrente dal modello client.

## Sintassi esatta

```text
UO.WorldNum() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer - indice della carta attuale del cliente, solitamente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Il server dell'utente può utilizzare un diverso set di carte. 0 è una scheda a tutti gli effetti, non è un segno di errore.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il numero della carta corrente dal modello client.

Moduli registrati:
```text
UO.WorldNum() -> Any
```

I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.

Frammento testato C#:
```csharp
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer - indice della carta attuale del cliente, solitamente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Il server dell'utente può utilizzare un diverso set di carte. 0 è una scheda a tutti gli effetti, non è un segno di errore.


## Esempi

### Mostra il valore attuale del tuo personaggio

```vb
# Mostra il valore attuale del tuo personaggio
#
# Legge il numero della carta corrente dal modello client.
#
# Integer - indice della carta attuale del cliente, solitamente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. Il server dell'utente può utilizzare un diverso set di carte. 0 —
# Una mappa completa, non un segno di errore.

SUB Main()
    # La chiamata senza argomenti si riferisce a self. Il numero della carta attuale è memorizzato in value.
    # STR converte il numero per l'output e non modifica il significato del risultato.

    VAR value = UO.WorldNum()
    UO.Print('WorldNum: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata senza argomenti si riferisce a self. Il numero della carta attuale è memorizzato in value.
- STR converte il numero per l'output e non modifica il significato del risultato.

### Utilizzare il valore nella convalida dell'applicazione

```vb
# Utilizzare il valore nella convalida dell'applicazione
#
# Legge il numero della carta corrente dal modello client.
#
# Integer - indice della carta attuale del cliente, solitamente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. Il server dell'utente può utilizzare un diverso set di carte. 0 —
# Una mappa completa, non un segno di errore.

SUB Main()
    # Il valore viene letto una volta senza argomenti. Nell'immagine mostrata viene utilizzato il numero della carta corrente
    # calcolo o condizione.
    # Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo salva server
    # unità e limitazioni sopra descritte.

    VAR value = UO.WorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore viene letto una volta senza argomenti. Il numero della carta corrente viene utilizzato nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

### Vedi il cambiamento in un secondo

```vb
# Vedi il cambiamento in un secondo
#
# Legge il numero della carta corrente dal modello client.
#
# Integer - indice della carta attuale del cliente, solitamente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. Il server dell'utente può utilizzare un diverso set di carte. 0 —
# Una mappa completa, non un segno di errore.

SUB Main()
    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) dà una pausa in millisecondi
    # tra le immagini.
    # La variazione confrontata è il numero della carta attuale. Un esempio non cambia nulla al mondo e non aspetta
    # infinitamente. Gli eventi entro questo secondo potrebbero essere persi.

    VAR before = UO.WorldNum()
    WAIT(1000)
    VAR after = UO.WorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
- La variazione confrontata è il numero della carta attuale. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

---

[ru](API-UO-WorldNum) · [en](API-UO-WorldNum-en) · [uk](API-UO-WorldNum-uk) · [de](API-UO-WorldNum-de) · [fr](API-UO-WorldNum-fr) · [it](API-UO-WorldNum-it) · [es](API-UO-WorldNum-es) · [zh-tw](API-UO-WorldNum-zh-tw) · [ja](API-UO-WorldNum-ja) · [ko](API-UO-WorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
