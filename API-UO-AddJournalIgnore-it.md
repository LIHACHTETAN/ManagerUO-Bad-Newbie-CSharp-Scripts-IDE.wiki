# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.

## Sintassi esatta

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Parametri

- `Str` — un frammento di testo non vuoto da cercare all'interno del testo della voce di registro.

## Restituisce

`Unit`. Il comando non restituisce il numero di corrispondenze.

## Comportamento

- Il testo è tagliato ai bordi; non viene aggiunta alcuna riga vuota. Quando si controlla un record, la ricerca di una sottostringa viene eseguita senza distinzione tra maiuscole e minuscole. La voce corrispondente è nascosta localmente nel registro del client; il server non riceve il filtro. `UO.ClearJournalIgnore()` cancella tutti i filtri di testo aggiunti. Le voci già visualizzate non vengono ripristinate una volta cancellate.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO. In questa fase vengono chiamati `AddJournalIgnore`. Il testo è tagliato ai bordi; non viene aggiunta alcuna riga vuota. Quando si controlla un record, la ricerca di una sottostringa viene eseguita senza distinzione tra maiuscole e minuscole. La voce corrispondente è nascosta localmente nel registro del client; il server non riceve il filtro. `UO.ClearJournalIgnore()` cancella tutti i filtri di testo aggiunti. Le voci già visualizzate non vengono ripristinate una volta cancellate.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

Il metodo `AddJournalIgnore` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

Il metodo `AddYokoIgnoredText` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; funzione `AddYokoIgnoredText`.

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

Risultato del comando esterno: `Unit`. Il comando non restituisce il numero di corrispondenze.


## Esempi

### Nascondi i nuovi post contenenti questa frase.

```vb
# Nascondi i nuovi post contenenti questa frase.
#
# Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.
#
# `Unit`. Il comando non restituisce il numero di corrispondenze.

SUB Main()
    # Nascondi i nuovi post contenenti questa frase.

    # Nascondi i nuovi post contenenti questa frase.
    UO.AddJournalIgnore('You see')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nascondi i nuovi post contenenti questa frase.

### Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.

```vb
# Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.
#
# Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.
#
# `Unit`. Il comando non restituisce il numero di corrispondenze.

SUB Main()
    # Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.

    # Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.

### Più chiamate aggiungono filtri di testo indipendenti.

```vb
# Più chiamate aggiungono filtri di testo indipendenti.
#
# Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.
#
# `Unit`. Il comando non restituisce il numero di corrispondenze.

SUB Main()
    # Più chiamate aggiungono filtri di testo indipendenti.

    # Più chiamate aggiungono filtri di testo indipendenti.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Più chiamate aggiungono filtri di testo indipendenti.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
