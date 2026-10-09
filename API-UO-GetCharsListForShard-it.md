# UO.GetCharsListForShard

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce i nomi dei caratteri dell'attuale shard noto al client.

## Sintassi esatta

```text
UO.GetCharsListForShard() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Linee Array. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.

## Comportamento

- La sessione del manager legge SessionControl.Characters. standalone utilizza prima LastCharacterManager per account/server; se la lista è vuota, legge LoginScene.Characters senza nomi vuoti; quindi l'attuale Player.Name viene utilizzato come unico elemento.
- Questi sono nomi famosi a livello locale; il comando non richiede un elenco completo dal server e non garantisce l'aggiornamento della cache.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce i nomi dei caratteri dell'attuale shard noto al client. In questa fase vengono chiamati `GetCharactersForCurrentShard`. La sessione del manager legge SessionControl.Characters. standalone utilizza prima LastCharacterManager per account/server; se la lista è vuota, legge LoginScene.Characters senza nomi vuoti; quindi l'attuale Player.Name viene utilizzato come unico elemento. Questi sono nomi famosi a livello locale; il comando non richiede un elenco completo dal server e non garantisce l'aggiornamento della cache.

```csharp
case "getcharslistforshard": return StringArray(bridge.GetCharactersForCurrentShard());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. StringArray

Il metodo `StringArray` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `StringArray`.

#### 3. StringArray

Il metodo `StringArray` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `StringArray`.

#### 4. GetCharactersForCurrentShard

Il metodo `GetCharactersForCurrentShard` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `ResolveProfileServerName`.

```csharp
public string[] GetCharactersForCurrentShard() => Invoke(() =>
        {
            if (_world.SessionControl is { } session)
                return session.Characters;
            string account = !string.IsNullOrEmpty(LoginScene.Account)
                ? LoginScene.Account
                : Settings.GlobalSettings.Username;
            string server = _world.ResolveProfileServerName();
            string[] known = LastCharacterManager.GetKnownCharacters(account, server);
            if (known.Length != 0)
                return known;

            LoginScene loginScene = Client.Game?.GetScene<LoginScene>();
            if (loginScene?.Characters != null)
            {
                string[] current = loginScene.Characters
                    .Where(name => !string.IsNullOrWhiteSpace(name))
                    .ToArray();
                if (current.Length != 0)
                    return current;
            }

            string currentName = _world.Player?.Name ?? string.Empty;
            return string.IsNullOrWhiteSpace(currentName)
                ? Array.Empty<string>()
                : new[] { currentName };
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetCharactersForCurrentShard`.

Risultato del comando esterno: righe Array. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.


## Esempi

### Stampa i nomi

```vb
# Stampa i nomi
#
# Restituisce i nomi dei caratteri dell'attuale shard noto al client.
#
# Linee Array. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.

SUB Main()
    # Il ciclo opera su un array effettivo di nomi noti.

    # Il ciclo opera su un array effettivo di nomi noti.
    VAR names = UO.GetCharsListForShard()
    FOR i = 0 TO GetArrayLength(names)-1
        UO.Print(names[i])
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il ciclo opera su un array effettivo di nomi noti.

### Primo nome conosciuto

```vb
# Primo nome conosciuto
#
# Restituisce i nomi dei caratteri dell'attuale shard noto al client.
#
# Linee Array. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.

SUB Main()
    # L'indice 0 viene utilizzato solo per un array non vuoto.

    # L'indice 0 viene utilizzato solo per un array non vuoto.
    VAR names = UO.GetCharsListForShard()
    IF GetArrayLength(names) > 0 THEN
        UO.Print(names[0])
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'indice 0 viene utilizzato solo per un array non vuoto.

### Numero di nomi

```vb
# Numero di nomi
#
# Restituisce i nomi dei caratteri dell'attuale shard noto al client.
#
# Linee Array. Non ci sono nomi conosciuti e il carattere corrente è un array vuoto.

SUB Main()
    # La dimensione dell'elenco non indica il numero di slot account sul server.

    # La dimensione dell'elenco non indica il numero di slot account sul server.
    VAR names = UO.GetCharsListForShard()
    UO.Print(STR(GetArrayLength(names)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La dimensione dell'elenco non indica il numero di slot account sul server.

---

[ru](API-UO-GetCharsListForShard) · [en](API-UO-GetCharsListForShard-en) · [uk](API-UO-GetCharsListForShard-uk) · [de](API-UO-GetCharsListForShard-de) · [fr](API-UO-GetCharsListForShard-fr) · [it](API-UO-GetCharsListForShard-it) · [es](API-UO-GetCharsListForShard-es) · [zh-tw](API-UO-GetCharsListForShard-zh-tw) · [ja](API-UO-GetCharsListForShard-ja) · [ko](API-UO-GetCharsListForShard-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
