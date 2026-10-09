# UO.GetBuffBarInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce un'istantanea buff icons del carattere corrente.

## Sintassi esatta

```text
UO.GetBuffBarInfo() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array righe di formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 per Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

## Comportamento

- I dati vengono prelevati da Player.BuffIcons.Values, senza richiesta al server. Il valore remainingMilliseconds si riferisce al timer del client e potrebbe non essere aggiornato; -1 indica un timer indefinito, non un errore. Text può contenere | caratteri, quindi non è previsto che contenga esattamente quattro parole prime.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce un'istantanea buff icons del carattere corrente. In questa fase vengono chiamati `GetBuffBarInfo`. I dati vengono prelevati da Player.BuffIcons.Values, senza richiesta al server. Il valore remainingMilliseconds si riferisce al timer del client e potrebbe non essere aggiornato; -1 indica un timer indefinito, non un errore. Text può contenere | caratteri, quindi non è previsto che contenga esattamente quattro parole prime.

```csharp
case "getbuffbarinfo": return StringArray(bridge.GetBuffBarInfo());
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

#### 4. GetBuffBarInfo

Il metodo `GetBuffBarInfo` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetBuffBarInfo() => Invoke(() => _world.Player?.BuffIcons.Values
            .Select(buff => string.Join("|",
                (int)buff.Type,
                buff.Graphic,
                buff.Timer == uint.MaxValue ? -1 : Math.Max(0L, buff.Timer - Time.Ticks),
                buff.Text ?? string.Empty))
            .ToArray() ?? Array.Empty<string>());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetBuffBarInfo`.

Risultato del comando esterno: Array righe di formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 per Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.


## Esempi

### Visualizza l'istantanea buff bar

```vb
# Visualizza l'istantanea buff bar
#
# Restituisce un'istantanea buff icons del carattere corrente.
#
# Array righe di formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 per
# Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

SUB Main()
    # Ogni riga contiene type, graphic, il resto del timer e testo.

    # Ogni riga contiene type, graphic, il resto del timer e testo.
    VAR buffs = UO.GetBuffBarInfo()
    FOR i = 0 TO GetArrayLength(buffs)-1
        UO.Print(buffs[i])
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni riga contiene type, graphic, il resto del timer e testo.

### Numero di buffs conosciuti

```vb
# Numero di buffs conosciuti
#
# Restituisce un'istantanea buff icons del carattere corrente.
#
# Array righe di formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 per
# Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

SUB Main()
    # La dimensione riflette le icone del client corrente.

    # La dimensione riflette le icone del client corrente.
    VAR buffs = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(buffs)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La dimensione riflette le icone del client corrente.

### Nuovo scatto dopo una pausa

```vb
# Nuovo scatto dopo una pausa
#
# Restituisce un'istantanea buff icons del carattere corrente.
#
# Array righe di formato type|graphic|remainingMilliseconds|text. remainingMilliseconds=-1 per
# Timer=uint.MaxValue; altrimenti max(0,Timer-Time.Ticks). Nessun carattere/icona: array vuoto.

SUB Main()
    # La nuova chiamata rilegge il set corrente; il vecchio array rimane un'istantanea.

    # La nuova chiamata rilegge il set corrente; il vecchio array rimane un'istantanea.
    VAR before = UO.GetBuffBarInfo()
    WAIT(1000)
    VAR after = UO.GetBuffBarInfo()
    UO.Print(STR(GetArrayLength(before))+' '+STR(GetArrayLength(after)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La nuova chiamata rilegge il set corrente; il vecchio array rimane un'istantanea.

---

[ru](API-UO-GetBuffBarInfo) · [en](API-UO-GetBuffBarInfo-en) · [uk](API-UO-GetBuffBarInfo-uk) · [de](API-UO-GetBuffBarInfo-de) · [fr](API-UO-GetBuffBarInfo-fr) · [it](API-UO-GetBuffBarInfo-it) · [es](API-UO-GetBuffBarInfo-es) · [zh-tw](API-UO-GetBuffBarInfo-zh-tw) · [ja](API-UO-GetBuffBarInfo-ja) · [ko](API-UO-GetBuffBarInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
