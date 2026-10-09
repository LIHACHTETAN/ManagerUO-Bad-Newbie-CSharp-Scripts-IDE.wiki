# UO.AlwaysRun

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o modifica l'impostazione della corsa costante del profilo corrente ClassicUO.

## Sintassi esatta

```text
UO.AlwaysRun() -> Integer
UO.AlwaysRun(enabled:Integer) -> Unit
```

## Parametri

- `enabled` — `0` disabilita il funzionamento costante; qualsiasi valore diverso da zero lo attiva.

## Restituisce

La forma senza argomenti restituisce `1` se l'impostazione è abilitata, altrimenti `0`. Il modulo con un argomento restituisce `Unit`.

## Comportamento

- Il valore viene letto dal profilo corrente. L'installazione modifica `AlwaysRun` e salva il profilo corrente. Senza un profilo attivo, getter restituisce `0` e setter segnala un errore nel registro del client e non modifica l'impostazione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. AlwaysRun

Legge o modifica l'impostazione di corsa costante del profilo ClassicUO corrente. In questa fase vengono chiamati `AlwaysRun`. Il valore viene letto dal profilo corrente. L'installazione modifica `AlwaysRun` e salva il profilo corrente. Senza un profilo attivo, getter restituisce `0` e setter segnala un errore nel registro del client e non modifica l'impostazione.

```csharp
public int AlwaysRun() => bridge.AlwaysRun();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `AlwaysRun`.

#### 2. AlwaysRun

Il metodo `AlwaysRun` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `AlwaysRun`.

```csharp
public void AlwaysRun(int enabled) => bridge.AlwaysRun(enabled);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `AlwaysRun`.

#### 3. AlwaysRun

Il metodo `AlwaysRun` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int AlwaysRun() => Invoke(() => ProfileManager.CurrentProfile?.AlwaysRun == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AlwaysRun`.

#### 4. AlwaysRun

Il metodo `AlwaysRun` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void AlwaysRun(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.AlwaysRun: no active profile");
                return;
            }

            ProfileManager.CurrentProfile.AlwaysRun = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AlwaysRun`.

Riepilogo dei comandi esterni: il modulo senza argomenti restituisce `1` se l'impostazione è abilitata, altrimenti `0`. Il modulo con un argomento restituisce `Unit`.


## Esempi

### Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.

```vb
# Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.
#
# Legge o modifica l'impostazione della corsa costante del profilo corrente ClassicUO.
#
# La forma senza argomenti restituisce `1` se l'impostazione è abilitata, altrimenti `0`. Il
# modulo con un argomento restituisce `Unit`.

SUB Main()
    # Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.

    # Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.
    VAR isAlwaysRunning = UO.AlwaysRun()
    UO.Print(CStr(isAlwaysRunning))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.

### Abilita la corsa costante e salva le impostazioni del profilo corrente.

```vb
# Abilita la corsa costante e salva le impostazioni del profilo corrente.
#
# Legge o modifica l'impostazione della corsa costante del profilo corrente ClassicUO.
#
# La forma senza argomenti restituisce `1` se l'impostazione è abilitata, altrimenti `0`. Il
# modulo con un argomento restituisce `Unit`.

SUB Main()
    # Abilita la corsa costante e salva le impostazioni del profilo corrente.

    # Abilita la corsa costante e salva le impostazioni del profilo corrente.
    UO.AlwaysRun(1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Abilita la corsa costante e salva le impostazioni del profilo corrente.

### Disabilita l'esecuzione costante solo se è attualmente abilitata.

```vb
# Disabilita l'esecuzione costante solo se è attualmente abilitata.
#
# Legge o modifica l'impostazione della corsa costante del profilo corrente ClassicUO.
#
# La forma senza argomenti restituisce `1` se l'impostazione è abilitata, altrimenti `0`. Il
# modulo con un argomento restituisce `Unit`.

SUB Main()
    # Disabilita l'esecuzione costante solo se è attualmente abilitata.

    # Disabilita l'esecuzione costante solo se è attualmente abilitata.
    IF UO.AlwaysRun() <> 0 THEN
        UO.AlwaysRun(0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Disabilita l'esecuzione costante solo se è attualmente abilitata.

---

[ru](API-UO-AlwaysRun) · [en](API-UO-AlwaysRun-en) · [uk](API-UO-AlwaysRun-uk) · [de](API-UO-AlwaysRun-de) · [fr](API-UO-AlwaysRun-fr) · [it](API-UO-AlwaysRun-it) · [es](API-UO-AlwaysRun-es) · [zh-tw](API-UO-AlwaysRun-zh-tw) · [ja](API-UO-AlwaysRun-ja) · [ko](API-UO-AlwaysRun-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
