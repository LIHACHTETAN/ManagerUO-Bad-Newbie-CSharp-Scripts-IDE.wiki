# UO.Count

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Esegue una ricerca e riassume le unità degli elementi trovati.

## Sintassi esatta

```text
UO.Count(type:Any) -> Integer
UO.Count(type:Any, color:Any) -> Integer
UO.Count(type:Any, color:Any, container:Any) -> Integer
```

## Parametri

- `type` — Graphic/type di un articolo (ad esempio 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `ObjType` — Graphic/type di un articolo (ad esempio 0x0EED), non serial. -1 o 0xFFFF - qualsiasi type.
- `color` — Articolo Hue; -1 o 0xFFFF: qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è -1.
- `Color` — Articolo Hue; -1 o 0xFFFF: qualsiasi colore. In Count(type) e CountGround(type) il valore predefinito è -1.
- `container` — In Count(type,color,container): my o -1 numerico - tutti gli articoli il cui proprietario principale è self (inclusi equipaggiamento e borse annidate); backpack/serial — il contenuto del contenitore specificato è ricorsivo; UO.Ground(), 0/"0", ground o 1 espliciti - oggetti e Mobile a terra. In CountEx, i numerici -1 e 0xFFFFFFFF indicano anche il terreno e lo specifico serial indica solo il contenuto diretto. CountEx accetta backpack e nomina AddObject; il nome sconosciuto causa un errore di script. Controllare lo serial ricevuto prima di chiamare: un null esplicito seleziona il terreno, non il contenitore mancante.
- `Container` — In Count(type,color,container): my o -1 numerico - tutti gli articoli il cui proprietario principale è self (inclusi equipaggiamento e borse annidate); backpack/serial — il contenuto del contenitore specificato è ricorsivo; UO.Ground(), 0/"0", ground o 1 espliciti - oggetti e Mobile a terra. In CountEx, i numerici -1 e 0xFFFFFFFF indicano anche il terreno e lo specifico serial indica solo il contenuto diretto. CountEx accetta backpack e nomina AddObject; il nome sconosciuto causa un errore di script. Controllare lo serial ricevuto prima di chiamare: un null esplicito seleziona il terreno, non il contenitore mancante.

## Restituisce

Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount, FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

## Comportamento

- Count, con uno o due argomenti, cerca gli oggetti di proprietà di self, inclusi equipaggiamento e borse annidate. CountGround cerca sempre i terreni, incluso Mobile corrispondente, ma escluso self.
- Count(type,color,serial) bypassa i sacchetti nidificati, CountEx(type,color,serial) - solo contenuti diretti. Le restrizioni FindDistance/FindVertical si applicano ai terreni; Ignore viene applicato agli oggetti trovati.
- Il risultato dipende dal contenuto dei contenitori già ricevuti. Non è prevista l'apertura automatica o la richiesta del server per un inventario completo.
- In questo caso Basic CountEx sostituisce il risultato complessivo della ricerca allo stesso modo di Count. Questo è diverso dalla guida di Stealth CountEx in cui vengono ripristinati i campi di ricerca. Salva UO.GetFoundItems() prima del conteggio se il vecchio array ID è ancora necessario.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Count

Esegue una ricerca e riassume le unità degli elementi trovati. Count, con uno o due argomenti, cerca gli oggetti di proprietà di self, inclusi equipaggiamento e borse annidate. CountGround cerca sempre i terreni, incluso Mobile corrispondente, ma escluso self. Count(type,color,serial) bypassa i sacchetti nidificati, CountEx(type,color,serial) - solo contenuti diretti. Le limitazioni FindDistance/FindVertical si applicano al terreno; Ignore si applica agli oggetti trovati. Il risultato dipende dal contenuto dei contenitori già ricevuti. Non è prevista l'apertura automatica o la richiesta del server per un inventario completo. In questo caso, Basic CountEx sostituisce il risultato complessivo della ricerca allo stesso modo di Count. Questo è diverso dalla guida di Stealth CountEx in cui vengono ripristinati i campi di ricerca. Salva UO.GetFoundItems() prima del conteggio se il vecchio array ID è ancora necessario.

```csharp
public int Count(InjectionValue type) 
            => Count(ResolveType(type), -1, -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Count`.

#### 2. Count

Il metodo `Count` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int Count(InjectionValue type, InjectionValue color) 
            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Count`.

#### 3. Count

Il metodo `Count` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)
            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Count`.

#### 4. Count

Il metodo `Count` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Count`.

```csharp
public int Count(int type, int color, int container)
            => bridge.Count(type, color, container);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Count`.

#### 5. Count

Il metodo `Count` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `FindDistance` viene letto o modificato.

```csharp
public int Count(int type, int color, int containerId)
        {
            FindType(type, color, containerId, State.FindDistance, true);
            return _findFullQuantity;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Count`.

Risultato del comando esterno: Integer - la somma di max(1, Amount) degli elementi trovati; ogni Mobile aggiunge 1. 0 nessuna corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount, FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.


## Esempi

### Contare le unità d'oro

```vb
# Contare le unità d'oro
#
# Esegue una ricerca e riassume le unità degli elementi trovati.
#
# Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna
# corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount,
# FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

SUB Main()
    # type=0x0EED, color=-1. Area - zaino; prendere in considerazione la differenza di ricorsività
    # Count/CountEx.
    # Una pila di 1000 darà units=1000, non 1.

    # type=0x0EED, color=-1. Area - zaino; prendere in considerazione la differenza di ricorsività Count/CountEx.
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    UO.Print('Units: ' + STR(units))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type=0x0EED, color=-1. Area - zaino; prendere in considerazione la differenza di ricorsività Count/CountEx.
- Una pila di 1000 darà units=1000, non 1.

### Mostra unità e numero di oggetti separatamente

```vb
# Mostra unità e numero di oggetti separatamente
#
# Esegue una ricerca e riassume le unità degli elementi trovati.
#
# Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna
# corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount,
# FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

SUB Main()
    # FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
    # Due pile di 50 producono 2 items e 100 units.

    # FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    VAR items = UO.FindCount()
    UO.Print(STR(items) + ' items, ' + STR(units) + ' units')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindCount viene letto immediatamente dopo Count, prima di un'altra ricerca.
- Due pile di 50 producono 2 items e 100 units.

### Continuare solo se la quantità è sufficiente

```vb
# Continuare solo se la quantità è sufficiente
#
# Esegue una ricerca e riassume le unità degli elementi trovati.
#
# Integer - la somma di max(1, Amount) degli oggetti trovati; ogni Mobile aggiunge 1. 0 nessuna
# corrispondenza. Questo è il numero di unità, non il numero di pile. FindItem, FindCount,
# FindFullQuantity e GetFoundItems vengono aggiornati contemporaneamente.

SUB Main()
    # 100 è la soglia delle unità in questo esempio.
    # Si tratta di un controllo istantaneo, non di una prenotazione di articoli. Le quantità possono
    # variare tra la revisione e il trasferimento.

    # 100 è la soglia delle unità in questo esempio.
    VAR units = UO.Count(0x0EED, -1, 'backpack')
    IF units >= 100 THEN
        UO.Print('Enough units known to the client')
    ELSE
        UO.Print('Not enough known units')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 100 è la soglia delle unità in questo esempio.
- Si tratta di un controllo istantaneo, non di una prenotazione di articoli. Le quantità possono variare tra la revisione e il trasferimento.

---

[ru](API-UO-Count) · [en](API-UO-Count-en) · [uk](API-UO-Count-uk) · [de](API-UO-Count-de) · [fr](API-UO-Count-fr) · [it](API-UO-Count-it) · [es](API-UO-Count-es) · [zh-tw](API-UO-Count-zh-tw) · [ja](API-UO-Count-ja) · [ko](API-UO-Count-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
