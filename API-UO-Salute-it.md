# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede un'animazione di saluto.

## Sintassi esatta

```text
UO.Salute() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Salute chiama GameActions.EmoteAction("salute") tramite Invoke. Questa è l'azione del personaggio, non il testo di UO.Say.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede un'animazione di saluto.

Salute chiama GameActions.EmoteAction("salute") tramite Invoke. Questa è l'azione del personaggio, non il testo di UO.Say.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute chiama GameActions.EmoteAction("salute") tramite Invoke. Questa è l'azione del personaggio, non il testo di UO.Say.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Salute`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede un'animazione di saluto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede un'animazione di saluto.

    # Richiede un'animazione di saluto.
    UO.Salute()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede un'animazione di saluto.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede un'animazione di saluto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Salute chiama GameActions.EmoteAction("salute") tramite Invoke. Questa è un'azione del personaggio, non
    # testo UO.Say.

    # Salute chiama GameActions.EmoteAction("salute") tramite Invoke. Questa è l'azione del personaggio, non il testo di UO.Say.
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salute chiama GameActions.EmoteAction("salute") tramite Invoke. Questa è l'azione del personaggio, non il testo di UO.Say.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede un'animazione di saluto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
