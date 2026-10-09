# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa un'istantanea diagnostica di un oggetto noto al client.

## Sintassi esatta

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Parametri

- `object` — serial/collegamento opzionale. Senza argomenti, viene utilizzato bridge.LastTarget.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Il messaggio contiene serial come 0xXXXXXXX, nome, graphic/type, hue e X/Y/Z. I campi vengono letti dal modello locale; un oggetto mancante fornisce un nome vuoto e campi nulli. Il comando non richiede server properties fresco.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Stampa un'istantanea diagnostica di un oggetto noto al client. In questa fase vengono chiamati `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ`. Il messaggio contiene serial come 0xXXXXXXX, nome, graphic/type, hue e X/Y/Z. I campi vengono letti dal modello locale; un oggetto mancante fornisce un nome vuoto e campi nulli. Il comando non richiede server properties fresco.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. GetName

Il metodo `GetName` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetName`.

#### 3. GetGraphics

Il metodo `GetGraphics` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGraphics`.

#### 4. GetColor

Il metodo `GetColor` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetColor`.

#### 5. GetX

Il metodo `GetX` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetX`.

#### 6. GetY

Il metodo `GetY` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetY`.

#### 7. GetZ

Il metodo `GetZ` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetZ`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Istantanea dell'ultimo bersaglio

```vb
# Istantanea dell'ultimo bersaglio
#
# Stampa un'istantanea diagnostica di un oggetto noto al client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Un argomento mancante significa LastTarget.

    # Un argomento mancante significa LastTarget.
    UO.Dump()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un argomento mancante significa LastTarget.

### Autoscatto

```vb
# Autoscatto
#
# Stampa un'istantanea diagnostica di un oggetto noto al client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Tutti i campi sono specifici per il tuo personaggio.

    # Tutti i campi sono specifici per il tuo personaggio.
    UO.Dump('self')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Tutti i campi sono specifici per il tuo personaggio.

### Istantanea dell'oggetto verificato

```vb
# Istantanea dell'oggetto verificato
#
# Stampa un'istantanea diagnostica di un oggetto noto al client.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il controllo Exists separa un modello mancante da un oggetto con zero campi.

    # Il controllo Exists separa un modello mancante da un oggetto con zero campi.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo Exists separa un modello mancante da un oggetto con zero campi.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
