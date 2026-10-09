# UO.GetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il numero graphic di una voce o body di un carattere.

## Sintassi esatta

```text
UO.GetType(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Obbligatorio serial/ID oggetto di gioco o alias stringa "self", "backpack", "lasttarget" o nome AddObject. Questo non è graphic/type o un nome come Basic. Per leggere te stesso, passa esplicitamente "self"; Non esiste forma senza argomenti.

## Restituisce

Integer - graphic/type di un oggetto o body di un personaggio, ad esempio 0x0EED (3821) per l'oro. Se l'oggetto non viene trovato viene restituito il valore 0. GetType non restituisce serial o il testo "0x…"; la forma della stringa è data da GetGraphic.

## Comportamento

- Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server.
- Il numero 0 può essere un valore dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il numero graphic di una voce o body di un carattere.

Moduli registrati:
```text
UO.GetType(ObjID:Any) -> Any
```

Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server.

Frammento testato C#:
```csharp
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetGraphics

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il numero 0 può essere un valore dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

Frammento testato C#:
```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGraphics`.

Integer - graphic/type di un oggetto o body di un personaggio, ad esempio 0x0EED (3821) per l'oro. Se l'oggetto non viene trovato viene restituito il valore 0. GetType non restituisce serial o il testo "0x…"; la forma della stringa è data da GetGraphic.


## Esempi

### Confronta il numero type con una costante

```vb
# Confronta il numero type con una costante
#
# Legge il numero graphic di una voce o body di un carattere.
#
# Integer - graphic/type di un oggetto o body di un personaggio, ad esempio 0x0EED (3821) per l'oro.
# Se l'oggetto non viene trovato viene restituito il valore 0. GetType non restituisce serial o il testo "0x…";
# la forma della stringa è data da GetGraphic.

SUB Main()
    # ObjID="lastobject" - alias di un oggetto specifico.
    # 0x0EED è il numero di graphic; il confronto non cerca un oggetto con tale serial.

    VAR graphic = UO.GetType('lastobject')
    IF graphic = 0x0EED THEN
        UO.Print('Gold graphic')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID="lastobject" - alias di un oggetto specifico.
- 0x0EED è il numero di graphic; il confronto non cerca un oggetto con tale serial.

### Ottieni type il tuo zaino

```vb
# Ottieni type il tuo zaino
#
# Legge il numero graphic di una voce o body di un carattere.
#
# Integer - graphic/type di un oggetto o body di un personaggio, ad esempio 0x0EED (3821) per l'oro.
# Se l'oggetto non viene trovato viene restituito il valore 0. GetType non restituisce serial o il testo "0x…";
# la forma della stringa è data da GetGraphic.

SUB Main()
    # ObjID="backpack" - zaino attuale.
    # CStr formatta il numero restituito per l'output.

    VAR graphic = UO.GetType('backpack')
    UO.Print('Backpack type: ' + CStr(graphic))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID="backpack" - zaino attuale.
- CStr formatta il numero restituito per l'output.

### Verificare l'esistenza dell'oggetto prima di leggere type

```vb
# Verificare l'esistenza dell'oggetto prima di leggere type
#
# Legge il numero graphic di una voce o body di un carattere.
#
# Integer - graphic/type di un oggetto o body di un personaggio, ad esempio 0x0EED (3821) per l'oro.
# Se l'oggetto non viene trovato viene restituito il valore 0. GetType non restituisce serial o il testo "0x…";
# la forma della stringa è data da GetGraphic.

SUB Main()
    # La stringa vuota FindType viene controllata prima di Exists.
    # Exists restituisce il valore booleano 1/0; GetType restituisce il numero graphic.

    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        IF UO.Exists(item) THEN
            UO.Print('Type: ' + CStr(UO.GetType(item)))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La stringa vuota FindType viene controllata prima di Exists.
- Exists restituisce il valore booleano 1/0; GetType restituisce il numero graphic.

---

[ru](API-UO-GetType) · [en](API-UO-GetType-en) · [uk](API-UO-GetType-uk) · [de](API-UO-GetType-de) · [fr](API-UO-GetType-fr) · [it](API-UO-GetType-it) · [es](API-UO-GetType-es) · [zh-tw](API-UO-GetType-zh-tw) · [ja](API-UO-GetType-ja) · [ko](API-UO-GetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
