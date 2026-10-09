# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia a Windows/SDL una richiesta per portare in primo piano la finestra del client corrente. Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto, un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema di finestre.

## Sintassi esatta

```text
UO.ActivateHandle() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

`Unit`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a finestre lo ha portato in primo piano.

## Comportamento

- Il client apre la finestra di visualizzazione del gioco tramite SDL. Il comando non invia un pacchetto di gioco né esegue un'azione nel mondo. Una finestra ridotta a icona o limitazioni del sistema di finestre potrebbero impedire l'effettiva messa a fuoco.
- RequireGameView richiede Client.Game. Se la finestra grafica ClassicUO non è aperta, bridge genera InvalidOperationException. SDL_RaiseWindow richiede l'innalzamento di una finestra esistente; La decisione sulla messa a fuoco è lasciata al sistema a finestre.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ActivateHandle

Invia a Windows/SDL una richiesta per portare in primo piano la finestra del client corrente. Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto, un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema di finestre. In questa fase vengono chiamati `ActivateHandle`. Il client apre la finestra di visualizzazione del gioco tramite SDL. Il comando non invia un pacchetto di gioco né esegue un'azione nel mondo. Una finestra ridotta a icona o limitazioni del sistema di finestre potrebbero impedire l'effettiva messa a fuoco.

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ActivateHandle`.

#### 2. ActivateHandle

Il metodo `ActivateHandle` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ActivateHandle`.

#### 3. RequireGameView

RequireGameView richiede Client.Game. Se la finestra grafica ClassicUO non è aperta, bridge genera InvalidOperationException. SDL_RaiseWindow richiede l'innalzamento di una finestra esistente; La decisione sulla messa a fuoco è lasciata al sistema a finestre.

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequireGameView`.

Risultato del comando esterno: `Unit`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a finestre lo ha portato in primo piano.


## Esempi

### Richiedere che la finestra del client venga portata in primo piano.

```vb
# Richiedere che la finestra del client venga portata in primo piano.
#
# Invia a Windows/SDL una richiesta per portare in primo piano la finestra del client corrente.
# Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto,
# un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema
# di finestre.
#
# `Unit`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a
# finestre lo ha portato in primo piano.

SUB Main()
    # Richiedere che la finestra del client venga portata in primo piano.

    # Richiedere che la finestra del client venga portata in primo piano.
    UO.ActivateHandle()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiedere che la finestra del client venga portata in primo piano.

### Non richiedere il focus della finestra prima di connetterti al gioco.

```vb
# Non richiedere il focus della finestra prima di connetterti al gioco.
#
# Invia a Windows/SDL una richiesta per portare in primo piano la finestra del client corrente.
# Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto,
# un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema
# di finestre.
#
# `Unit`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a
# finestre lo ha portato in primo piano.

SUB Main()
    # Non richiedere il focus della finestra prima di connetterti al gioco.

    # Non richiedere il focus della finestra prima di connetterti al gioco.
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non richiedere il focus della finestra prima di connetterti al gioco.

### Avvolgi l'azione della finestra in una procedura riutilizzabile.

```vb
# Avvolgi l'azione della finestra in una procedura riutilizzabile.
#
# Invia a Windows/SDL una richiesta per portare in primo piano la finestra del client corrente.
# Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto,
# un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema
# di finestre.
#
# `Unit`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a
# finestre lo ha portato in primo piano.

SUB RunAction()
    # Avvolgi l'azione della finestra in una procedura riutilizzabile.
    UO.ActivateHandle()
END SUB

SUB Main()
    # Avvolgi l'azione della finestra in una procedura riutilizzabile.
    # Eseguire la richiesta tramite una procedura ausiliaria.

    # Eseguire la richiesta tramite una procedura ausiliaria.
    RunAction()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Avvolgi l'azione della finestra in una procedura riutilizzabile.
- Eseguire la richiesta tramite una procedura ausiliaria.

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
