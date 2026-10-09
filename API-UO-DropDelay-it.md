# UO.DropDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o modifica il ritardo GrabDelay runtime utilizzato dai trasferimenti di articoli.

## Sintassi esatta

```text
UO.DropDelay() -> Any
UO.DropDelay(value:Any) -> Any
```

## Parametri

- `value` — Ritardo opzionale in millisecondi; bridge limita a 50..10000.

## Restituisce

Senza argomento Integer con l'attuale GrabDelay. Il modulo di immissione restituisce Unit, sebbene i metadati di entrambi i moduli contengano Any.

## Comportamento

- SetDropDelay e GetDropDelay utilizzano State.GrabDelay. L'impostazione specifica il ritardo dei trasferimenti da parte del client, anziché la conferma del loro completamento da parte del server.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge o modifica il ritardo GrabDelay runtime utilizzato dai trasferimenti di articoli. In questa fase vengono chiamati `SetDropDelay`, `GetDropDelay`. SetDropDelay e GetDropDelay utilizzano State.GrabDelay. L'impostazione specifica il ritardo dei trasferimenti da parte del client, anziché la conferma del loro completamento da parte del server.

```csharp
case "dropdelay":
                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }
                    return new InjectionValue(bridge.GetDropDelay());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetDropDelay

Il metodo `SetDropDelay` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `GrabDelay` viene letto o modificato.

```csharp
public void SetDropDelay(int value) => State.GrabDelay = Math.Clamp(value, 50, 10_000);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetDropDelay`.

#### 3. GetDropDelay

Il metodo `GetDropDelay` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. Lo stato di `GrabDelay` viene letto o modificato.

```csharp
public int GetDropDelay() => State.GrabDelay;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetDropDelay`.

Risultato del comando esterno: senza argomento Integer con GrabDelay corrente. Il modulo di immissione restituisce Unit, sebbene i metadati di entrambi i moduli contengano Any.


## Esempi

### Leggi ritardo

```vb
# Leggi ritardo
#
# Legge o modifica il ritardo GrabDelay runtime utilizzato dai trasferimenti di articoli.
#
# Senza argomento Integer con l'attuale GrabDelay. Il modulo di immissione restituisce Unit,
# sebbene i metadati di entrambi i moduli contengano Any.

SUB Main()
    # La lettura restituisce millisecondi.

    # La lettura restituisce millisecondi.
    VAR ms = UO.DropDelay()
    UO.Print(STR(ms))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La lettura restituisce millisecondi.

### Imposta il ritardo

```vb
# Imposta il ritardo
#
# Legge o modifica il ritardo GrabDelay runtime utilizzato dai trasferimenti di articoli.
#
# Senza argomento Integer con l'attuale GrabDelay. Il modulo di immissione restituisce Unit,
# sebbene i metadati di entrambi i moduli contengano Any.

SUB Main()
    # La voce imposta 250 ms.

    # La voce imposta 250 ms.
    UO.DropDelay(250)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La voce imposta 250 ms.

### Bordo inferiore

```vb
# Bordo inferiore
#
# Legge o modifica il ritardo GrabDelay runtime utilizzato dai trasferimenti di articoli.
#
# Senza argomento Integer con l'attuale GrabDelay. Il modulo di immissione restituisce Unit,
# sebbene i metadati di entrambi i moduli contengano Any.

SUB Main()
    # Lo zero è limitato a 50 ms, dopodiché viene ripristinato il valore precedente.

    # Lo zero è limitato a 50 ms, dopodiché viene ripristinato il valore precedente.
    VAR previous = UO.DropDelay()
    UO.DropDelay(0)
    UO.Print(STR(UO.DropDelay()))
    UO.DropDelay(previous)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo zero è limitato a 50 ms, dopodiché viene ripristinato il valore precedente.

---

[ru](API-UO-DropDelay) · [en](API-UO-DropDelay-en) · [uk](API-UO-DropDelay-uk) · [de](API-UO-DropDelay-de) · [fr](API-UO-DropDelay-fr) · [it](API-UO-DropDelay-it) · [es](API-UO-DropDelay-es) · [zh-tw](API-UO-DropDelay-zh-tw) · [ja](API-UO-DropDelay-ja) · [ko](API-UO-DropDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
