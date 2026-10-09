# UO.LastGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o l'ultimo elemento dell'elenco corrente.

## Sintassi esatta

```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

## Parametri

- `identifier` — String non fa distinzione tra maiuscole e minuscole. Tutti i valori e i tipi di risultati supportati sono elencati nella sezione Resi. Il nome sconosciuto restituisce una stringa vuota.
- `key` — Integer opzionale, -1 predefinito. Indice con 0 per button/text/object/command; Questo non è il controllo ID. Un indice negativo e l'uscita dai limiti danno 0 per button o una stringa vuota per i campi di testo. Il resto degli identifier non utilizzano lo key.

## Restituisce

Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili; injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX; text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non è Array e non Pascal TGumpInfo.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- SelectGump/InfoGump specifica la finestra selezionata solo nell'attuale runtime. Se la finestra selezionata viene chiusa, viene utilizzato l'ultimo elemento dell'elenco corrente, che non è necessariamente l'elemento più recente nel tempo.
- textlen/text si riferiscono ai controlli di testo disponibili, non al pool di stringhe originale del pacchetto server. object/command si riferiscono all'intero albero dei controlli live. Non è possibile mischiare indici di elenchi diversi.
- Ogni chiamata legge lo stato corrente separatamente. Per serial, GumpID ed elenchi abbinati, utilizzare GetGumpInfo.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. LastGump

Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o l'ultimo elemento dell'elenco corrente.

Moduli registrati:
```text
UO.LastGump(identifier:String) -> Any
UO.LastGump(identifier:String, key:Integer) -> Any
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `LastGump`.

#### 2. LastGump

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

SelectGump/InfoGump imposta la finestra selezionata solo nell'attuale runtime. Se la finestra selezionata viene chiusa, viene utilizzato l'ultimo elemento dell'elenco corrente, che non è necessariamente l'elemento più recente nel tempo.

Frammento testato C#:
```csharp
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `LastGump`.

#### 3. GetGumpValue

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

textlen/text si riferiscono ai controlli di testo disponibili, non al pool di stringhe originale del pacchetto server. object/command si riferiscono all'intero albero dei controlli live. Non è possibile mischiare indici di elenchi diversi.

Frammento testato C#:
```csharp
public string GetGumpValue(int gumpId, string identifier, int key) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                return string.Empty;
            }

            List<Control> controls = Descendants(gump).ToList();
            List<Control> buttons = controls.Where(IsButtonControl).ToList();
            List<string> texts = controls.Select(GetControlText).Where(text => text != null).ToList();
            switch ((identifier ?? string.Empty).ToLowerInvariant())
            {
                case "serial": return $"0x{gump.LocalSerial:X8}";
                case "gumpid": return $"0x{gump.ServerSerial:X8}";
                case "injid": return ServerGumpsUnsafe().IndexOf(gump).ToString(CultureInfo.InvariantCulture);
                case "replyed": return "0";
                case "inclient": return gump.IsDisposed ? "0" : "1";
                case "buttonlen": return buttons.Count.ToString(CultureInfo.InvariantCulture);
                case "button": return key >= 0 && key < buttons.Count ? ControlButtonId(buttons[key]).ToString(CultureInfo.InvariantCulture) : "0";
                case "textlen": return texts.Count.ToString(CultureInfo.InvariantCulture);
                case "text": return key >= 0 && key < texts.Count ? texts[key] : string.Empty;
                case "objectcount": return controls.Count.ToString(CultureInfo.InvariantCulture);
                case "object": return key >= 0 && key < controls.Count ? ControlTypeName(controls[key]) : string.Empty;
                case "command": return key >= 0 && key < controls.Count ? DescribeControl(controls[key]) : string.Empty;
                default: return string.Empty;
            }
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpValue`.

Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili; injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX; text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non è Array e non Pascal TGumpInfo.


## Esempi

### Leggi ID della finestra selezionata

```vb
# Leggi ID della finestra selezionata
#
# Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o
# l'ultimo elemento dell'elenco corrente.
#
# Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button —
# ButtonID per indice key; textlen: numero di elementi di testo disponibili; injid - indice corrente
# finestre; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient - 1 per la finestra live trovata, 0
# in assenza; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e
# gumpid - hex-stringhe 0xXXXXXXX; text: testo dell'elemento nell'indice key; object - digitare il nome
# controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e formati supportati
# campi). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. injid=0
# è anche un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non lo è
# Array e non Pascal TGumpInfo.

