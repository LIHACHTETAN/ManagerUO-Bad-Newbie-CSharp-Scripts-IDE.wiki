# UO.GetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il selettore della finestra.

## Sintassi esatta

```text
UO.GetGump(gumpId:Integer, identifier:String) -> Any
UO.GetGump(gumpId:Integer, identifier:String, key:Integer) -> Any
UO.GetGump(identifier:String) -> Any
UO.GetGump(identifier:String, key:Integer) -> Any
```

## Parametri

- `gumpId` — Opzionale primo Integer nelle forme (gumpId,identifier) e (gumpId,identifier,key). Integer o stringa numerica: cerca prima la corrispondenza esatta di GumpID/serial, poi l'indice con 0. -1 è il gump selezionato da questo script e, se non è presente, è l'ultimo nell'elenco corrente. Altri Integer negativi mantengono 32-bit ID. Questo è un selettore, in contrapposizione al rigoroso GumpIndex in NumGump*.
- `identifier` — String non fa distinzione tra maiuscole e minuscole. Tutti i valori e i tipi di risultati supportati sono elencati nella sezione Resi. Il nome sconosciuto restituisce una stringa vuota.
- `key` — Integer opzionale, -1 predefinito. Indice con 0 per button/text/object/command; Questo non è il controllo ID. Un indice negativo e l'uscita dai limiti danno 0 per button o una stringa vuota per i campi di testo. Il resto degli identifier non utilizzano lo key.

## Restituisce

Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili; injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX; text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non è Array e non Pascal TGumpInfo.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- SelectGump/InfoGump specifica la finestra selezionata solo nell'attuale runtime. Se la finestra selezionata viene chiusa, viene utilizzato l'ultimo elemento dell'elenco corrente, che non è necessariamente l'elemento più recente nel tempo.
- textlen/text si riferiscono ai controlli di testo disponibili, non al pool di stringhe originale del pacchetto server. object/command si riferiscono all'intero albero dei controlli live. Non è possibile mischiare indici di elenchi diversi.
- Ogni chiamata legge lo stato corrente separatamente. Per serial, GumpID ed elenchi abbinati, utilizzare GetGumpInfo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetGump

Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il selettore della finestra. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. SelectGump/InfoGump specifica la finestra selezionata solo nell'attuale runtime. Se la finestra selezionata viene chiusa, viene utilizzato l'ultimo elemento dell'elenco corrente, che non è necessariamente l'elemento più recente nel tempo. textlen/text si riferiscono ai controlli di testo disponibili, non al pool di stringhe originale del pacchetto server. object/command si riferiscono all'intero albero dei controlli live. Non è possibile mischiare indici di elenchi diversi. Ogni chiamata legge lo stato corrente separatamente. Per serial, GumpID ed elenchi abbinati, utilizzare GetGumpInfo.

```csharp
public InjectionValue GetGump(string identifier) => LastGump(identifier, -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGump`.

#### 2. GetGump

Il metodo `GetGump` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public InjectionValue GetGump(string identifier, int key) => LastGump(identifier, key);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGump`.

#### 3. GetGump

Il metodo `GetGump` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public InjectionValue GetGump(int gumpId, string identifier) => GetGump(gumpId, identifier, -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGump`.

#### 4. GetGump

Il metodo `GetGump` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetGumpValue`.

```csharp
public InjectionValue GetGump(int gumpId, string identifier, int key)
            => ConvertGumpValue(identifier, bridge.GetGumpValue(gumpId, identifier, key));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGump`.

#### 5. GetGumpValue

Il metodo `GetGumpValue` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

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

Risultato del comando esterno: Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali; button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili; injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX; text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command - descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota. Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra. Questo non è Array e non Pascal TGumpInfo.


## Esempi

### Leggi ID della finestra selezionata

```vb
# Leggi ID della finestra selezionata
#
# Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il
# selettore della finestra.
#
# Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali;
# button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili;
# injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene
# memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di
# controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX;
# text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command -
# descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non
# è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota.
# Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra.
# Questo non è Array e non Pascal TGumpInfo.

