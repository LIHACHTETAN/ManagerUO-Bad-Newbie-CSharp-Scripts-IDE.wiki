# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella la finestra di testo, aggiunge una riga e la mostra.

## Sintassi esatta

```text
UO.FillNewWindow(S:Any) -> Unit
```

## Parametri

- `S` — Testo stringa; il valore viene convertito in String.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Prima di TextPrint, viene eseguito TextClear; le righe precedentemente accumulate vengono eliminate.
- TextPrint aggiunge una riga e mostra lo stesso YokoTextWindowGump; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non il server gump e non lo UO.GetInfo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Cancella la finestra di testo, aggiunge una riga e la mostra. In questa fase vengono chiamati `TextClear`, `TextPrint`, `TextOpen`. Prima di TextPrint, viene eseguito TextClear; le righe precedentemente accumulate vengono eliminate. TextPrint aggiunge una linea e mostra lo stesso YokoTextWindowGump; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non il server gump e non lo UO.GetInfo.

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. TextClear

Il metodo `TextClear` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextClear`.

#### 3. TextPrint

Il metodo `TextPrint` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextPrint`.

#### 4. TextOpen

Il metodo `TextOpen` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TextOpen`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Mostra riga

```vb
# Mostra riga
#
# Cancella la finestra di testo, aggiunge una riga e la mostra.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il testo viene inviato alla finestra di testo del client.

    # Il testo viene inviato alla finestra di testo del client.
    UO.FillNewWindow('Status ready')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il testo viene inviato alla finestra di testo del client.

### Testo da variabile

```vb
# Testo da variabile
#
# Cancella la finestra di testo, aggiunge una riga e la mostra.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La linea è formata dalla corrente locale HP.

    # La linea è formata dalla corrente locale HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La linea è formata dalla corrente locale HP.

### Due righe consecutive

```vb
# Due righe consecutive
#
# Cancella la finestra di testo, aggiunge una riga e la mostra.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il secondo comando sostituisce il contenuto: rimane second.

    # Il secondo comando sostituisce il contenuto: rimane second.
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il secondo comando sostituisce il contenuto: rimane second.

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
