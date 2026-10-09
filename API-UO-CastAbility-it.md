# UO.CastAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cambia l'abilità selezionata dell'arma corrente tramite UseAbility: richiamare nuovamente un'abilità già selezionata rimuove la selezione.

## Sintassi esatta

```text
UO.CastAbility(abilityId:Integer) -> Integer
UO.CastAbility(abilityName:String) -> Integer
```

## Parametri

- `abilityName` — Nome dell'abilità o stringa numerica risolta da ResolveClassicUOAbilityId; il valore sconosciuto dà 0.
- `abilityId` — Integer da 1 alla lunghezza di catalogo AbilityData.Abilities; l'abilità deve corrispondere a primary o secondary del personaggio corrente.

## Restituisce

Integer 1 - il client ha chiamato l'attuale abilità primary/secondary; 0 - nessun personaggio, ID sconosciuto o l'abilità non corrisponde all'arma attuale.

## Comportamento

- 1 descrive l'accettazione di una richiesta del client, piuttosto che un successo o un drenaggio di risorse da parte del server. ID, che non è l'abilità primary/secondary corrente, restituisce 0 anche se è nel catalogo.
- GameActions.UsePrimaryAbility/UseSecondaryAbility controlla il bit 0x80. Quando il bit è spento, deseleziona l'altra opzione e invia l'abilità selezionata; quando è già acceso, invia ID 0 per spegnerlo. Quindi il bit viene cambiato. La restituzione di 1 conferma la chiamata a questo ramo cliente, compreso lo spegnimento.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. UseAbility

Attiva l'abilità selezionata dell'arma corrente; entrambe le forme utilizzano lo stesso UseAbility di UO.UseAbility. In questa fase vengono chiamati `ResolveAbility`, `UseAbility`. 1 descrive l'accettazione di una richiesta del client, piuttosto che un successo o un drenaggio di risorse da parte del server. ID, che non è l'abilità primary/secondary corrente, restituisce 0 anche se è nel catalogo.

```csharp
public int UseAbility(string abilityName)
        {
            int abilityId = bridge.ResolveAbility(abilityName);
            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UseAbility`.

#### 2. UseAbility

Il metodo `UseAbility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `UseAbility`.

```csharp
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UseAbility`.

#### 3. ResolveAbility

Il metodo `ResolveAbility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int ResolveAbility(string abilityNameOrId) => ResolveClassicUOAbilityId(abilityNameOrId);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ResolveAbility`.

#### 4. UseAbility

Il metodo `UseAbility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int UseAbility(int abilityId) => Invoke(() =>
        {
            if (_world.Player == null || abilityId < 1 || abilityId > AbilityData.Abilities.Length)
                return 0;

            int primary = (byte)_world.Player.Abilities[0] & 0x7F;
            int secondary = (byte)_world.Player.Abilities[1] & 0x7F;
            if (abilityId == primary)
            {
                GameActions.UsePrimaryAbility(_world);
                return 1;
            }
            if (abilityId == secondary)
            {
                GameActions.UseSecondaryAbility(_world);
                return 1;
            }
            return 0;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseAbility`.

#### 5. ResolveClassicUOAbilityId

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

#### 6. UsePrimaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility controlla il bit 0x80. Quando il bit è spento, deseleziona l'altra opzione e invia l'abilità selezionata; quando è già acceso, invia ID 0 per spegnerlo. Quindi il bit viene cambiato. La restituzione di 1 conferma la chiamata a questo ramo cliente, compreso lo spegnimento.

```csharp
public static void UsePrimaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref var ability = ref world.Player.Abilities[0];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, true);
            }
            else
            {
                SendAbility(world, 0, true);
            }

            ability ^= (Ability) 0x80;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `UsePrimaryAbility`.

#### 7. UseSecondaryAbility

GameActions.UsePrimaryAbility/UseSecondaryAbility controlla il bit 0x80. Quando il bit è spento, deseleziona l'altra opzione e invia l'abilità selezionata; quando è già acceso, invia ID 0 per spegnerlo. Quindi il bit viene cambiato. La restituzione di 1 conferma la chiamata a questo ramo cliente, compreso lo spegnimento.

```csharp
public static void UseSecondaryAbility(World world)
        {
            if (world?.Player == null)
                return;

            ref Ability ability = ref world.Player.Abilities[1];

            if (((byte) ability & 0x80) == 0)
            {
                for (int i = 0; i < 2; i++)
                {
                    world.Player.Abilities[i] &= (Ability) 0x7F;
                }

                SendAbility(world, (byte)ability, false);
            }
            else
            {
                SendAbility(world, 0, false);
            }

            ability ^= (Ability) 0x80;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `UseSecondaryAbility`.

Risultato del comando esterno: Integer 1 - il client ha chiamato l'attuale abilità primary/secondary; 0 - nessun personaggio, ID sconosciuto o l'abilità non corrisponde all'arma attuale.


## Esempi

### Risolvi il nome dell'abilità

```vb
# Risolvi il nome dell'abilità
#
# Cambia l'abilità selezionata dell'arma corrente tramite UseAbility: richiamare nuovamente
# un'abilità già selezionata rimuove la selezione.
#
# Integer 1 - il client ha chiamato l'attuale abilità primary/secondary; 0 - nessun personaggio,
# ID sconosciuto o l'abilità non corrisponde all'arma attuale.

SUB Main()
    # La disponibilità nel catalogo è separata dall'abbinamento delle armi.

    # La disponibilità nel catalogo è separata dall'abbinamento delle armi.
    VAR id = UO.GetAbilityID('Armor Ignore')
    IF id > 0 THEN
        VAR accepted = UO.CastAbility(id)
        UO.Print(STR(accepted))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La disponibilità nel catalogo è separata dall'abbinamento delle armi.

### Chiama per nome

```vb
# Chiama per nome
#
# Cambia l'abilità selezionata dell'arma corrente tramite UseAbility: richiamare nuovamente
# un'abilità già selezionata rimuove la selezione.
#
# Integer 1 - il client ha chiamato l'attuale abilità primary/secondary; 0 - nessun personaggio,
# ID sconosciuto o l'abilità non corrisponde all'arma attuale.

SUB Main()
    # Il nome si risolve in ID e viene confrontato con l'arma corrente.

    # Il nome si risolve in ID e viene confrontato con l'arma corrente.
    VAR accepted = UO.CastAbility('Armor Ignore')
    UO.Print(STR(accepted))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nome si risolve in ID e viene confrontato con l'arma corrente.

### ID non valido

```vb
# ID non valido
#
# Cambia l'abilità selezionata dell'arma corrente tramite UseAbility: richiamare nuovamente
# un'abilità già selezionata rimuove la selezione.
#
# Integer 1 - il client ha chiamato l'attuale abilità primary/secondary; 0 - nessun personaggio,
# ID sconosciuto o l'abilità non corrisponde all'arma attuale.

SUB Main()
    # Zero è esterno alla directory e restituisce 0 senza attivazione.

    # Zero è esterno alla directory e restituisce 0 senza attivazione.
    VAR accepted = UO.CastAbility(0)
    UO.Print(STR(accepted))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Zero è esterno alla directory e restituisce 0 senza attivazione.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-CastAbility) · [en](API-UO-CastAbility-en) · [uk](API-UO-CastAbility-uk) · [de](API-UO-CastAbility-de) · [fr](API-UO-CastAbility-fr) · [it](API-UO-CastAbility-it) · [es](API-UO-CastAbility-es) · [zh-tw](API-UO-CastAbility-zh-tw) · [ja](API-UO-CastAbility-ja) · [ko](API-UO-CastAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
