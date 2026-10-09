# UO.GetActiveAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il nome dell'abilità di combattimento attivata del tuo personaggio.

## Sintassi esatta

```text
UO.GetActiveAbility() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

String è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se nessuna abilità è attivata o manca un personaggio. Questa non è Integer 0, né abilità ID, né la conferma di un colpo andato a segno.

## Comportamento

- Vengono letti i flag PrimaryAbility/SecondaryAbility del carattere corrente. Se entrambi sono attivi, viene scelta l'abilità primaria. Il contrassegno dell'attività viene rimosso dal numero prima che il nome venga cercato.
- I dati vengono letti localmente; getter stesso non attiva l'abilità e non consuma mana. Dopo l'attacco, il server può rimuovere l'attivazione.
- Directory principale: 

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il nome dell'abilità di combattimento attivata del tuo personaggio. In questa fase vengono chiamati `GetActiveAbility`. Vengono letti i flag PrimaryAbility/SecondaryAbility del carattere corrente. Se entrambi sono attivi, viene scelta l'abilità primaria. Il contrassegno dell'attività viene rimosso dal numero prima che il nome venga cercato. I dati vengono letti localmente; getter stesso non attiva l'abilità e non consuma mana. Dopo l'attacco, il server può rimuovere l'attivazione. Directory principale: 

```csharp
case "getactiveability": return new InjectionValue(bridge.GetActiveAbility());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetActiveAbility

Il metodo `GetActiveAbility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetActiveAbility() => Invoke(() =>
        {
            if (_world.Player == null) return "0";
            Ability ability = ((byte)_world.Player.PrimaryAbility & 0x80) != 0
                ? _world.Player.PrimaryAbility
                : ((byte)_world.Player.SecondaryAbility & 0x80) != 0 ? _world.Player.SecondaryAbility : Ability.Invalid;
            int index = ((byte)ability & 0x7F) - 1;
            return index >= 0 && index < AbilityData.Abilities.Length ? AbilityData.Abilities[index].Name : "0";
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetActiveAbility`.

Riepilogo dei comandi esterni: String è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se nessuna abilità è attivata o manca un personaggio. Questa non è Integer 0, né abilità ID, né la conferma di un colpo andato a segno.


## Esempi

### Mostra abilità attiva

```vb
# Mostra abilità attiva
#
# Legge il nome dell'abilità di combattimento attivata del tuo personaggio.
#
# String è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se
# nessuna abilità è attivata o manca un personaggio. Questa non è Integer 0, né abilità ID, né
# la conferma di un colpo andato a segno.

SUB Main()
    # Non ci sono argomenti; viene letto il carattere del client corrente.
    # Se non c'è attivazione viene stampata la stringa 0.

    # Non ci sono argomenti; viene letto il carattere del client corrente.
    VAR name = UO.GetActiveAbility()
    UO.Print(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; viene letto il carattere del client corrente.
- Se non c'è attivazione viene stampata la stringa 0.

### Attiva un'abilità primaria solo quando non ce n'è una attiva

```vb
# Attiva un'abilità primaria solo quando non ce n'è una attiva
#
# Legge il nome dell'abilità di combattimento attivata del tuo personaggio.
#
# String è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se
# nessuna abilità è attivata o manca un personaggio. Questa non è Integer 0, né abilità ID, né
# la conferma di un colpo andato a segno.

SUB Main()
    # Il confronto viene effettuato con la stringa 0. UsePrimaryAbility viene chiamato
    # separatamente.
    # Questa è una richiesta di attivazione, non la prova di un attacco riuscito. La disponibilità
    # dipende dalle armi e dalle regole del server.

    # Il confronto viene effettuato con la stringa 0. UsePrimaryAbility viene chiamato separatamente.
    IF UO.GetActiveAbility() = '0' THEN
        UO.UsePrimaryAbility()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il confronto viene effettuato con la stringa 0. UsePrimaryAbility viene chiamato separatamente.
- Questa è una richiesta di attivazione, non la prova di un attacco riuscito. La disponibilità dipende dalle armi e dalle regole del server.

### Converti il nome nell'abilità ID

```vb
# Converti il nome nell'abilità ID
#
# Legge il nome dell'abilità di combattimento attivata del tuo personaggio.
#
# String è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se
# nessuna abilità è attivata o manca un personaggio. Questa non è Integer 0, né abilità ID, né
# la conferma di un colpo andato a segno.

SUB Main()
    # GetAbilityID riceve il nome restituito da getter.
    # L'abilità ID non è un'arma o un personaggio serial. Innanzitutto è esclusa l’assenza di
    # un’abilità attiva.

    # GetAbilityID riceve il nome restituito da getter.
    VAR name = UO.GetActiveAbility()
    IF name <> '0' THEN
        VAR id = UO.GetAbilityID(name)
        UO.Print('Ability ID: ' + STR(id))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetAbilityID riceve il nome restituito da getter.
- L'abilità ID non è un'arma o un personaggio serial. Innanzitutto è esclusa l’assenza di un’abilità attiva.

---

[ru](API-UO-GetActiveAbility) · [en](API-UO-GetActiveAbility-en) · [uk](API-UO-GetActiveAbility-uk) · [de](API-UO-GetActiveAbility-de) · [fr](API-UO-GetActiveAbility-fr) · [it](API-UO-GetActiveAbility-it) · [es](API-UO-GetActiveAbility-es) · [zh-tw](API-UO-GetActiveAbility-zh-tw) · [ja](API-UO-GetActiveAbility-ja) · [ko](API-UO-GetActiveAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
