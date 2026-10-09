# UO.GetGumpFullLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server nidificati.

## Sintassi esatta

```text
UO.GetGumpFullLines(GumpIndex:Any) -> Array
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.

## Restituisce

Array<String> - descrizioni di tutti gli elementi viventi, compresi quelli nidificati. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il controllo ID.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Descrizioni dell'albero di controllo corrente: tipo, page, ID, X/Y, dimensioni e campi supportati. Questo non è un pacchetto di markup del server raw.
- Quando SilentMode=0 anche il risultato non vuoto viene aggiunto alla finestra di testo e la apre. SetSilentMode(1) lascia solo la restituzione di un array.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server nidificati. In questa fase vengono chiamati `GetGumpFullLines`. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. Descrizioni dell'albero di controllo corrente: tipo, page, ID, X/Y, dimensioni e campi supportati. Questo non è un pacchetto di markup del server raw. Quando SilentMode=0 anche il risultato non vuoto viene aggiunto alla finestra di testo e la apre. SetSilentMode(1) lascia solo la restituzione di un array.

```csharp
case "getgumpfulllines": return GumpLinesResult(bridge.GetGumpFullLines(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Il metodo `GumpLinesResult` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `TextPrint`, `TextOpen`. Lo stato di `SilentMode` viene letto o modificato.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GumpLinesResult`.

#### 3. GetGumpFullLines

Il metodo `GetGumpFullLines` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpFullLines`.

#### 4. TextPrint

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

#### 5. TextOpen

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

Risultato del comando esterno: Array<String> - descrizioni di tutti gli elementi viventi, compresi quelli nidificati. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il controllo ID.


## Esempi

### Leggi la prima riga

```vb
# Leggi la prima riga
#
# Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server
# nidificati.
#
# Array<String> - descrizioni di tutti gli elementi viventi, compresi quelli nidificati. [] -
# indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il
# controllo ID.

SUB Main()
    # 0 — indice della finestra. GetArrayLength verifica la presenza della stringa prima di chiamare
    # lines[0].

    # 0 — indice della finestra. GetArrayLength verifica la presenza della stringa prima di chiamare lines[0].
    VAR lines = UO.GetGumpFullLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 — indice della finestra. GetArrayLength verifica la presenza della stringa prima di chiamare lines[0].

### Attraversa tutte le linee senza finestra automatica

```vb
# Attraversa tutte le linee senza finestra automatica
#
# Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server
# nidificati.
#
# Array<String> - descrizioni di tutti gli elementi viventi, compresi quelli nidificati. [] -
# indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il
# controllo ID.

SUB Main()
    # SetSilentMode(1) disabilita la finestra di testo aggiuntiva. L'esplicito Print nell'esempio
    # restituisce ancora stringhe.
    # i — indice dell'array; Prendere ID del pulsante/interruttore desiderato dalla descrizione
    # corrispondente.

    # SetSilentMode(1) disabilita la finestra di testo aggiuntiva. L'esplicito Print nell'esempio restituisce ancora stringhe.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpFullLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- SetSilentMode(1) disabilita la finestra di testo aggiuntiva. L'esplicito Print nell'esempio restituisce ancora stringhe.
- i — indice dell'array; Prendere ID del pulsante/interruttore desiderato dalla descrizione corrispondente.

### Leggi gli stessi dati in un'unica istantanea

```vb
# Leggi gli stessi dati in un'unica istantanea
#
# Restituisce le descrizioni di tutti gli elementi viventi, inclusi i gump dei server
# nidificati.
#
# Array<String> - descrizioni di tutti gli elementi viventi, compresi quelli nidificati. [] -
# indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il
# controllo ID.

SUB Main()
    # GetGumpInfo restituisce lo ID corrispondente e tre array. Il campo [4] contiene descrizioni
    # complete; [2] - testi, [3] - pulsanti.

    # GetGumpInfo restituisce lo ID corrispondente e tre array. Il campo [4] contiene descrizioni complete; [2] - testi, [3] - pulsanti.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetGumpInfo restituisce lo ID corrispondente e tre array. Il campo [4] contiene descrizioni complete; [2] - testi, [3] - pulsanti.

---

[ru](API-UO-GetGumpFullLines) · [en](API-UO-GetGumpFullLines-en) · [uk](API-UO-GetGumpFullLines-uk) · [de](API-UO-GetGumpFullLines-de) · [fr](API-UO-GetGumpFullLines-fr) · [it](API-UO-GetGumpFullLines-it) · [es](API-UO-GetGumpFullLines-es) · [zh-tw](API-UO-GetGumpFullLines-zh-tw) · [ja](API-UO-GetGumpFullLines-ja) · [ko](API-UO-GetGumpFullLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