SUB Main()
    # gumpid e serial restituiscono righe già formattate in hex; non è necessario Hex aggiuntivo. Vuoto
    # le linee indicano che non c'è finestra durante la lettura.

    VAR id = UO.LastGump('gumpid')
    VAR serial = UO.LastGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- gumpid e serial restituiscono righe già formattate in hex; non è necessario Hex aggiuntivo. Le righe vuote indicano che non è presente alcuna finestra durante la lettura.

### Elenco ButtonID

```vb
# Elenco ButtonID
#
# Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o
# l'ultimo elemento dell'elenco corrente.
#
# Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button —
# ButtonID per indice key; textlen: numero di elementi di testo disponibili; injid - indice corrente
# finestre; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient - 1 per la finestra live trovata, 0
# in assenza; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e
# gumpid - hex-stringhe 0xXXXXXXX; text: testo dell'elemento nell'indice key; object - digitare il nome
# controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e formati supportati
# campi). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. injid=0
# è anche un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non lo è
# Array e non Pascal TGumpInfo.

SUB Main()
    # buttonlen — numero di pulsanti; i è l'indice della riga da 0 a count-1. button - ID per la risposta, no
    # grafica e non un indice. Quando cambi finestra, rileggi l'elenco.

    VAR count = UO.LastGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.LastGump('button',i)
        UO.Print(STR(button))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- buttonlen — numero di pulsanti; i è l'indice della riga da 0 a count-1. button - ID per la risposta, non grafica o indice. Quando cambi finestra, rileggi l'elenco.

### Leggi il testo dopo la selezione

```vb
# Leggi il testo dopo la selezione
#
# Legge un campo del gump del server selezionato. Utilizza la finestra selezionata da questo script o
# l'ultimo elemento dell'elenco corrente.
#
# Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button —
# ButtonID per indice key; textlen: numero di elementi di testo disponibili; injid - indice corrente
# finestre; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient - 1 per la finestra live trovata, 0
# in assenza; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e
# gumpid - hex-stringhe 0xXXXXXXX; text: testo dell'elemento nell'indice key; object - digitare il nome
# controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e formati supportati
# campi). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. injid=0
# è anche un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non lo è
# Array e non Pascal TGumpInfo.

SUB Main()
    # 0x12345678 - esempio GumpID/serial, sostituire ID con la forma desiderata. text con key=0 legge per primo
    # controllo del testo accessibile; questo è un elenco diverso da button.
    # SelectGump segnala l'assenza della finestra specificata, ma non blocca la successiva lettura: quando
    # Se necessario, controllare separatamente lo gumpid restituito.

    UO.SelectGump(0x12345678)
    IF UO.LastGump('inclient') THEN
        VAR count = UO.LastGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.LastGump('text',0))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x12345678 - esempio GumpID/serial, sostituire ID con la forma desiderata. text con key=0 legge il primo controllo testo disponibile; questo è un elenco diverso da button.
- SelectGump segnala l'assenza della finestra specificata, ma non blocca la successiva lettura: se necessario, verificare separatamente lo gumpid restituito.

---

[ru](API-UO-LastGump) · [en](API-UO-LastGump-en) · [uk](API-UO-LastGump-uk) · [de](API-UO-LastGump-de) · [fr](API-UO-LastGump-fr) · [it](API-UO-LastGump-it) · [es](API-UO-LastGump-es) · [zh-tw](API-UO-LastGump-zh-tw) · [ja](API-UO-LastGump-ja) · [ko](API-UO-LastGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
