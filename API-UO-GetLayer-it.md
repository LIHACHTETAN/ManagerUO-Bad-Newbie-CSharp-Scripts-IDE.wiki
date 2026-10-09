# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il livello di equipaggiamento effettivo dell'oggetto e lo converte nel nome del livello Basic.

## Sintassi esatta

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Parametri

- `id` — Serial di un oggetto specifico o un alias risolvibile, come "self", "backpack", "lasttarget" o il nome memorizzato AddObject. Graphic/type non viene trasmesso qui. La forma senza argomenti utilizza self.

## Restituisce

String è il nome del livello, ad esempio "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Viene restituito il primo nome canonico per il numero del livello, quindi Helmet viene restituito come "Hat" e Backpack viene restituito come "Bpack". Livello zero, oggetto sconosciuto o self danno "Invalid". Un numero sconosciuto diverso da zero viene formattato come "0xNN". Questa non è l'altezza serial, non graphic e non Z.

## Comportamento

- Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server.
- Il numero 0 può essere un valore dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetLayer

Legge il livello di equipaggiamento effettivo dell'oggetto e lo converte nel nome del livello Basic. Il comando legge i dati locali del client. Non invia target e non modifica l'oggetto sul server. Il numero 0 può essere un valore dati valido. Verifica l'assenza di un oggetto tramite Exists(serial) e non solo tramite il valore della sua proprietà.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetLayer`.

#### 2. GetLayer

Il metodo `GetLayer` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetLayer`.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetLayer`.

#### 3. GetLayer

Il metodo `GetLayer` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLayer`.

Riepilogo dei comandi esterni: String è il nome del livello, come "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Viene restituito il primo nome canonico per il numero del livello, quindi Helmet viene restituito come "Hat" e Backpack viene restituito come "Bpack". Livello zero, oggetto sconosciuto o self danno "Invalid". Un numero sconosciuto diverso da zero viene formattato come "0xNN". Questa non è l'altezza serial, non graphic e non Z.


## Esempi

### Determina lo strato dell'oggetto nella mano destra

```vb
# Determina lo strato dell'oggetto nella mano destra
#
# Legge il livello di equipaggiamento effettivo dell'oggetto e lo converte nel nome del livello
# Basic.
#
# String è il nome del livello, ad esempio "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Viene
# restituito il primo nome canonico per il numero del livello, quindi Helmet viene restituito
# come "Hat" e Backpack viene restituito come "Bpack". Livello zero, oggetto sconosciuto o self
# danno "Invalid". Un numero sconosciuto diverso da zero viene formattato come "0xNN". Questa
# non è l'altezza serial, non graphic e non Z.

SUB Main()
    # ObjAtLayer("Rhand") seleziona una voce a destra; 0 significa slot vuoto.
    # GetLayer riceve serial dell'elemento trovato e restituisce la stringa "Rhand".

    # ObjAtLayer("Rhand") seleziona una voce a destra; 0 significa slot vuoto.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjAtLayer("Rhand") seleziona una voce a destra; 0 significa slot vuoto.
- GetLayer riceve serial dell'elemento trovato e restituisce la stringa "Rhand".

### Controlla il nome del livello dello zaino

```vb
# Controlla il nome del livello dello zaino
#
# Legge il livello di equipaggiamento effettivo dell'oggetto e lo converte nel nome del livello
# Basic.
#
# String è il nome del livello, ad esempio "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Viene
# restituito il primo nome canonico per il numero del livello, quindi Helmet viene restituito
# come "Hat" e Backpack viene restituito come "Bpack". Livello zero, oggetto sconosciuto o self
# danno "Invalid". Un numero sconosciuto diverso da zero viene formattato come "0xNN". Questa
# non è l'altezza serial, non graphic e non Z.

SUB Main()
    # id="backpack" — serial dello zaino del personaggio attuale.
    # Viene selezionato il nome canonico Bpack, non l'alias Backpack.

    # id="backpack" — serial dello zaino del personaggio attuale.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id="backpack" — serial dello zaino del personaggio attuale.
- Viene selezionato il nome canonico Bpack, non l'alias Backpack.

### Gestire la mancanza di attrezzature

```vb
# Gestire la mancanza di attrezzature
#
# Legge il livello di equipaggiamento effettivo dell'oggetto e lo converte nel nome del livello
# Basic.
#
# String è il nome del livello, ad esempio "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Viene
# restituito il primo nome canonico per il numero del livello, quindi Helmet viene restituito
# come "Hat" e Backpack viene restituito come "Bpack". Livello zero, oggetto sconosciuto o self
# danno "Invalid". Un numero sconosciuto diverso da zero viene formattato come "0xNN". Questa
# non è l'altezza serial, non graphic e non Z.

SUB Main()
    # lastobject deve essere un alias articolo valido.
    # Invalid significa livello zero. Ciò di per sé non prova la mancanza dell'oggetto: anche
    # l'oggetto nella borsa non è equipaggiato.

    # lastobject deve essere un alias articolo valido.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- lastobject deve essere un alias articolo valido.
- Invalid significa livello zero. Ciò di per sé non prova la mancanza dell'oggetto: anche l'oggetto nella borsa non è equipaggiato.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
