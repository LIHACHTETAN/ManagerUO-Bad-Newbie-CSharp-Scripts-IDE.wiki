# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Senza argomenti, apre un elenco di server gump attivi; con un argomento: un ispettore dettagliato del gump selezionato.

## Sintassi esatta

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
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

#### 1. InfoGumps

Senza argomenti, apre un elenco di server gump attivi; con un argomento: un ispettore dettagliato del gump selezionato.

Moduli registrati:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InfoGumps`.

#### 2. InfoGumps

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'ispettore mostra serial/GumpID, posizione, dimensioni, pagine, pulsanti e relativi ButtonID, interruttori, campi di input e struttura di controllo. Il testo può essere selezionato e copiato.

Frammento testato C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `InfoGumps`.

#### 3. ShowGumpListInspector

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

InfoGump senza argomenti utilizza la finestra selezionata/ultima. InfoGumps senza argomenti mostra la tabella degli indici e ID di tutte le finestre. L'argomento per entrambi i comandi apre un ispettore dettagliato di una finestra.

Frammento testato C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ShowGumpListInspector`.

Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del server o di Boolean.


## Esempi

### Apri ispettore

```vb
# Apri ispettore
#
# Senza argomenti, apre un elenco di server gump attivi; con argomento - ispettore dettagliato
# gomma selezionata.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma da parte del server o
# Boolean.

SUB Main()
    # Nessun argomento: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

    UO.InfoGumps()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun argomento: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

### ID specifico per la ricerca

```vb
# ID specifico per la ricerca
#
# Senza argomenti, apre un elenco di server gump attivi; con argomento - ispettore dettagliato
# gomma selezionata.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma da parte del server o
# Boolean.

SUB Main()
    # 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultimo
    # finestra.

    UO.InfoGumps(0x87654321)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultima finestra.

### Visualizza l'elenco, quindi la finestra specifica

```vb
# Visualizza l'elenco, quindi la finestra specifica
#
# Senza argomenti, apre un elenco di server gump attivi; con argomento - ispettore dettagliato
# gomma selezionata.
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

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
