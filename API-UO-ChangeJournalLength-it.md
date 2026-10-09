# UO.ChangeJournalLength

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica il limite della cronologia del registro client che viene conservato.

## Sintassi esatta

```text
UO.ChangeJournalLength(newLength:Any) -> Unit
```

## Parametri

- `newLength` — Numero di record da convertire in Integer. Limiti Runtime dal basso a 1; Limiti JournalManager dall'alto Constants.MAX_JOURNAL_HISTORY_COUNT.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Salva state.JournalLength, quindi chiama SetJournalLength. JournalManager riduce la cronologia esistente eliminando le voci più vecchie fino al nuovo limite. Le voci filtrate e la visualizzazione del registro sono meccanismi separati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Modifica il limite della cronologia del registro client che viene conservato. In questa fase vengono chiamati `SetJournalLength`. Lo stato di `JournalLength` viene letto o modificato. Salva state.JournalLength, quindi chiama SetJournalLength. JournalManager riduce la cronologia esistente eliminando le voci più vecchie fino al nuovo limite. Le voci filtrate e la visualizzazione del registro sono meccanismi separati.

```csharp
case "changejournallength": state.JournalLength = Math.Max(1, Arg(0, 100)); bridge.SetJournalLength(state.JournalLength); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SetJournalLength

Il metodo `SetJournalLength` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `SetJournalLength`.

```csharp
public void SetJournalLength(int length) => Invoke(() => _manager.SetJournalLength(length));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetJournalLength`.

#### 3. SetYokoHistoryLimit

Il metodo `SetYokoHistoryLimit` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static void SetYokoHistoryLimit(int length)
        {
            _yokoHistoryLimit = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            while (Entries.Count > _yokoHistoryLimit)
                Entries.RemoveFromFront();
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; funzione `SetYokoHistoryLimit`.

#### 4. SetJournalLength

Il metodo `SetJournalLength` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal void SetJournalLength(int length)
        {
            _journalLength = Math.Clamp(length, 1, Constants.MAX_JOURNAL_HISTORY_COUNT);
            JournalManager.SetYokoHistoryLimit(_journalLength);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `SetJournalLength`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Cronologia sui record 100

```vb
# Cronologia sui record 100
#
# Modifica il limite della cronologia del registro client che viene conservato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il nuovo limite limita il numero di record salvati.

    # Il nuovo limite limita il numero di record salvati.
    UO.ChangeJournalLength(100)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nuovo limite limita il numero di record salvati.

### Storia minima

```vb
# Storia minima
#
# Modifica il limite della cronologia del registro client che viene conservato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Quando il limite viene ridotto, le vecchie voci vengono cancellate.

    # Quando il limite viene ridotto, le vecchie voci vengono cancellate.
    UO.ChangeJournalLength(1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Quando il limite viene ridotto, le vecchie voci vengono cancellate.

### Ingresso zero

```vb
# Ingresso zero
#
# Modifica il limite della cronologia del registro client che viene conservato.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Lo zero viene normalizzato su 1 anziché cancellare il registro.

    # Lo zero viene normalizzato su 1 anziché cancellare il registro.
    UO.ChangeJournalLength(0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo zero viene normalizzato su 1 anziché cancellare il registro.

---

[ru](API-UO-ChangeJournalLength) · [en](API-UO-ChangeJournalLength-en) · [uk](API-UO-ChangeJournalLength-uk) · [de](API-UO-ChangeJournalLength-de) · [fr](API-UO-ChangeJournalLength-fr) · [it](API-UO-ChangeJournalLength-it) · [es](API-UO-ChangeJournalLength-es) · [zh-tw](API-UO-ChangeJournalLength-zh-tw) · [ja](API-UO-ChangeJournalLength-ja) · [ko](API-UO-ChangeJournalLength-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
