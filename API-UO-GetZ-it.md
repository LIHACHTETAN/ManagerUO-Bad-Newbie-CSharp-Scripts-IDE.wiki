# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo Z dell'oggetto caricato o del carattere corrente.

## Sintassi esatta

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## Parametri

- `id` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.
- `ObjID` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.

## Restituisce

Integer — altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.
- Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. All'oggetto all'interno del contenitore X/Y viene assegnata una posizione all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.
- Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetZ

Legge il campo Z dell'oggetto caricato o del carattere corrente.

Moduli registrati:
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.

Frammento testato C#:
```csharp
public int GetZ() => GetZ("self");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetZ`.

#### 2. GetZ

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

Frammento testato C#:
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetZ`.

#### 3. GetZ

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per un personaggio o un oggetto a terra, questa è la coordinata del mondo. All'oggetto all'interno del contenitore X/Y viene assegnata una posizione all'interno del gump; il comando non li traduce nelle coordinate mondiali del proprietario.

Frammento testato C#:
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetZ`.

#### 4. ExecuteClientApiCompatibility

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

Frammento testato C#:
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 5. GetZ

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Viene letta la coordinata corrente dell'oggetto. I passaggi in attesa di conferma non vengono convertiti in calcoli di percorso da questo comando.

Frammento testato C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

Integer — altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è una coordinata valida. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.


## Esempi

### Leggi le tue coordinate

```vb
# Leggi le tue coordinate
#
# Legge il campo Z dell'oggetto caricato o del carattere corrente.
#
# Integer — altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è accettabile
# coordinare. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.

SUB Main()
    # La forma senza argomento seleziona self, il carattere corrente.
    # position contiene l'altezza di Z, non di serial.

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La forma senza argomento seleziona self, il carattere corrente.
- position contiene l'altezza di Z, non di serial.

### Confronta con il personaggio selezionato

```vb
# Confronta con il personaggio selezionato
#
# Legge il campo Z dell'oggetto caricato o del carattere corrente.
#
# Integer — altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è accettabile
# coordinare. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.

SUB Main()
    # lasttarget dovrebbe puntare a un personaggio o un oggetto caricato a terra.
    # delta - differenza lungo un asse. Non è la lunghezza del percorso; il valore potrebbe essere
    # negativo.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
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
# Legge il campo Z dell'oggetto caricato o del carattere corrente.
#
# Integer — altezza di Z. Per un oggetto sconosciuto, viene restituito 0. Anche lo zero è accettabile
# coordinare. L'altezza può essere negativa; Questo non è un livello di attrezzatura o un indice statico.

SUB Main()
    # id="self" è una forma esplicita di selezione dei caratteri. WAIT=500 millisecondi.
    # Il confronto mostra la variazione solo nell'asse Z. Cambiare un altro asse o ruotare qui non lo è
    # vengono presi in considerazione.

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id="self" è una forma esplicita di selezione dei caratteri. WAIT=500 millisecondi.
- Il confronto mostra la variazione solo nell'asse Z. La modifica di un altro asse o la rotazione non vengono prese in considerazione in questo caso.

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
