# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Imposta localmente l'illuminazione complessiva del client.

## Sintassi esatta

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## Parametri

- `value` — Intero opzionale: 0..30, limitato a questo intervallo. La forma senza argomenti utilizza 0; Questa è una scrittura, non una lettura.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall il valore limitato di byte.
- Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Il seguente pacchetto di server di illuminazione può sostituire il valore.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Imposta localmente l'illuminazione complessiva del client.

ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall il valore limitato di byte.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall il valore limitato di byte.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetLight`.

Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Il seguente pacchetto di server di illuminazione può sostituire il valore.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Imposta localmente l'illuminazione complessiva del client.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Imposta localmente l'illuminazione complessiva del client.

    # Imposta localmente l'illuminazione complessiva del client.
    UO.Light()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Imposta localmente l'illuminazione complessiva del client.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Imposta localmente l'illuminazione complessiva del client.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight
    # assegna a Light.Overall e Light.RealOverall il valore limitato byte.

    # ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall il valore limitato di byte.
    UO.Light(15)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias passa Arg(0), dove l'argomento mancante è 0. SetLight assegna a Light.Overall e Light.RealOverall il valore limitato di byte.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Imposta localmente l'illuminazione complessiva del client.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Server successivo
    # il pacchetto di illuminazione può sostituire il valore.

    # Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Il seguente pacchetto di server di illuminazione può sostituire il valore.
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non modifica l'illuminazione degli altri giocatori e non lo richiede al server. Il seguente pacchetto di server di illuminazione può sostituire il valore.

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
