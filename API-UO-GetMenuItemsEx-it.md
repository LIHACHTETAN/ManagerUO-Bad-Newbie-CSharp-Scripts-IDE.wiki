# UO.GetMenuItemsEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge le voci del menu del vecchio server già aperto.

## Sintassi esatta

```text
UO.GetMenuItemsEx(Caption:Any) -> Any
```

## Parametri

- `Caption` — Sottostringa del titolo del menu del vecchio server; cerca OrdinalIgnoreCase. Una riga vuota corrisponde a qualsiasi intestazione.

## Restituisce

Linee Array. Le linee graphicHex|hueHex|index|name, ad esempio 0x0001|0x0000|1|choice. La mancanza di un menu adatto risulta in un array vuoto.

## Comportamento

- Viene selezionato l'ultimo menu non Disposed con una sottostringa del titolo corrispondente. Il comando non apre il menu, non inserisce hook e non seleziona la voce. Questo non è un menu contestuale e non un normale server gump.
- L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge le voci del menu del vecchio server già aperto. In questa fase vengono chiamati `GetMenuItems`. Viene selezionato l'ultimo menu non Disposed con una sottostringa del titolo corrispondente. Il comando non apre il menu, non inserisce hook e non seleziona la voce. Questo non è un menu contestuale e non un normale server gump. L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

```csharp
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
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

#### 4. GetMenuItems

Il metodo `GetMenuItems` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMenuItems`.

#### 5. GetYokoItemsEx

Il metodo `GetYokoItemsEx` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal string[] GetYokoItemsEx() => Items.Select(i => $"0x{i.Graphic:X4}|0x{i.Hue:X4}|{i.Index}|{i.Name}").ToArray();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `GetYokoItemsEx`.

Risultato del comando esterno: righe Array. Le linee graphicHex|hueHex|index|name, ad esempio 0x0001|0x0000|1|choice. La mancanza di un menu adatto risulta in un array vuoto.


## Esempi

### Visualizza tutti gli elementi

```vb
# Visualizza tutti gli elementi
#
# Legge le voci del menu del vecchio server già aperto.
#
# Linee Array. Le linee graphicHex|hueHex|index|name, ad esempio 0x0001|0x0000|1|choice. La
# mancanza di un menu adatto risulta in un array vuoto.

SUB Main()
    # Un array vuoto è sicuro per il ciclo.

    # Un array vuoto è sicuro per il ciclo.
    VAR items = UO.GetMenuItemsEx('')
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
# Linee Array. Le linee graphicHex|hueHex|index|name, ad esempio 0x0001|0x0000|1|choice. La
# mancanza di un menu adatto risulta in un array vuoto.

SUB Main()
    # L'indice 0 viene letto solo dopo aver controllato la dimensione.

    # L'indice 0 viene letto solo dopo aver controllato la dimensione.
    VAR items = UO.GetMenuItemsEx('')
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
# Linee Array. Le linee graphicHex|hueHex|index|name, ad esempio 0x0001|0x0000|1|choice. La
# mancanza di un menu adatto risulta in un array vuoto.

SUB Main()
    # L'array rimane disponibile dopo aver annullato il menu del server.

    # L'array rimane disponibile dopo aver annullato il menu del server.
    VAR items = UO.GetMenuItemsEx('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'array rimane disponibile dopo aver annullato il menu del server.

---

[ru](API-UO-GetMenuItemsEx) · [en](API-UO-GetMenuItemsEx-en) · [uk](API-UO-GetMenuItemsEx-uk) · [de](API-UO-GetMenuItemsEx-de) · [fr](API-UO-GetMenuItemsEx-fr) · [it](API-UO-GetMenuItemsEx-it) · [es](API-UO-GetMenuItemsEx-es) · [zh-tw](API-UO-GetMenuItemsEx-zh-tw) · [ja](API-UO-GetMenuItemsEx-ja) · [ko](API-UO-GetMenuItemsEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
