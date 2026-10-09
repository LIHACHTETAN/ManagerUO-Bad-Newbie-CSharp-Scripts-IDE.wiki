# UO.GetParent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il genitore immediato dell'elemento.

## Sintassi esatta

```text
UO.GetParent(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Serial/ID di un oggetto specifico: Integer, stringa decimale/hex o alias stabilito self, backpack, lasttarget, lastobject o nome AddObject. Questo non è graphic/type.

## Restituisce

Integer — serial del proprietario del contenitore/personaggio. Per un oggetto a terra, questo è 0 o -1 (bit 0xFFFFFFFF), a seconda dell'immissione del cliente. Per un oggetto sconosciuto o Mobile - 0. Questo non è graphic del contenitore, non ID dell'oggetto stesso e non il proprietario principale del sacchetto nidificato.

## Comportamento

- Viene letto il campo Container di un elemento locale, senza attraversamento ricorsivo e accesso al server. Controllare Exists prima di interpretare un risultato nullo. Ground utilizza due rappresentazioni valide.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il genitore immediato dell'elemento. In questa fase vengono chiamati `ContainerOf`. Viene letto il campo Container di un elemento locale, senza attraversamento ricorsivo e accesso al server. Controllare Exists prima di interpretare un risultato nullo. Ground utilizza due rappresentazioni valide.

```csharp
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ContainerOf

Il metodo `ContainerOf` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ContainerOf`.

Risultato del comando esterno: Integer - serial del proprietario del contenitore/carattere. Per un oggetto a terra, questo è 0 o -1 (bit 0xFFFFFFFF), a seconda dell'immissione del cliente. Per un oggetto sconosciuto o Mobile - 0. Questo non è graphic del contenitore, non ID dell'oggetto stesso e non il proprietario principale del sacchetto nidificato.


## Esempi

### Scopri il contenitore dell'oggetto

```vb
# Scopri il contenitore dell'oggetto
#
# Legge il genitore immediato dell'elemento.
#
# Integer — serial del proprietario del contenitore/personaggio. Per un oggetto a terra, questo
# è 0 o -1 (bit 0xFFFFFFFF), a seconda dell'immissione del cliente. Per un oggetto sconosciuto o
# Mobile - 0. Questo non è graphic del contenitore, non ID dell'oggetto stesso e non il
# proprietario principale del sacchetto nidificato.

SUB Main()
    # item - serial dello stack trovato. type=0x0EED viene trasmesso solo da FindType.
    # parent denota lo zaino stesso, non il carattere che lo contiene.

    # item - serial dello stack trovato. type=0x0EED viene trasmesso solo da FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.GetParent(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- item - serial dello stack trovato. type=0x0EED viene trasmesso solo da FindType.
- parent denota lo zaino stesso, non il carattere che lo contiene.

### Scopri il proprietario dello zaino

```vb
# Scopri il proprietario dello zaino
#
# Legge il genitore immediato dell'elemento.
#
# Integer — serial del proprietario del contenitore/personaggio. Per un oggetto a terra, questo
# è 0 o -1 (bit 0xFFFFFFFF), a seconda dell'immissione del cliente. Per un oggetto sconosciuto o
# Mobile - 0. Questo non è graphic del contenitore, non ID dell'oggetto stesso e non il
# proprietario principale del sacchetto nidificato.

SUB Main()
    # L'argomento è lo zaino stesso.
    # Il genitore dello zaino equipaggiato sarà il personaggio serial.

    # L'argomento è lo zaino stesso.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.GetParent(bag)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento è lo zaino stesso.
- Il genitore dello zaino equipaggiato sarà il personaggio serial.

### Controlla l'oggetto a terra

```vb
# Controlla l'oggetto a terra
#
# Legge il genitore immediato dell'elemento.
#
# Integer — serial del proprietario del contenitore/personaggio. Per un oggetto a terra, questo
# è 0 o -1 (bit 0xFFFFFFFF), a seconda dell'immissione del cliente. Per un oggetto sconosciuto o
# Mobile - 0. Questo non è graphic del contenitore, non ID dell'oggetto stesso e non il
# proprietario principale del sacchetto nidificato.

SUB Main()
    # GetContent("ground") fornisce gli articoli ID all'esterno dei contenitori.
    # Entrambe le rappresentazioni della terra sono valide. Un genitore nullo senza Exists non è
    # sufficiente per dedurre la posizione di un oggetto.

    # GetContent("ground") fornisce gli articoli ID all'esterno dei contenitori.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.GetParent(item)))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetContent("ground") fornisce gli articoli ID all'esterno dei contenitori.
- Entrambe le rappresentazioni della terra sono valide. Un genitore nullo senza Exists non è sufficiente per dedurre la posizione di un oggetto.

---

[ru](API-UO-GetParent) · [en](API-UO-GetParent-en) · [uk](API-UO-GetParent-uk) · [de](API-UO-GetParent-de) · [fr](API-UO-GetParent-fr) · [it](API-UO-GetParent-it) · [es](API-UO-GetParent-es) · [zh-tw](API-UO-GetParent-zh-tw) · [ja](API-UO-GetParent-ja) · [ko](API-UO-GetParent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
