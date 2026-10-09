# UO.GetLastMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge le voci del menu del vecchio server già aperto.

## Sintassi esatta

```text
UO.GetLastMenuItems() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Linee Array. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto risulta in un array vuoto.

## Comportamento

- Viene selezionato l'ultimo menu della foto ServerMenus. Il comando non apre il menu, non inserisce hook e non seleziona la voce. Questo non è un menu contestuale e non un normale server gump.
- L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge le voci del menu del vecchio server già aperto. In questa fase vengono chiamati `GetLastMenuItems`. Viene selezionato l'ultimo menu dell'istantanea ServerMenus. Il comando non apre il menu, non inserisce hook e non seleziona la voce. Questo non è un menu contestuale e non un normale server gump. L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

```csharp
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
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

#### 4. GetLastMenuItems

Il metodo `GetLastMenuItems` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLastMenuItems`.

#### 5. GetYokoItems

Il metodo `GetYokoItems` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `GetYokoItems`.

#### 6. GetYokoItems

Il metodo `GetYokoItems` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `GetYokoItems`.

Risultato del comando esterno: righe Array. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto risulta in un array vuoto.


## Esempi

### Visualizza tutti gli elementi

```vb
# Visualizza tutti gli elementi
#
# Legge le voci del menu del vecchio server già aperto.
#
# Linee Array. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto
# risulta in un array vuoto.

SUB Main()
    # Un array vuoto è sicuro per il ciclo.

    # Un array vuoto è sicuro per il ciclo.
    VAR items = UO.GetLastMenuItems()
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un array vuoto è sicuro per il ciclo.

### Primo punto

```vb
# Primo punto
#
# Legge le voci del menu del vecchio server già aperto.
#
# Linee Array. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto
# risulta in un array vuoto.

SUB Main()
    # L'indice 0 viene letto solo dopo aver controllato la dimensione.

    # L'indice 0 viene letto solo dopo aver controllato la dimensione.
    VAR items = UO.GetLastMenuItems()
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'indice 0 viene letto solo dopo aver controllato la dimensione.

### Salva l'istantanea prima della chiusura

```vb
# Salva l'istantanea prima della chiusura
#
# Legge le voci del menu del vecchio server già aperto.
#
# Linee Array. Nome articolo/righe descrittive GetYokoItems. La mancanza di un menu adatto
# risulta in un array vuoto.

SUB Main()
    # L'array rimane disponibile dopo aver annullato il menu del server.

    # L'array rimane disponibile dopo aver annullato il menu del server.
    VAR items = UO.GetLastMenuItems()
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'array rimane disponibile dopo aver annullato il menu del server.

---

[ru](API-UO-GetLastMenuItems) · [en](API-UO-GetLastMenuItems-en) · [uk](API-UO-GetLastMenuItems-uk) · [de](API-UO-GetLastMenuItems-de) · [fr](API-UO-GetLastMenuItems-fr) · [it](API-UO-GetLastMenuItems-it) · [es](API-UO-GetLastMenuItems-es) · [zh-tw](API-UO-GetLastMenuItems-zh-tw) · [ja](API-UO-GetLastMenuItems-ja) · [ko](API-UO-GetLastMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
