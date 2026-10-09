# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti a terra.

## Sintassi esatta

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## Parametri

- `value` — Valore facoltativo: 0 disabilita, Integer diverso da zero abilita. Senza argomento, lo stato viene solo letto.

## Restituisce

Integer 0/1 - stato attuale dopo l'eventuale registrazione; entrambe le forme restituiscono un numero.

## Comportamento

- MoveItemChecked, quando assegnato a una terra e il flag è attivato, rifiuta la distanza Chebyshev X/Y più delle celle 2 dal carattere. Il controllo non modifica le coordinate e non verifica l'autorizzazione del server al trasferimento. Le assegnazioni dei contenitori non sono limitate a questo flag.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti a terra. Lo stato di `DropCheckCoord` viene letto o modificato. MoveItemChecked, quando assegnato a una terra e il flag è attivato, rifiuta la distanza Chebyshev X/Y più delle celle 2 dal carattere. Il controllo non modifica le coordinate e non verifica l'autorizzazione del server al trasferimento. Le assegnazioni dei contenitori non sono limitate a questo flag.

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: Integer 0/1 - stato attuale dopo l'eventuale registrazione; entrambe le forme restituiscono un numero.


## Esempi

### Leggi la bandiera

```vb
# Leggi la bandiera
#
# Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti
# a terra.
#
# Integer 0/1 - stato attuale dopo l'eventuale registrazione; entrambe le forme restituiscono un
# numero.

SUB Main()
    # Leggi restituisce l'impostazione normalizzata corrente.

    # Leggi restituisce l'impostazione normalizzata corrente.
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Leggi restituisce l'impostazione normalizzata corrente.

### Abilita la protezione del raggio d'azione

```vb
# Abilita la protezione del raggio d'azione
#
# Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti
# a terra.
#
# Integer 0/1 - stato attuale dopo l'eventuale registrazione; entrambe le forme restituiscono un
# numero.

SUB Main()
    # I trasferimenti via terra attraverso MoveItemChecked sono ora limitati a due quadrati.

    # I trasferimenti via terra attraverso MoveItemChecked sono ora limitati a due quadrati.
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I trasferimenti via terra attraverso MoveItemChecked sono ora limitati a due quadrati.

### Ripristina l'impostazione

```vb
# Ripristina l'impostazione
#
# Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti
# a terra.
#
# Integer 0/1 - stato attuale dopo l'eventuale registrazione; entrambe le forme restituiscono un
# numero.

SUB Main()
    # Il valore originale viene salvato e ripristinato in modo esplicito.

    # Il valore originale viene salvato e ripristinato in modo esplicito.
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore originale viene salvato e ripristinato in modo esplicito.

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
