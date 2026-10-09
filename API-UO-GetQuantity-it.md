# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il numero di unità in una pila di articoli.

## Sintassi esatta

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Parametri

- `id` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self. Per questo comando è richiesto id.
- `ObjID` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self. Per questo comando è richiesto id.

## Restituisce

Integer: campo Amount di un articolo specifico. Uno stack di unità 1000 restituisce in genere 1000; articolo singolo - 1. Per lo sconosciuto serial e per il personaggio ritorna 0. Questo non è il numero di oggetti secondari nel baule, né il limite items del comando MassMove.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetQuantity

Legge il numero di unità in una pila di articoli. Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server. Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetQuantity`.

#### 2. GetQuantity

Il metodo `GetQuantity` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetQuantity`.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

Il metodo `ExecuteClientApiCompatibility` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetQuantity`.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

Il metodo `GetQuantity` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetQuantity`.

Risultato del comando esterno: Integer - campo Amount di un articolo specifico. Uno stack di unità 1000 restituisce in genere 1000; articolo singolo - 1. Per lo sconosciuto serial e per il personaggio ritorna 0. Questo non è il numero di oggetti secondari nel baule, né il limite items del comando MassMove.


## Esempi

### Visualizza la dimensione dello stack trovato

```vb
# Visualizza la dimensione dello stack trovato
#
# Legge il numero di unità in una pila di articoli.
#
# Integer: campo Amount di un articolo specifico. Uno stack di unità 1000 restituisce in genere
# 1000; articolo singolo - 1. Per lo sconosciuto serial e per il personaggio ritorna 0. Questo
# non è il numero di oggetti secondari nel baule, né il limite items del comando MassMove.

SUB Main()
    # FindType sta cercando l'oro type di qualsiasi colore nello zaino.
    # gold contiene uno serial, quindi amount si applica solo a uno stack trovato.

    # FindType sta cercando l'oro type di qualsiasi colore nello zaino.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindType sta cercando l'oro type di qualsiasi colore nello zaino.
- gold contiene uno serial, quindi amount si applica solo a uno stack trovato.

### Controlla la quantità minima

```vb
# Controlla la quantità minima
#
# Legge il numero di unità in una pila di articoli.
#
# Integer: campo Amount di un articolo specifico. Uno stack di unità 1000 restituisce in genere
# 1000; articolo singolo - 1. Per lo sconosciuto serial e per il personaggio ritorna 0. Questo
# non è il numero di oggetti secondari nel baule, né il limite items del comando MassMove.

SUB Main()
    # id=sample - ultimo articolo utilizzato.
    # 50 significa quelli in questo stack. Lo 50 del singolo items non viene conteggiato qui.

    # id=sample - ultimo articolo utilizzato.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id=sample - ultimo articolo utilizzato.
- 50 significa quelli in questo stack. Lo 50 del singolo items non viene conteggiato qui.

### Distinguere il numero di pile dalle unità

```vb
# Distinguere il numero di pile dalle unità
#
# Legge il numero di unità in una pila di articoli.
#
# Integer: campo Amount di un articolo specifico. Uno stack di unità 1000 restituisce in genere
# 1000; articolo singolo - 1. Per lo sconosciuto serial e per il personaggio ritorna 0. Questo
# non è il numero di oggetti secondari nel baule, né il limite items del comando MassMove.

SUB Main()
    # FindCount si riferisce agli ultimi risultati della ricerca; GetQuantity - a uno serial.
    # I numeri possono variare notevolmente. MassMove quantity limita l'intero items, inclusi gli
    # stack.

    # FindCount si riferisce agli ultimi risultati della ricerca; GetQuantity - a uno serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindCount si riferisce agli ultimi risultati della ricerca; GetQuantity - a uno serial.
- I numeri possono variare notevolmente. MassMove quantity limita l'intero items, inclusi gli stack.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
