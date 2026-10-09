# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge le stringhe di elementi del modello di menu contestuale corrente.

## Sintassi esatta

```text
UO.GetContextMenu() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array righe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array vuoto.

## Comportamento

- Non invia RequestContextMenu e non attende una risposta dal server. Per ottenere un nuovo menu, richiederlo prima separatamente e attendere la visualizzazione del modello. ClearContextMenu elimina il modello dopo la lettura.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge le stringhe di elementi del modello di menu contestuale corrente. In questa fase vengono chiamati `GetContextMenu`. Non invia RequestContextMenu e non attende una risposta dal server. Per ottenere un nuovo menu, richiederlo prima separatamente e attendere la visualizzazione del modello. ClearContextMenu elimina il modello dopo la lettura.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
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

#### 4. GetContextMenu

Il metodo `GetContextMenu` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetContextMenu`.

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

Risultato del comando esterno: Array righe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array vuoto.


## Esempi

### Leggi il menu corrente

```vb
# Leggi il menu corrente
#
# Legge le stringhe di elementi del modello di menu contestuale corrente.
#
# Array righe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array
# vuoto.

SUB Main()
    # Viene letto il modello esistente.

    # Viene letto il modello esistente.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene letto il modello esistente.

### Richiedi e leggi più tardi

```vb
# Richiedi e leggi più tardi
#
# Legge le stringhe di elementi del modello di menu contestuale corrente.
#
# Array righe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array
# vuoto.

SUB Main()
    # 500 ms - esempio di pausa, non garantisce una risposta del server; un array vuoto è
    # accettabile.

    # 500 ms - esempio di pausa, non garantisce una risposta del server; un array vuoto è accettabile.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 500 ms - esempio di pausa, non garantisce una risposta del server; un array vuoto è accettabile.

### Foto prima della pulizia

```vb
# Foto prima della pulizia
#
# Legge le stringhe di elementi del modello di menu contestuale corrente.
#
# Array righe da ServerMenus.Context.GetYokoItems(); se non è presente alcun modello, un array
# vuoto.

SUB Main()
    # L'array salvato non scompare dopo aver cancellato il modello di menu.

    # L'array salvato non scompare dopo aver cancellato il modello di menu.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'array salvato non scompare dopo aver cancellato il modello di menu.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
