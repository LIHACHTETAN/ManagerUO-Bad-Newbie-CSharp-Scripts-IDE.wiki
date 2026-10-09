# UO.GetAbilityName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce il nome dell'abilità di un'arma dalla sua directory ID.

## Sintassi esatta

```text
UO.GetAbilityName(abilityId:Integer) -> String
```

## Parametri

- `abilityId` — Integer: l'indicizzazione di ID inizia da 1; bridge legge AbilityData.Abilities[abilityId-1].

## Restituisce

Nome della directory String. Per ID inferiore a 1 o maggiore della lunghezza della directory, viene restituita una stringa vuota.

## Comportamento

- La lettura è locale e non attiva l'abilità. ID del catalogo non significa che l'abilità sia presente nell'arma attuale.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetAbilityName

Restituisce il nome dell'abilità di un'arma dalla sua directory ID. In questa fase vengono chiamati `GetAbilityName`. La lettura è locale e non attiva l'abilità. ID del catalogo non significa che l'abilità sia presente nell'arma attuale.

```csharp
public string GetAbilityName(int abilityId) => bridge.GetAbilityName(abilityId);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetAbilityName`.

#### 2. GetAbilityName

Il metodo `GetAbilityName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetAbilityName(int abilityId) => abilityId >= 1 && abilityId <= AbilityData.Abilities.Length
            ? AbilityData.Abilities[abilityId - 1].Name
            : string.Empty;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetAbilityName`.

Risultato del comando esterno: nome della directory String. Per ID inferiore a 1 o maggiore della lunghezza della directory, viene restituita una stringa vuota.


## Esempi

### Nome

```vb
# Nome
#
# Restituisce il nome dell'abilità di un'arma dalla sua directory ID.
#
# Nome della directory String. Per ID inferiore a 1 o maggiore della lunghezza della directory,
# viene restituita una stringa vuota.

SUB Main()
    # ID 1 corrisponde al primo elemento della directory.

    # ID 1 corrisponde al primo elemento della directory.
    VAR name = UO.GetAbilityName(1)
    UO.Print(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ID 1 corrisponde al primo elemento della directory.

### Risoluzione inversa

```vb
# Risoluzione inversa
#
# Restituisce il nome dell'abilità di un'arma dalla sua directory ID.
#
# Nome della directory String. Per ID inferiore a 1 o maggiore della lunghezza della directory,
# viene restituita una stringa vuota.

SUB Main()
    # Il nome viene restituito in base a ID trovato dal risolutore.

    # Il nome viene restituito in base a ID trovato dal risolutore.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        UO.Print(UO.GetAbilityName(id))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nome viene restituito in base a ID trovato dal risolutore.

### ID non valido

```vb
# ID non valido
#
# Restituisce il nome dell'abilità di un'arma dalla sua directory ID.
#
# Nome della directory String. Per ID inferiore a 1 o maggiore della lunghezza della directory,
# viene restituita una stringa vuota.

SUB Main()
    # ID 0 restituisce una stringa di lunghezza 0.

    # ID 0 restituisce una stringa di lunghezza 0.
    VAR name = UO.GetAbilityName(0)
    UO.Print(STR(Len(name)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ID 0 restituisce una stringa di lunghezza 0.

---

[ru](API-UO-GetAbilityName) · [en](API-UO-GetAbilityName-en) · [uk](API-UO-GetAbilityName-uk) · [de](API-UO-GetAbilityName-de) · [fr](API-UO-GetAbilityName-fr) · [it](API-UO-GetAbilityName-it) · [es](API-UO-GetAbilityName-es) · [zh-tw](API-UO-GetAbilityName-zh-tw) · [ja](API-UO-GetAbilityName-ja) · [ko](API-UO-GetAbilityName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
