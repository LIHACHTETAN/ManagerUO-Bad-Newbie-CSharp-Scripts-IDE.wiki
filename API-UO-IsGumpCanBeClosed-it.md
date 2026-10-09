# UO.IsGumpCanBeClosed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.

## Sintassi esatta

```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.

## Restituisce

Integer — 1, se la finestra esiste e CanCloseWithRightClick è abilitato; altrimenti 0. Ciò non è dovuto alla chiusura o alla presenza del pulsante Cancel.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- NoClose vieta CloseSimpleGump; la possibilità di inviare ButtonID al server è un'azione separata.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.

Moduli registrati:
```text
UO.IsGumpCanBeClosed(GumpIndex:Any) -> Integer
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
case "isgumpcanbeclosed": return new InjectionValue(bridge.IsGumpCanBeClosed(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. IsGumpCanBeClosed

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

NoClose vieta CloseSimpleGump; la possibilità di inviare ButtonID al server è un'azione separata.

Frammento testato C#:
```csharp
public int IsGumpCanBeClosed(int index) => Invoke(() => ServerGumpsUnsafe().ElementAtOrDefault(index)?.CanCloseWithRightClick == true ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IsGumpCanBeClosed`.

Integer — 1, se la finestra esiste e CanCloseWithRightClick è abilitato; altrimenti 0. Ciò non è dovuto alla chiusura o alla presenza del pulsante Cancel.


## Esempi

### Chiusura condizionale

```vb
# Chiusura condizionale
#
# Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.
#
# Integer — 1, se la finestra esiste e CanCloseWithRightClick è abilitato; altrimenti 0. Questo non è il risultato
# chiusura e mancata presenza del pulsante Cancel.

SUB Main()
    # 0 — indice della finestra. La verifica e la chiusura sono sfide diverse; l'indice può cambiare tra di loro.

    IF UO.IsGumpCanBeClosed(0) THEN
        UO.CloseSimpleGump(0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 — indice della finestra. La verifica e la chiusura sono sfide diverse; l'indice può cambiare tra di loro.

### Mostra divieto di chiusura

```vb
# Mostra divieto di chiusura
#
# Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.
#
# Integer — 1, se la finestra esiste e CanCloseWithRightClick è abilitato; altrimenti 0. Questo non è il risultato
# chiusura e mancata presenza del pulsante Cancel.

SUB Main()
    # closable=0 per una finestra esistente significa il divieto di chiusura, non l'assenza di una finestra.

    IF UO.GetGumpsCount() > 0 THEN
        VAR closable = UO.IsGumpCanBeClosed(0)
        UO.Print(STR(closable))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- closable=0 per una finestra esistente significa il divieto di chiusura, non l'assenza di una finestra.

### Indice non valido

```vb
# Indice non valido
#
# Controlla se è consentita la chiusura locale del gump del server con il tasto destro del mouse.
#
# Integer — 1, se la finestra esiste e CanCloseWithRightClick è abilitato; altrimenti 0. Questo non è il risultato
# chiusura e mancata presenza del pulsante Cancel.

SUB Main()
    # -1 non è valido per questo comando di indice e restituisce 0; questa non è l'ultima selezione della finestra.

    VAR result = UO.IsGumpCanBeClosed(-1)
    UO.Print(STR(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- -1 non è valido per questo comando di indice e restituisce 0; questa non è l'ultima selezione della finestra.

---

[ru](API-UO-IsGumpCanBeClosed) · [en](API-UO-IsGumpCanBeClosed-en) · [uk](API-UO-IsGumpCanBeClosed-uk) · [de](API-UO-IsGumpCanBeClosed-de) · [fr](API-UO-IsGumpCanBeClosed-fr) · [it](API-UO-IsGumpCanBeClosed-it) · [es](API-UO-IsGumpCanBeClosed-es) · [zh-tw](API-UO-IsGumpCanBeClosed-zh-tw) · [ja](API-UO-IsGumpCanBeClosed-ja) · [ko](API-UO-IsGumpCanBeClosed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
