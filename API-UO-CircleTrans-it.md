# UO.CircleTrans

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.

## Sintassi esatta

```text
UO.CircleTrans() -> Integer
UO.CircleTrans(enabled:Integer) -> Unit
```

## Parametri

- `enabled` — Integer: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza argomenti, l'impostazione è di sola lettura.

## Restituisce

Senza argomento Integer 1/0; il modulo con un argomento restituisce Unit.

## Comportamento

- La lettura in assenza di profilo restituisce 0. Una voce senza profilo stampa un errore; se c'è un profilo, cambia UseCircleOfTransparency e salva il profilo. Questa è una personalizzazione visiva del client.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. CircleTrans

Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo. In questa fase vengono chiamati `CircleTrans`. La lettura in assenza di profilo restituisce 0. Una voce senza profilo stampa un errore; se c'è un profilo, cambia UseCircleOfTransparency e salva il profilo. Questa è una personalizzazione visiva del client.

```csharp
public int CircleTrans() => bridge.CircleTrans();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CircleTrans`.

#### 2. CircleTrans

Il metodo `CircleTrans` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `CircleTrans`.

```csharp
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CircleTrans`.

#### 3. CircleTrans

Il metodo `CircleTrans` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int CircleTrans() => Invoke(() => ProfileManager.CurrentProfile?.UseCircleOfTransparency == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CircleTrans`.

#### 4. CircleTrans

Il metodo `CircleTrans` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void CircleTrans(int enabled) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null)
            {
                Error("UO.CircleTrans: no active profile");
                return;
            }
            ProfileManager.CurrentProfile.UseCircleOfTransparency = enabled != 0;
            ProfileManager.SaveCurrentProfile();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CircleTrans`.

Risultato del comando esterno: Senza argomento Integer 1/0; il modulo con un argomento restituisce Unit.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.
#
# Senza argomento Integer 1/0; il modulo con un argomento restituisce Unit.

SUB Main()
    # La lettura non cambia il profilo.

    # La lettura non cambia il profilo.
    VAR enabled = UO.CircleTrans()
    UO.Print(STR(enabled))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La lettura non cambia il profilo.

### Abilita la trasparenza

```vb
# Abilita la trasparenza
#
# Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.
#
# Senza argomento Integer 1/0; il modulo con un argomento restituisce Unit.

SUB Main()
    # La registrazione mantiene attivo il cerchio di trasparenza.

    # La registrazione mantiene attivo il cerchio di trasparenza.
    UO.CircleTrans(1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La registrazione mantiene attivo il cerchio di trasparenza.

### Ripristina il valore precedente

```vb
# Ripristina il valore precedente
#
# Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.
#
# Senza argomento Integer 1/0; il modulo con un argomento restituisce Unit.

SUB Main()
    # Il flag salvato viene ripristinato dopo una modifica temporanea dell'impostazione.

    # Il flag salvato viene ripristinato dopo una modifica temporanea dell'impostazione.
    VAR previous = UO.CircleTrans()
    UO.CircleTrans(0)
    UO.CircleTrans(previous)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il flag salvato viene ripristinato dopo una modifica temporanea dell'impostazione.

---

[ru](API-UO-CircleTrans) · [en](API-UO-CircleTrans-en) · [uk](API-UO-CircleTrans-uk) · [de](API-UO-CircleTrans-de) · [fr](API-UO-CircleTrans-fr) · [it](API-UO-CircleTrans-it) · [es](API-UO-CircleTrans-es) · [zh-tw](API-UO-CircleTrans-zh-tw) · [ja](API-UO-CircleTrans-ja) · [ko](API-UO-CircleTrans-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
