# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole JournalManager.

## Sintassi esatta

```text
UO.ClearChatUserIgnore() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- La rimozione dei filtri non elimina le voci della cronologia né annulla i filtri di testo AddJournalIgnore.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole JournalManager. In questa fase vengono chiamati `ClearChatUserIgnore`. La rimozione dei filtri non elimina le voci della cronologia né annulla i filtri di testo AddJournalIgnore.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

Il metodo `ClearChatUserIgnore` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

Il metodo `ClearYokoIgnoredUsers` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; funzione `ClearYokoIgnoredUsers`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole
# JournalManager.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole
    # JournalManager.

    # Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole JournalManager.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole
# JournalManager.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Consenti la visualizzazione successiva dei messaggi per conto di Vendor.

    # Consenti la visualizzazione successiva dei messaggi per conto di Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Consenti la visualizzazione successiva dei messaggi per conto di Vendor.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Rimuove tutti i filtri dei nomi mittente senza distinzione tra maiuscole e minuscole
# JournalManager.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
