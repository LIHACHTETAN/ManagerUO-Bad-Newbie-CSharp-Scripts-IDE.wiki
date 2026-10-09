# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.

## Sintassi esatta

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Parametri

- `UserName` — registrare il nome del mittente. Un valore vuoto o contenente spazi viene ignorato; gli spazi sul bordo vengono rimossi.

## Restituisce

`Unit`. Il comando non restituisce un'aggiunta riuscita.

## Comportamento

- Il confronto dei nomi del mittente non fa distinzione tra maiuscole e minuscole. I messaggi provenienti da un nome corrispondente vengono nascosti da un filtro di registro locale; Questo non blocca un giocatore sul server. `UO.ClearChatUserIgnore()` cancella l'intero elenco locale di nomi. La cancellazione del filtro non ripristina i record che sono già stati esclusi dalla visualizzazione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server. In questa fase vengono chiamati `AddChatUserIgnore`. Il confronto dei nomi del mittente non fa distinzione tra maiuscole e minuscole. I messaggi provenienti da un nome corrispondente vengono nascosti da un filtro di registro locale; Questo non blocca un giocatore sul server. `UO.ClearChatUserIgnore()` cancella l'intero elenco locale di nomi. La cancellazione del filtro non ripristina i record che sono già stati esclusi dalla visualizzazione.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

Il metodo `AddChatUserIgnore` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

Il metodo `AddYokoIgnoredUser` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; funzione `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

Il metodo `ShouldDisplay` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; funzione `ShouldDisplay`.

Risultato del comando esterno: `Unit`. Il comando non restituisce un'aggiunta riuscita.


## Esempi

### Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.

```vb
# Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.
#
# Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il
# filtro opera su questo client e non invia una richiesta al server.
#
# `Unit`. Il comando non restituisce un'aggiunta riuscita.

SUB Main()
    # Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.

    # Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.

### Passa il nome tramite una variabile stringa.

```vb
# Passa il nome tramite una variabile stringa.
#
# Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il
# filtro opera su questo client e non invia una richiesta al server.
#
# `Unit`. Il comando non restituisce un'aggiunta riuscita.

SUB Main()
    # Passa il nome tramite una variabile stringa.

    # Passa il nome tramite una variabile stringa.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Passa il nome tramite una variabile stringa.

### Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.

```vb
# Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.
#
# Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il
# filtro opera su questo client e non invia una richiesta al server.
#
# `Unit`. Il comando non restituisce un'aggiunta riuscita.

SUB Main()
    # Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.

    # Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
