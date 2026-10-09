# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo Y dell'oggetto caricato o del carattere corrente.

## Sintassi esatta

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## Parametri

- `id` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.
- `ObjID` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.

## Restituisce

Integer: coordinata Y. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.
- Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. All'oggetto all'interno del contenitore X/Y viene assegnata una posizione all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.
- Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetY

Legge il campo Y dell'oggetto caricato o del carattere corrente.

Moduli registrati:
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.

Frammento testato C#:
```csharp
public int GetY() => GetY("self");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetY`.

#### 2. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

Frammento testato C#:
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetY`.

#### 3. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. All'oggetto all'interno del contenitore X/Y viene assegnata una posizione all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.

Frammento testato C#:
```csharp
public int GetY(int id) => bridge.GetY(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetY`.

#### 4. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

Frammento testato C#:
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 5. GetY

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

Frammento testato C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

Integer: coordinata Y. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.


## Esempi

### Leggi le tue coordinate

```vb
# Leggi le tue coordinate
#
# Legge il campo Y dell'oggetto caricato o del carattere corrente.
#
# Integer: coordinata Y. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero lo è
# coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

SUB Main()
    # La forma senza argomento seleziona self, il carattere corrente.
    # position contiene la coordinata Y, non serial.

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma senza argomento seleziona self, il carattere corrente.
- position contiene la coordinata Y, non serial.

### Confronta con il personaggio selezionato

```vb
# Confronta con il personaggio selezionato
#
# Legge il campo Y dell'oggetto caricato o del carattere corrente.
#
# Integer: coordinata Y. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero lo è
# coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

SUB Main()
    # lasttarget dovrebbe puntare a un personaggio o un oggetto caricato a terra.
    # delta - differenza lungo un asse. Non è la lunghezza del percorso; il valore potrebbe essere
    # negativo.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget dovrebbe puntare a un personaggio o un oggetto caricato a terra.
- delta - differenza lungo un asse. Non è la lunghezza del percorso; il valore potrebbe essere negativo.

### Ricorda il punto e confronta più tardi

```vb
# Ricorda il punto e confronta più tardi
#
# Legge il campo Y dell'oggetto caricato o del carattere corrente.
#
# Integer: coordinata Y. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero lo è
# coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

SUB Main()
    # id="self" è una forma esplicita di selezione dei caratteri. WAIT=500 millisecondi.
    # Il confronto mostra la variazione solo nell'asse Y. Cambiare un altro asse o ruotare qui non lo è
    # vengono presi in considerazione.

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id="self" è una forma esplicita di selezione dei caratteri. WAIT=500 millisecondi.
- Il confronto mostra la variazione solo nell'asse Y. La modifica di un altro asse o la rotazione non vengono prese in considerazione in questo caso.

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
