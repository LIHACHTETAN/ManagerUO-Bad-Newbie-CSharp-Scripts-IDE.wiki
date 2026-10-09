# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge il numero ID gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.

## Sintassi esatta

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Parametri

- `ID` — numerico ID gump, che restituisce `UO.GetGumpInfo`.

## Restituisce

`Unit`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.

## Comportamento

- L'elenco viene memorizzato nello stato corrente BASIC runtime. Se ID dello gump corrente corrisponde, il successivo `UO.GetGumpInfo(index)` restituisce un array vuoto. Il comando non chiude gump né modifica l'elenco delle finestre visibili. `UO.ClearGumpsIgnore()` cancella le eccezioni sia per ID che per serial.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Aggiunge il numero ID gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`. Lo stato di `IgnoredGumpIds` viene letto o modificato. L'elenco viene memorizzato nello stato corrente BASIC runtime. Se ID dello gump corrente corrisponde, il successivo `UO.GetGumpInfo(index)` restituisce un array vuoto. Il comando non chiude gump e non modifica l'elenco delle finestre visibili. `UO.ClearGumpsIgnore()` cancella le eccezioni sia per ID che per serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: `Unit`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.


## Esempi

### Escludere gump con ID 123 dal risultato di UO.GetGumpInfo.

```vb
# Escludere gump con ID 123 dal risultato di UO.GetGumpInfo.
#
# Aggiunge il numero ID gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.
#
# `Unit`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.

SUB Main()
    # Escludere gump con ID 123 dal risultato di UO.GetGumpInfo.

    # Escludere gump con ID 123 dal risultato di UO.GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Escludere gump con ID 123 dal risultato di UO.GetGumpInfo.

### Memorizza ID in una variabile prima di aggiungere un'eccezione.

```vb
# Memorizza ID in una variabile prima di aggiungere un'eccezione.
#
# Aggiunge il numero ID gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.
#
# `Unit`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.

SUB Main()
    # Memorizza ID in una variabile prima di aggiungere un'eccezione.

    # Memorizza ID in una variabile prima di aggiungere un'eccezione.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Memorizza ID in una variabile prima di aggiungere un'eccezione.

### Aggiungi un po' di ID; ogni eccezione riguarda GetGumpInfo.

```vb
# Aggiungi un po' di ID; ogni eccezione riguarda GetGumpInfo.
#
# Aggiunge il numero ID gump all'elenco di esclusione locale utilizzato da `UO.GetGumpInfo`.
#
# `Unit`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.

SUB Main()
    # Aggiungi un po' di ID; ogni eccezione riguarda GetGumpInfo.

    # Aggiungi un po' di ID; ogni eccezione riguarda GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Aggiungi un po' di ID; ogni eccezione riguarda GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
