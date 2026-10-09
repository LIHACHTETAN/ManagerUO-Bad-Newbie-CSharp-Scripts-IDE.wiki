# UO.ShowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Apre una finestra di registro del client locale.

## Sintassi esatta

```text
UO.ShowJournal() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Apre una finestra di registro del client locale.

ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ShowJournal

ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ShowJournal`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Apre una finestra di registro del client locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Apre una finestra di registro del client locale.

    # Apre una finestra di registro del client locale.
    UO.ShowJournal()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Apre una finestra di registro del client locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Apre una finestra di registro del client locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server
    # viene inviato.

    # ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.
    UO.Print("Journal example")
    UO.ShowJournal()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Apre una finestra di registro del client locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.ShowJournal()
    UO.Print(UO.LineCount())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-ShowJournal) · [en](API-UO-ShowJournal-en) · [uk](API-UO-ShowJournal-uk) · [de](API-UO-ShowJournal-de) · [fr](API-UO-ShowJournal-fr) · [it](API-UO-ShowJournal-it) · [es](API-UO-ShowJournal-es) · [zh-tw](API-UO-ShowJournal-zh-tw) · [ja](API-UO-ShowJournal-ja) · [ko](API-UO-ShowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
