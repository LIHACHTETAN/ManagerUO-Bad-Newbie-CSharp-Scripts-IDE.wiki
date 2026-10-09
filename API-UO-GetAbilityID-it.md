# UO.GetAbilityID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risolve il nome di un'abilità dell'arma o una stringa numerica nella directory del client ID.

## Sintassi esatta

```text
UO.GetAbilityID(abilityName:String) -> Integer
```

## Parametri

- `abilityName` — String: nome AbilityData, nome enum Ability o decimale ID. Gli spazi/la punteggiatura vengono rimossi durante il confronto dei nomi e non fanno distinzione tra maiuscole e minuscole.

## Restituisce

Integer 1..AbilityData.Abilities.Length - abilità conosciuta; 0 - nome sconosciuto, stringa normalizzata vuota o ID numerico fuori dalla directory.

## Comportamento

- ResolveClassicUOAbilityId analizza prima il decimale int, quindi confronta i nomi di directory normalizzati e enum. Il comando non attiva l'abilità né verifica la compatibilità con l'arma corrente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetAbilityID

Risolve il nome di un'abilità dell'arma o una stringa numerica nella directory del client ID. In questa fase vengono chiamati `ResolveAbility`. ResolveClassicUOAbilityId analizza prima il decimale int, quindi confronta i nomi di directory normalizzati e enum. Il comando non attiva l'abilità né verifica la compatibilità con l'arma corrente.

```csharp
public int GetAbilityID(string abilityName) => bridge.ResolveAbility(abilityName);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetAbilityID`.

#### 2. ResolveAbility

Il metodo `ResolveAbility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ResolveAbility`.

#### 3. ResolveClassicUOAbilityId

Il metodo `ResolveClassicUOAbilityId` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static int ResolveClassicUOAbilityId(string abilityNameOrId)
        {
            string requested = (abilityNameOrId ?? string.Empty).Trim();
            if (int.TryParse(requested, NumberStyles.Integer, CultureInfo.InvariantCulture, out int numericId))
                return numericId >= 1 && numericId <= AbilityData.Abilities.Length ? numericId : 0;

            string normalized = NormalizeAbilityName(requested);
            if (normalized.Length == 0)
                return 0;

            for (int index = 0; index < AbilityData.Abilities.Length; index++)
            {
                if (NormalizeAbilityName(AbilityData.Abilities[index].Name) == normalized
                    || NormalizeAbilityName(((Ability)(index + 1)).ToString()) == normalized)
                    return index + 1;
            }

            return 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ResolveClassicUOAbilityId`.

Risultato del comando esterno: Integer 1..AbilityData.Abilities.Length - capacità nota; 0 - nome sconosciuto, stringa normalizzata vuota o ID numerico fuori dalla directory.


## Esempi

### Risolvi il nome

```vb
# Risolvi il nome
#
# Risolve il nome di un'abilità dell'arma o una stringa numerica nella directory del client ID.
#
# Integer 1..AbilityData.Abilities.Length - abilità conosciuta; 0 - nome sconosciuto, stringa
# normalizzata vuota o ID numerico fuori dalla directory.

SUB Main()
    # Il numero rappresenta ID del catalogo, non l'uso dell'abilità.

    # Il numero rappresenta ID del catalogo, non l'uso dell'abilità.
    VAR id = UO.GetAbilityID('Armor Ignore')
    UO.Print(STR(id))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero rappresenta ID del catalogo, non l'uso dell'abilità.

### Stringa numerica

```vb
# Stringa numerica
#
# Risolve il nome di un'abilità dell'arma o una stringa numerica nella directory del client ID.
#
# Integer 1..AbilityData.Abilities.Length - abilità conosciuta; 0 - nome sconosciuto, stringa
# normalizzata vuota o ID numerico fuori dalla directory.

SUB Main()
    # La stringa 1 attraversa il percorso numerico del risolutore.

    # La stringa 1 attraversa il percorso numerico del risolutore.
    VAR id = UO.GetAbilityID('1')
    UO.Print(STR(id))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La stringa 1 attraversa il percorso numerico del risolutore.

### Nome sconosciuto

```vb
# Nome sconosciuto
#
# Risolve il nome di un'abilità dell'arma o una stringa numerica nella directory del client ID.
#
# Integer 1..AbilityData.Abilities.Length - abilità conosciuta; 0 - nome sconosciuto, stringa
# normalizzata vuota o ID numerico fuori dalla directory.

SUB Main()
    # Un nome mancante restituisce 0.

    # Un nome mancante restituisce 0.
    VAR id = UO.GetAbilityID('unknown-example-ability')
    UO.Print(STR(id))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un nome mancante restituisce 0.

---

[ru](API-UO-GetAbilityID) · [en](API-UO-GetAbilityID-en) · [uk](API-UO-GetAbilityID-uk) · [de](API-UO-GetAbilityID-de) · [fr](API-UO-GetAbilityID-fr) · [it](API-UO-GetAbilityID-it) · [es](API-UO-GetAbilityID-es) · [zh-tw](API-UO-GetAbilityID-zh-tw) · [ja](API-UO-GetAbilityID-ja) · [ko](API-UO-GetAbilityID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
