# UO.OpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede che la porta venga aperta per il personaggio.

## Sintassi esatta

```text
UO.OpenDoor() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- OpenDoor chiama GameActions.OpenDoor tramite Invoke. Non sono accettate porte Serial; le regole di ricerca e apertura appartengono a GameActions/server.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede che la porta venga aperta per il personaggio.

OpenDoor chiama GameActions.OpenDoor tramite Invoke. Non sono accettate porte Serial; le regole di ricerca e apertura appartengono a GameActions/server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. OpenDoor

OpenDoor chiama GameActions.OpenDoor tramite Invoke. Non sono accettate porte Serial; le regole di ricerca e apertura appartengono a GameActions/server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `OpenDoor`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede che la porta venga aperta per il personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede che la porta venga aperta per il personaggio.

    # Richiede che la porta venga aperta per il personaggio.
    UO.OpenDoor()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede che la porta venga aperta per il personaggio.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede che la porta venga aperta per il personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # OpenDoor chiama GameActions.OpenDoor tramite Invoke. Non sono accettate porte Serial; ricerca e
    # le regole di apertura appartengono a GameActions/server.

    # OpenDoor chiama GameActions.OpenDoor tramite Invoke. Non sono accettate porte Serial; le regole di ricerca e apertura appartengono a GameActions/server.
    If UO.IsOnline() Then
        UO.OpenDoor()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- OpenDoor chiama GameActions.OpenDoor tramite Invoke. Non sono accettate porte Serial; le regole di ricerca e apertura appartengono a GameActions/server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede che la porta venga aperta per il personaggio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.OpenDoor()
    UO.Wait(250)
    UO.Print("Door request sent")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-OpenDoor) · [en](API-UO-OpenDoor-en) · [uk](API-UO-OpenDoor-uk) · [de](API-UO-OpenDoor-de) · [fr](API-UO-OpenDoor-fr) · [it](API-UO-OpenDoor-it) · [es](API-UO-OpenDoor-es) · [zh-tw](API-UO-OpenDoor-zh-tw) · [ja](API-UO-OpenDoor-ja) · [ko](API-UO-OpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
