# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce un array ID di elementi del mondo o il contenitore selezionato.

## Sintassi esatta

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## Parametri

- `type` — Il primo argomento del modulo filtrato: graphic/type, -1 o 0xFFFF - qualsiasi. Questo non è serial. Senza tutti gli argomenti, viene utilizzato un modulo separato senza filtri.
- `color` — Hue; -1 predefinito, qualsiasi colore. 0xFFFF accetta anche qualsiasi hue.
- `distance` — Raggio nelle celle secondo X/Y. Un valore negativo o un'assenza utilizzano FindDistance; 0 significa la stessa cella. Per un container, viene controllata la distanza dal container, non il suo X/Y interno.
- `container` — L'impostazione predefinita è terra. ground, numerico 0/1 e loro corde - terra. backpack, my e numerico -1 sono il contenuto diretto dello zaino. Serial/hex-string/alias del contenitore - il suo contenuto diretto; self seleziona gli elementi il ​​cui genitore è un carattere. Un nome sconosciuto e uno zaino mancante danno un array vuoto, non una terra.
- `nearest` — L'impostazione predefinita è FALSE. TRUE ordina per distanza, quindi per serial numerico. Per un contenitore, la distanza per tutti i risultati è la stessa.
- `maxZ` — Differenza di altezza consentita rispetto a self. Un valore negativo o un'assenza utilizzano FindVertical; 0 richiede la stessa altezza. In un contenitore viene presa l'altezza del contenitore stesso.

## Restituisce

Array<Integer> - Articoli serial/ID, non type, coordinate o Amount. Array vuoto senza corrispondenze. GetWorldItems() restituisce tutti gli elementi caricati all'esterno dei contenitori senza Ignore/intervallo/altezza; GetWorldItems(type,...) utilizza i filtri elencati e Ignore. NPC/giocatori non sono inclusi in nessuna forma.

## Comportamento

- Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.
- Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.
- L'immagine FindItem/FindCount/GetFoundItems non cambia. La squadra non apre il contenitore né esamina i sacchi chiusi.
- Per disabilitare le restrizioni, -1 non è sufficiente: è una scelta dell'impostazione corrente, non un raggio infinito. Specificare il distance/maxZ non negativo desiderato oppure utilizzare il modulo senza argomenti per tutti gli oggetti terrestri caricati.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Restituisce un array ID di elementi del mondo o il contenitore selezionato.

Moduli registrati:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Vengono letti i dati già scaricati dal client. Il comando non apre il contenitore, non sposta elementi né scarica oggetti dall'intero server.

Frammento testato C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Array è un array con indici da 0. Salvalo in VAR, controlla GetArrayLength prima di accedere. Gli elementi potrebbero scomparire dal mondo dopo aver scattato una foto: controlla Exists(serial) prima di agire.

Frammento testato C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCompactSearchApi`.

#### 3. GetWorldItems

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

L'immagine FindItem/FindCount/GetFoundItems non cambia. La squadra non apre il contenitore né esamina i sacchi chiusi.

Frammento testato C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetWorldItems`.

#### 4. GetFindVertical

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Per disabilitare le restrizioni, -1 non è sufficiente: è una scelta dell'impostazione corrente, non un raggio infinito. Specificare il distance/maxZ non negativo desiderato oppure utilizzare il modulo senza argomenti per tutti gli oggetti terrestri caricati.

Frammento testato C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetFindVertical`.

Array<Integer> - Articoli serial/ID, non type, coordinate o Amount. Array vuoto senza corrispondenze. GetWorldItems() restituisce tutti gli elementi caricati all'esterno dei contenitori senza Ignore/intervallo/altezza; GetWorldItems(type,...) utilizza i filtri elencati e Ignore. NPC/giocatori non sono inclusi in nessuna forma.


## Esempi

### Conta tutti gli oggetti terrestri caricati

```vb
# Conta tutti gli oggetti terrestri caricati
#
# Restituisce un array ID di elementi del mondo o il contenitore selezionato.
#
# Array<Integer> - Articoli serial/ID, non type, coordinate o Amount. Array vuoto senza
# coincidenze. GetWorldItems() restituisce tutti gli articoli caricati all'esterno dei contenitori senza
# Ignore/portata/altitudine; GetWorldItems(type,...) utilizza i filtri elencati e Ignore.
# NPC/i giocatori non sono inclusi in nessuna forma.

SUB Main()
    # Nessun parametro: modulo speciale senza filtri.
    # Il risultato non indica tutti gli elementi della mappa o del server. Ignore non si applica qui.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun parametro: modulo speciale senza filtri.
- Il risultato non indica tutti gli elementi della mappa o del server. Ignore non si applica qui.

### Trova la pila più vicina del tipo e del colore desiderati

```vb
# Trova la pila più vicina del tipo e del colore desiderati
#
# Restituisce un array ID di elementi del mondo o il contenitore selezionato.
#
# Array<Integer> - Articoli serial/ID, non type, coordinate o Amount. Array vuoto senza
# coincidenze. GetWorldItems() restituisce tutti gli articoli caricati all'esterno dei contenitori senza
# Ignore/portata/altitudine; GetWorldItems(type,...) utilizza i filtri elencati e Ignore.
# NPC/i giocatori non sono inclusi in nessuna forma.

SUB Main()
    # type=0x0EED - oro, color=-1 - qualsiasi; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # La prima voce è l'elemento non ignorabile con la corrispondenza più vicina; la distanza non controlla i muri o
    # disponibilità di trasferimento.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type=0x0EED - oro, color=-1 - qualsiasi; distance=5, container=ground, nearest=TRUE, maxZ=3.
- La prima voce è l'elemento non ignorabile con la corrispondenza più vicina; la distanza non controlla i muri né ostacola l'accessibilità.

### Calcola il contenuto diretto dello zaino

```vb
# Calcola il contenuto diretto dello zaino
#
# Restituisce un array ID di elementi del mondo o il contenitore selezionato.
#
# Array<Integer> - Articoli serial/ID, non type, coordinate o Amount. Array vuoto senza
# coincidenze. GetWorldItems() restituisce tutti gli articoli caricati all'esterno dei contenitori senza
# Ignore/portata/altitudine; GetWorldItems(type,...) utilizza i filtri elencati e Ignore.
# NPC/i giocatori non sono inclusi in nessuna forma.

SUB Main()
    # Qualsiasi type/color; my sceglie uno zaino. La distanza 20 e la differenza Z 255 si riferiscono al contenitore.
    # FALSE conserva l'ordine originale.
    # Vengono contate le linee rette items, non quelle nelle pile o il contenuto dei sacchetti annidati. Senza zaino
    # restituisce vuoto Array.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Qualsiasi type/color; my sceglie uno zaino. La distanza 20 e la differenza Z 255 si riferiscono al contenitore. FALSE mantiene l'ordine originale.
- Vengono contate le linee rette items, non quelle nelle pile o il contenuto dei sacchetti annidati. Senza lo zaino, viene restituito lo Array vuoto.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
