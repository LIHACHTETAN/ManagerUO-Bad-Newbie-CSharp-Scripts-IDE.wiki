# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove tutti i filtri di testo JournalManager.

## Sintassi esatta

```text
UO.ClearJournalIgnore() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- La rimozione dei filtri non elimina la cronologia né annulla i filtri dei nomi AddChatUserIgnore.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove tutti i filtri di testo JournalManager. In questa fase vengono chiamati `ClearJournalIgnore`. La rimozione dei filtri non elimina la cronologia né annulla i filtri dei nomi AddChatUserIgnore.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

Il metodo `ClearJournalIgnore` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

Il metodo `ClearYokoIgnoredText` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; funzione `ClearYokoIgnoredText`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Rimuove tutti i filtri di testo JournalManager.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuove tutti i filtri di testo JournalManager.

    # Rimuove tutti i filtri di testo JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuove tutti i filtri di testo JournalManager.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Rimuove tutti i filtri di testo JournalManager.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Consentire la visualizzazione successiva del testo You see.

    # Consentire la visualizzazione successiva del testo You see.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Consentire la visualizzazione successiva del testo You see.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Rimuove tutti i filtri di testo JournalManager.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
