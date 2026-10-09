# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge serial gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.

## Sintassi esatta

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Parametri

- `Serial` — numerico serial gump, che restituisce `UO.GetGumpInfo`.

## Restituisce

`Unit`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.

## Comportamento

- L'elenco viene memorizzato nello stato corrente BASIC runtime. Se serial dello gump corrente corrisponde, il successivo `UO.GetGumpInfo(index)` restituisce un array vuoto. Il comando non chiude gump né modifica l'elenco delle finestre visibili. `UO.ClearGumpsIgnore()` cancella le eccezioni sia per serial che per ID.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Aggiunge serial gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`. Lo stato di `IgnoredGumpSerials` viene letto o modificato. L'elenco viene memorizzato nello stato corrente BASIC runtime. Se serial dello gump corrente corrisponde, il successivo `UO.GetGumpInfo(index)` restituisce un array vuoto. Il comando non chiude gump e non modifica l'elenco delle finestre visibili. `UO.ClearGumpsIgnore()` cancella le eccezioni sia per serial che per ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: `Unit`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.


## Esempi

### Escludere gump con serial 1073741824 dal risultato di UO.GetGumpInfo.

```vb
# Escludere gump con serial 1073741824 dal risultato di UO.GetGumpInfo.
#
# Aggiunge serial gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.
#
# `Unit`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.

SUB Main()
    # Escludere gump con serial 1073741824 dal risultato di UO.GetGumpInfo.

    # Escludere gump con serial 1073741824 dal risultato di UO.GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Escludere gump con serial 1073741824 dal risultato di UO.GetGumpInfo.

### Passa serial dalla variabile.

```vb
# Passa serial dalla variabile.
#
# Aggiunge serial gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.
#
# `Unit`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.

SUB Main()
    # Passa serial dalla variabile.

    # Passa serial dalla variabile.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Passa serial dalla variabile.

### Escludere due serial gump dall'emissione di GetGumpInfo.

```vb
# Escludere due serial gump dall'emissione di GetGumpInfo.
#
# Aggiunge serial gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.
#
# `Unit`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.

SUB Main()
    # Escludere due serial gump dall'emissione di GetGumpInfo.

    # Escludere due serial gump dall'emissione di GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Escludere due serial gump dall'emissione di GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
