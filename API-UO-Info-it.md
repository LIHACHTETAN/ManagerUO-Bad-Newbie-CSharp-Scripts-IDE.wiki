# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Mostra informazioni sull'oggetto o sul personaggio caricato: serial, graphic/type, colore, coordinate e proprietà dell'oggetto.

## Sintassi esatta

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## Parametri

- `object` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere. Nella forma senza argomenti, la procedura normale utilizza lasttarget; Il comando interattivo richiede di selezionare un oggetto con il mouse.

## Restituisce

Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

## Comportamento

- Nella riga di comando/macro di comando, info apre il mirino senza argomenti, quindi la finestra e il messaggio Basic Object Information. info serial apre immediatamente una finestra e visualizza le informazioni senza vista.
- Nel normale SUB/FUNCTION, incluso da AutoLoad, Info invia il testo al registro e non crea una finestra o una vista manuale. Per leggere a livello di codice i singoli valori, utilizzare GetSerial/GetGraphic/GetX/GetQuantity e altri getters.
- Il tipo di oggetto determina campi aggiuntivi: l'oggetto ha Container, Layer, Amount; il personaggio ha HP/Mana/Stamina, notoriety e altri stati. Un oggetto inaccessibile fornisce un messaggio, non informazioni su un altro oggetto.
- Info si riferisce agli oggetti; InfoGump/InfoGumps - alle finestre del server, InfoTile - a terra/statico.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Mostra informazioni sull'oggetto o sul personaggio caricato: serial, graphic/type, colore, coordinate e proprietà dell'oggetto.

Moduli registrati:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

Sulla riga di comando/macro di comando info apre il mirino senza argomenti, quindi la finestra Basic Object Information e il messaggio. info serial apre immediatamente una finestra e visualizza le informazioni senza vista.

Frammento testato C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Nei normali SUB/FUNCTION, incluso da AutoLoad, Info invia il testo al registro e non crea una finestra o una vista manuale. Per leggere a livello di codice i singoli valori, utilizzare GetSerial/GetGraphic/GetX/GetQuantity e altri getters.

Frammento testato C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il tipo di oggetto determina campi aggiuntivi: l'oggetto ha Container, Layer, Amount; il personaggio ha HP/Mana/Stamina, notoriety e altri stati. Un oggetto inaccessibile fornisce un messaggio, non informazioni su un altro oggetto.

Frammento testato C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetObjectInfoText`.

Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.


## Esempi

### Informazioni su di te dalla sceneggiatura

```vb
# Informazioni su di te dalla sceneggiatura
#
# Mostra le informazioni sull'oggetto o sul personaggio caricato: serial, graphic/type, colore,
# coordinate e proprietà dell'oggetto.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # object=self - proprio carattere.
    # Il testo viene inviato al giornale. Info non ha una stringa di ritorno.

    UO.Info('self')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- object=self - proprio carattere.
- Il testo viene inviato al giornale. Info non ha una stringa di ritorno.

### Controlla un oggetto con nome

```vb
# Controlla un oggetto con nome
#
# Mostra le informazioni sull'oggetto o sul personaggio caricato: serial, graphic/type, colore,
# coordinate e proprietà dell'oggetto.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # chest deve essere specificato tramite AddObject; questo è serial del baule.
    # Exists impedisce di richiedere informazioni su un oggetto mancante.

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- chest deve essere specificato tramite AddObject; questo è serial del baule.
- Exists impedisce di richiedere informazioni su un oggetto mancante.

### Ultimo target e lettura separata type

```vb
# Ultimo target e lettura separata type
#
# Mostra le informazioni sull'oggetto o sul personaggio caricato: serial, graphic/type, colore,
# coordinate e proprietà dell'oggetto.
#
# Unit - Non esiste alcun valore restituito. Il risultato non può essere assegnato come serial, graphic/type,
# quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

SUB Main()
    # Info() in questa procedura seleziona lasttarget.
    # GetGraphic restituisce separatamente il numero graphic/type. Info stesso non restituisce nulla.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Info() in questa procedura seleziona lasttarget.
- GetGraphic restituisce separatamente il numero graphic/type. Info stesso non restituisce nulla.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
