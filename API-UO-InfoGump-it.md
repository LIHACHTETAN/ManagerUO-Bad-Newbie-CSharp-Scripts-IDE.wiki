# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Apre un ispettore testo dettagliato del server gump.

## Sintassi esatta

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

## Parametri

- `gump` — Selettore finestra opzionale. Integer o stringa numerica: cerca prima la corrispondenza esatta di GumpID/serial, poi l'indice con 0. -1 è il gump selezionato da questo script e, se non è presente, è l'ultimo nell'elenco corrente. Altri Integer negativi mantengono 32-bit ID. Questo è un selettore, in contrapposizione al rigoroso GumpIndex in NumGump*.

## Restituisce

Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del server o di Boolean.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- L'ispettore mostra serial/GumpID, posizione, dimensioni, pagine, pulsanti e relativi ButtonID, interruttori, campi di input e albero di controllo. Il testo può essere selezionato e copiato.
- InfoGump senza argomenti utilizza la finestra selezionata/ultima. InfoGumps senza argomenti mostra la tabella degli indici e ID di tutte le finestre. L'argomento per entrambi i comandi apre un ispettore dettagliato di una finestra.
- L'apertura dell'ispettore dettagliato rende il gump esaminato selezionato per SendGumpSelect(buttonId). Se non è presente alcuna finestra, viene visualizzato un messaggio; questo non restituisce Boolean.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. InfoGump

Apre un ispettore testo dettagliato del server gump.

Moduli registrati:
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InfoGump`.

#### 2. InfoGump

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'ispettore mostra serial/GumpID, posizione, dimensioni, pagine, pulsanti e relativi ButtonID, interruttori, campi di input e struttura di controllo. Il testo può essere selezionato e copiato.

Frammento testato C#:
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InfoGump`.

#### 3. ShowGumpInspector

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

InfoGump senza argomenti utilizza la finestra selezionata/ultima. InfoGumps senza argomenti mostra la tabella degli indici e ID di tutte le finestre. L'argomento per entrambi i comandi apre un ispettore dettagliato di una finestra.

Frammento testato C#:
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ShowGumpInspector`.

Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del server o di Boolean.


## Esempi

### Apri ispettore

```vb
# Apri ispettore
#
# Apre un ispettore testo dettagliato del server gump.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma da parte del server o
# Boolean.

SUB Main()
    # Nessun argomento: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

    UO.InfoGump()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

### ID specifico per la ricerca

```vb
# ID specifico per la ricerca
#
# Apre un ispettore testo dettagliato del server gump.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma da parte del server o
# Boolean.

SUB Main()
    # 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultimo
    # finestra.

    UO.InfoGump(0x87654321)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultima finestra.

### Visualizza l'elenco, quindi la finestra specifica

```vb
# Visualizza l'elenco, quindi la finestra specifica
#
# Apre un ispettore testo dettagliato del server gump.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma da parte del server o
# Boolean.

SUB Main()
    # La prima chiamata mostra l'elenco. Quindi viene letto GumpID della prima finestra e viene dettagliato
    # ispettore; se ID è uguale, verrà selezionata la prima corrispondenza.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La prima chiamata mostra l'elenco. Successivamente viene letto GumpID della prima finestra e si apre l'ispettore dettagliato; se ID è uguale, verrà selezionata la prima corrispondenza.

---

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
