# UO.FillInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge una riga a una finestra di testo e la visualizza.

## Sintassi esatta

```text
UO.FillInfoWindow(S:Any) -> Unit
```

## Parametri

- `S` — Testo stringa; il valore viene convertito in String.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Le righe precedentemente accumulate vengono conservate fino al limite di MaxTextWindowLines.
- TextPrint aggiunge una riga e mostra lo stesso YokoTextWindowGump; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non il server gump e non lo UO.GetInfo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Aggiunge una riga a una finestra di testo e la visualizza. In questa fase vengono chiamati `TextPrint`, `TextOpen`. Le righe precedentemente accumulate vengono conservate fino al limite di MaxTextWindowLines. TextPrint aggiunge una linea e mostra lo stesso YokoTextWindowGump; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non il server gump e non lo UO.GetInfo.

```csharp
case "fillinfowindow":
                    bridge.TextPrint(Text(0));
                    bridge.TextOpen();
                    return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. TextPrint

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

#### 3. TextOpen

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
# Aggiunge una riga a una finestra di testo e la visualizza.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il testo viene inviato alla finestra di testo del client.

    # Il testo viene inviato alla finestra di testo del client.
    UO.FillInfoWindow('Status ready')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il testo viene inviato alla finestra di testo del client.

### Testo da variabile

```vb
# Testo da variabile
#
# Aggiunge una riga a una finestra di testo e la visualizza.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La linea è formata dalla corrente locale HP.

    # La linea è formata dalla corrente locale HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillInfoWindow(status)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La linea è formata dalla corrente locale HP.

### Due righe consecutive

```vb
# Due righe consecutive
#
# Aggiunge una riga a una finestra di testo e la visualizza.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il secondo comando aggiunge second dopo first.

    # Il secondo comando aggiunge second dopo first.
    UO.FillInfoWindow('first')
    UO.FillInfoWindow('second')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il secondo comando aggiunge second dopo first.

---

[ru](API-UO-FillInfoWindow) · [en](API-UO-FillInfoWindow-en) · [uk](API-UO-FillInfoWindow-uk) · [de](API-UO-FillInfoWindow-de) · [fr](API-UO-FillInfoWindow-fr) · [it](API-UO-FillInfoWindow-it) · [es](API-UO-FillInfoWindow-es) · [zh-tw](API-UO-FillInfoWindow-zh-tw) · [ja](API-UO-FillInfoWindow-ja) · [ko](API-UO-FillInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