SUB Main()
    # gumpid e serial restituiscono righe già formattate in hex; non è necessario Hex aggiuntivo. Le
    # righe vuote indicano che non è presente alcuna finestra durante la lettura.

    # gumpid e serial restituiscono righe già formattate in hex; non è necessario Hex aggiuntivo. Le righe vuote indicano che non è presente alcuna finestra durante la lettura.
    VAR id = UO.GetGump('gumpid')
    VAR serial = UO.GetGump('serial')
    UO.Print(id + ' / ' + serial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- gumpid e serial restituiscono righe già formattate in hex; non è necessario Hex aggiuntivo. Le righe vuote indicano che non è presente alcuna finestra durante la lettura.

### Elenco ButtonID

```vb
# Elenco ButtonID
#
# Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il
# selettore della finestra.
#
# Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali;
# button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili;
# injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene
# memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di
# controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX;
# text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command -
# descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non
# è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota.
# Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra.
# Questo non è Array e non Pascal TGumpInfo.

SUB Main()
    # buttonlen — numero di pulsanti; i è l'indice della riga da 0 a count-1. button - ID per la
    # risposta, non grafica o indice. Quando cambi finestra, rileggi l'elenco.

    # buttonlen — numero di pulsanti; i è l'indice della riga da 0 a count-1. button - ID per la risposta, non grafica o indice. Quando cambi finestra, rileggi l'elenco.
    VAR count = UO.GetGump('buttonlen')
    VAR i = 0
    WHILE i < count
        VAR button = UO.GetGump('button',i)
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
# Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il
# selettore della finestra.
#
# Il tipo di risultato dipende da identifier. Integer: buttonlen — numero di pulsanti normali;
# button - ButtonID secondo l'indice key; textlen: numero di elementi di testo disponibili;
# injid - indice della finestra corrente; replyed - 0 (la cronologia delle risposte non viene
# memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di
# controlli live, inclusi quelli nidificati. String: serial e gumpid - hex-stringhe 0xXXXXXXXX;
# text: testo dell'elemento nell'indice key; object: nome del tipo di controllo; command -
# descrizione del controllo (tipo, page, ID, coordinate, dimensioni e campi supportati). Se non
# è presente alcuna finestra, il numerico identifier restituisce 0, string: una stringa vuota.
# Anche injid=0 è un primo indice valido: 0 da solo non dimostra l'assenza di una finestra.
# Questo non è Array e non Pascal TGumpInfo.

SUB Main()
    # 0x12345678 - esempio GumpID/serial, sostituire ID con la forma desiderata. text con key=0
    # legge il primo controllo testo disponibile; questo è un elenco diverso da button.
    # SelectGump segnala l'assenza della finestra specificata, ma non blocca la successiva lettura:
    # se necessario, verificare separatamente lo gumpid restituito.

    # 0x12345678 - esempio GumpID/serial, sostituire ID con la forma desiderata. text con key=0 legge il primo controllo testo disponibile; questo è un elenco diverso da button.
    UO.SelectGump(0x12345678)
    IF UO.GetGump('inclient') THEN
        VAR count = UO.GetGump('textlen')
        IF count > 0 THEN
            UO.Print(UO.GetGump('text',0))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x12345678 - esempio GumpID/serial, sostituire ID con la forma desiderata. text con key=0 legge il primo controllo testo disponibile; questo è un elenco diverso da button.
- SelectGump segnala l'assenza della finestra specificata, ma non blocca la successiva lettura: se necessario, verificare separatamente lo gumpid restituito.

---

[ru](API-UO-GetGump) · [en](API-UO-GetGump-en) · [uk](API-UO-GetGump-uk) · [de](API-UO-GetGump-de) · [fr](API-UO-GetGump-fr) · [it](API-UO-GetGump-it) · [es](API-UO-GetGump-es) · [zh-tw](API-UO-GetGump-zh-tw) · [ja](API-UO-GetGump-ja) · [ko](API-UO-GetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
