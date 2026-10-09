# UO.SetARStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Abilita o disabilita la riconnessione automatica.

## Sintassi esatta

```text
UO.SetARStatus(Value:Any) -> Unit
```

## Parametri

- `Value` — 0 si spegne; qualsiasi numero intero diverso da zero include.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come enabled != 0; Non è previsto il login/logout immediato al server.
- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Abilita o disabilita la riconnessione automatica.

Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come enabled != 0; Non è previsto il login/logout immediato al server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetAutoReconnect

Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come enabled != 0; Non è previsto il login/logout immediato al server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetAutoReconnect`.

Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Abilita o disabilita la riconnessione automatica.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Abilita o disabilita la riconnessione automatica.

    # Abilita o disabilita la riconnessione automatica.
    UO.SetARStatus(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Abilita o disabilita la riconnessione automatica.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Abilita o disabilita la riconnessione automatica.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il significato è interpretato
    # come enabled != 0; Non è previsto il login/logout immediato al server.

    # Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come enabled != 0; Non è previsto il login/logout immediato al server.
    UO.SetARStatus(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come enabled != 0; Non è previsto il login/logout immediato al server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Abilita o disabilita la riconnessione automatica.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non lo è
    # conferma l'elaborazione da parte del server.

    # Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode viene passato come argomento separato
    UO.SetARStatus(mode)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

---

[ru](API-UO-SetARStatus) · [en](API-UO-SetARStatus-en) · [uk](API-UO-SetARStatus-uk) · [de](API-UO-SetARStatus-de) · [fr](API-UO-SetARStatus-fr) · [it](API-UO-SetARStatus-it) · [es](API-UO-SetARStatus-es) · [zh-tw](API-UO-SetARStatus-zh-tw) · [ja](API-UO-SetARStatus-ja) · [ko](API-UO-SetARStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
