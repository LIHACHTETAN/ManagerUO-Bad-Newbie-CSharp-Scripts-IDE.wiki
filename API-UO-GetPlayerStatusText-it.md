# UO.GetPlayerStatusText

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Genera un breve testo con il nome e la salute dell'oggetto.

## Sintassi esatta

```text
UO.GetPlayerStatusText(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Serial/ID di un oggetto specifico: Integer, stringa decimale/hex o alias stabilito self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

## Restituisce

String nel formato "nome HP/MaxHP". Ad esempio "Raven 75/100". Per un oggetto sconosciuto, solitamente " 0/0" con uno spazio iniziale. Questo è testo, non struttura, Boolean o un gump di stato aperto.

## Comportamento

- Leggi GetName/GetHP/GetMaxHP senza richiedere un aggiornamento. Non analizzare il testo in base allo spazio per ottenere ID o HP: il nome può contenere spazi, utilizzare comandi getter separati per i numeri.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Genera un breve testo con il nome e la salute dell'oggetto. In questa fase vengono chiamati `GetName`, `GetHP`, `GetMaxHP`. Leggi GetName/GetHP/GetMaxHP senza richiedere un aggiornamento. Non analizzare il testo in base allo spazio per ottenere ID o HP: il nome può contenere spazi, utilizzare comandi getter separati per i numeri.

```csharp
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

#### 3. GetHP

Il metodo `GetHP` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetHP`.

#### 4. GetMaxHP

Il metodo `GetMaxHP` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetMaxHP`.

Risultato del comando esterno: String nel formato "nome HP/MaxHP". Ad esempio "Raven 75/100". Per un oggetto sconosciuto, solitamente " 0/0" con uno spazio iniziale. Questo è testo, non struttura, Boolean o un gump di stato aperto.


## Esempi

### Mostra la tua salute

```vb
# Mostra la tua salute
#
# Genera un breve testo con il nome e la salute dell'oggetto.
#
# String nel formato "nome HP/MaxHP". Ad esempio "Raven 75/100". Per un oggetto sconosciuto,
# solitamente " 0/0" con uno spazio iniziale. Questo è testo, non struttura, Boolean o un gump
# di stato aperto.

SUB Main()
    # ObjID=self - carattere corrente.
    # Print mostra il testo finito nel diario.

    # ObjID=self - carattere corrente.
    UO.Print(UO.GetPlayerStatusText('self'))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID=self - carattere corrente.
- Print mostra il testo finito nel diario.

### Controlla il target prima di mostrarlo

```vb
# Controlla il target prima di mostrarlo
#
# Genera un breve testo con il nome e la salute dell'oggetto.
#
# String nel formato "nome HP/MaxHP". Ad esempio "Raven 75/100". Per un oggetto sconosciuto,
# solitamente " 0/0" con uno spazio iniziale. Questo è testo, non struttura, Boolean o un gump
# di stato aperto.

SUB Main()
    # ObjID=serial dell'ultimo target.
    # Exists impedisce l'output di un oggetto sconosciuto come 0/0.

    # ObjID=serial dell'ultimo target.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        UO.Print(UO.GetPlayerStatusText(target))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID=serial dell'ultimo target.
- Exists impedisce l'output di un oggetto sconosciuto come 0/0.

### Salva due immagini

```vb
# Salva due immagini
#
# Genera un breve testo con il nome e la salute dell'oggetto.
#
# String nel formato "nome HP/MaxHP". Ad esempio "Raven 75/100". Per un oggetto sconosciuto,
# solitamente " 0/0" con uno spazio iniziale. Questo è testo, non struttura, Boolean o un gump
# di stato aperto.

SUB Main()
    # 500 - millisecondi tra le letture.
    # Viene confrontato il testo del nome/HP, non tutte le caratteristiche del personaggio.

    # 500 - millisecondi tra le letture.
    VAR before = UO.GetPlayerStatusText('self')
    WAIT(500)
    VAR after = UO.GetPlayerStatusText('self')
    IF before <> after THEN
        UO.Print(after)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 500 - millisecondi tra le letture.
- Viene confrontato il testo del nome/HP, non tutte le caratteristiche del personaggio.

---

[ru](API-UO-GetPlayerStatusText) · [en](API-UO-GetPlayerStatusText-en) · [uk](API-UO-GetPlayerStatusText-uk) · [de](API-UO-GetPlayerStatusText-de) · [fr](API-UO-GetPlayerStatusText-fr) · [it](API-UO-GetPlayerStatusText-it) · [es](API-UO-GetPlayerStatusText-es) · [zh-tw](API-UO-GetPlayerStatusText-zh-tw) · [ja](API-UO-GetPlayerStatusText-ja) · [ko](API-UO-GetPlayerStatusText-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
