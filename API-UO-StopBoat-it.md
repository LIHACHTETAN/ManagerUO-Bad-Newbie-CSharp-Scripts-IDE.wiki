# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede alla barca di fermarsi.

## Sintassi esatta

```text
UO.StopBoat() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- StopBoat chiama BoatMovingManager.MoveRequest con direzione Player.Direction (o North senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede alla barca di fermarsi.

StopBoat chiama BoatMovingManager.MoveRequest con direzione Player.Direction (o North senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat chiama BoatMovingManager.MoveRequest con direzione Player.Direction (o North senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `StopBoat`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede alla barca di fermarsi.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede alla barca di fermarsi.

    # Richiede alla barca di fermarsi.
    UO.StopBoat()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede alla barca di fermarsi.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede alla barca di fermarsi.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # StopBoat chiama BoatMovingManager.MoveRequest con direzione Player.Direction (o North senza
    # Player) e speed=0. La richiesta non restituisce la posizione del server della barca.

    # StopBoat chiama BoatMovingManager.MoveRequest con direzione Player.Direction (o North senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- StopBoat chiama BoatMovingManager.MoveRequest con direzione Player.Direction (o North senza Player) e speed=0. La richiesta non restituisce la posizione del server della barca.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede alla barca di fermarsi.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
