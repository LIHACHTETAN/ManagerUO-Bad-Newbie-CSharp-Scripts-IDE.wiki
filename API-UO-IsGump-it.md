# UO.IsGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla se c'è almeno un server gump attivo.

## Sintassi esatta

```text
UO.IsGump() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — 1, se la lista non è vuota; 0 se vuoto. Questo è un segno di disponibilità, non il numero di finestre.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Controlla se c'è almeno un server gump attivo.

Moduli registrati:
```text
UO.IsGump() -> Integer
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
case "isgump": return new InjectionValue(bridge.GetGumpCount() > 0 ? 1 : 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetGumpCount

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpCount`.

Integer — 1, se la lista non è vuota; 0 se vuoto. Questo è un segno di disponibilità, non il numero di finestre.


## Esempi

### Lettura condizionale

```vb
# Lettura condizionale
#
# Controlla se c'è almeno un server gump attivo.
#
# Integer — 1, se la lista non è vuota; 0 se vuoto. Questo è un segno di disponibilità, non il numero di finestre.

SUB Main()
    # Non ci sono argomenti. GetGumpInfo(0) legge il primo elemento e può restituire un array vuoto se la finestra
    # già chiuso.

    IF UO.IsGump() THEN
        VAR info = UO.GetGumpInfo(0)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. GetGumpInfo(0) legge il primo elemento e può restituire un array vuoto se la finestra è già stata chiusa.

### Distinguere tra quantità e disponibilità

```vb
# Distinguere tra quantità e disponibilità
#
# Controlla se c'è almeno un server gump attivo.
#
# Integer — 1, se la lista non è vuota; 0 se vuoto. Questo è un segno di disponibilità, non il numero di finestre.

SUB Main()
    # Con tre finestre stabili present=1, count=3.

    VAR present = UO.IsGump()
    VAR count = UO.GetGumpsCount()
    UO.Print(STR(present) + '/' + STR(count))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Con tre finestre stabili present=1, count=3.

### Attesa limitata

```vb
# Attesa limitata
#
# Controlla se c'è almeno un server gump attivo.
#
# Integer — 1, se la lista non è vuota; 0 se vuoto. Questo è un segno di disponibilità, non il numero di finestre.

SUB Main()
    # Attendere non più di circa 3000 ms, controllare ogni 50 ms. Lo spettacolo present finale
    # stato dopo l'attesa.

    VAR started = Now()
    WHILE UO.IsGump() = 0 AND Now() - started < 3000
        WAIT(50)
    WEND
    VAR present = UO.IsGump()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Attendere non più di circa 3000 ms, controllare ogni 50 ms. L'ultimo present mostra lo stato dopo l'attesa.

---

[ru](API-UO-IsGump) · [en](API-UO-IsGump-en) · [uk](API-UO-IsGump-uk) · [de](API-UO-IsGump-de) · [fr](API-UO-IsGump-fr) · [it](API-UO-IsGump-it) · [es](API-UO-IsGump-es) · [zh-tw](API-UO-IsGump-zh-tw) · [ja](API-UO-IsGump-ja) · [ko](API-UO-IsGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
