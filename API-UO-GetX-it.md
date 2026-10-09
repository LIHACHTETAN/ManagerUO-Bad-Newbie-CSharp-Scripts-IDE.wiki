# UO.GetX

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo X dell'oggetto caricato o del carattere corrente.

## Sintassi esatta

```text
UO.GetX() -> Integer
UO.GetX(ObjID:Any) -> Any
UO.GetX(id:Integer) -> Integer
UO.GetX(id:String) -> Integer
```

## Parametri

- `id` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.
- `ObjID` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.

## Restituisce

Integer: coordinata X. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.
- Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. All'oggetto all'interno del contenitore X/Y viene assegnata una posizione all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.
- Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetX

Legge il campo X dell'oggetto caricato o del carattere corrente.

Moduli registrati:
```text
UO.GetX() -> Integer
UO.GetX(id:String) -> Integer
UO.GetX(id:Integer) -> Integer
UO.GetX(ObjID:Any) -> Any
```

Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.

Frammento testato C#:
```csharp
public int GetX() => GetX("self");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetX`.

#### 2. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

Frammento testato C#:
```csharp
public int GetX(string id) => GetX(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetX`.

#### 3. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. All'oggetto all'interno del contenitore X/Y viene assegnata una posizione all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.

Frammento testato C#:
```csharp
public int GetX(int id) => bridge.GetX(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetX`.

#### 4. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

Frammento testato C#:
```csharp
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 5. GetX

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

Frammento testato C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

Integer: coordinata X. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.


## Esempi

### Leggi le tue coordinate

```vb
# Leggi le tue coordinate
#
# Legge il campo X dell'oggetto caricato o del carattere corrente.
#
# Integer: coordinata X. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero lo è
# coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

SUB Main()
    # La forma senza argomento seleziona self, il carattere corrente.
    # position contiene la coordinata X, non serial.

    VAR position = UO.GetX()
    UO.Print('X: ' + STR(position))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma senza argomento seleziona self, il carattere corrente.
- position contiene la coordinata X, non serial.

### Confronta con il personaggio selezionato

```vb
# Confronta con il personaggio selezionato
#
# Legge il campo X dell'oggetto caricato o del carattere corrente.
#
# Integer: coordinata X. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero lo è
# coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

SUB Main()
    # lasttarget dovrebbe puntare a un personaggio o un oggetto caricato a terra.
    # delta - differenza lungo un asse. Non è la lunghezza del percorso; il valore potrebbe essere
    # negativo.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetX(other) - UO.GetX()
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
# Legge il campo X dell'oggetto caricato o del carattere corrente.
#
# Integer: coordinata X. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero lo è
# coordinata valida. Misurato in celle per oggetti del mondo; Questi non sono pixel dello schermo.

SUB Main()
    # id="self" è una forma esplicita di selezione dei caratteri. WAIT=500 millisecondi.
    # Il confronto mostra la variazione solo nell'asse X. Cambiare un altro asse o ruotare qui non lo è
    # vengono presi in considerazione.

    VAR before = UO.GetX('self')
    WAIT(500)
    VAR after = UO.GetX('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id="self" è una forma esplicita di selezione dei caratteri. WAIT=500 millisecondi.
- Il confronto mostra la variazione solo nell'asse X. La modifica di un altro asse o la rotazione non vengono prese in considerazione in questo caso.

---

[ru](API-UO-GetX) · [en](API-UO-GetX-en) · [uk](API-UO-GetX-uk) · [de](API-UO-GetX-de) · [fr](API-UO-GetX-fr) · [it](API-UO-GetX-it) · [es](API-UO-GetX-es) · [zh-tw](API-UO-GetX-zh-tw) · [ja](API-UO-GetX-ja) · [ko](API-UO-GetX-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
