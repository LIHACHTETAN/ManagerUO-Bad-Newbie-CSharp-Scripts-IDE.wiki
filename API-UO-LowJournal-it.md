# UO.LowJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce l'indice di log minimo disponibile.

## Sintassi esatta

```text
UO.LowJournal() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer - 0 per un giornale non vuoto, -1 per uno vuoto. In Basic, l'indice 0 è la riga più recente, l'indice massimo è la riga più vecchia. Questo è il limite dell'indice, non il numero di corrispondenze.

## Comportamento

- Nuovi messaggi e pulizia cambiano i confini. L'ordine qui è Journal(0) dal nuovo record al vecchio.
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Restituisce l'indice di log minimo disponibile.

Moduli registrati:
```text
UO.LowJournal() -> Any
```

Nuovi messaggi e pulizia cambiano i confini. L'ordine qui è Journal(0) dal nuovo record al vecchio.

Frammento testato C#:
```csharp
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. JournalEntryCount

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory principale: 

Frammento testato C#:
```csharp
public int JournalEntryCount() => Invoke(() => JournalManager.Entries.Count);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `JournalEntryCount`.

Integer - 0 per un giornale non vuoto, -1 per uno vuoto. In Basic, l'indice 0 è la riga più recente, l'indice massimo è la riga più vecchia. Questo è il limite dell'indice, non il numero di corrispondenze.


## Esempi

### Controlla le voci

```vb
# Controlla le voci
#
# Restituisce l'indice di log minimo disponibile.
#
# Integer - 0 per un giornale non vuoto, -1 per uno vuoto. In Basic, l'indice 0 è la riga più recente,
# indice massimo - più vecchio. Questo è il limite dell'indice, non il numero di corrispondenze.

SUB Main()
    # Un limite negativo indica un buffer vuoto.
    # Se il buffer non è vuoto, Journal(0) legge una nuova voce.

    IF UO.LowJournal() >= 0 THEN
        VAR text = UO.Journal(0)
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un limite negativo indica un buffer vuoto.
- Se il buffer non è vuoto, Journal(0) legge una nuova voce.

### Numero di linee disponibili

```vb
# Numero di linee disponibili
#
# Restituisce l'indice di log minimo disponibile.
#
# Integer - 0 per un giornale non vuoto, -1 per uno vuoto. In Basic, l'indice 0 è la riga più recente,
# indice massimo - più vecchio. Questo è il limite dell'indice, non il numero di corrispondenze.

SUB Main()
    # HighJournal=-1 quando il giornale è vuoto, quindi total=0. LowJournal descrive il limite inferiore, no
    # numero di righe.
    # Questo è il numero totale di righe archiviate localmente; LineCount si riferisce all'ultima ricerca.

    VAR total = UO.HighJournal() + 1
    UO.Print('Rows: ' + STR(total))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- HighJournal=-1 quando il giornale è vuoto, quindi total=0. LowJournal descrive il limite inferiore, non il numero di righe.
- Questo è il numero totale di righe archiviate localmente; LineCount si riferisce all'ultima ricerca.

### Leggi la riga sul confine

```vb
# Leggi la riga sul confine
#
# Restituisce l'indice di log minimo disponibile.
#
# Integer - 0 per un giornale non vuoto, -1 per uno vuoto. In Basic, l'indice 0 è la riga più recente,
# indice massimo - più vecchio. Questo è il limite dell'indice, non il numero di corrispondenze.

SUB Main()
    # index viene trasferito direttamente a Journal, senza sottrarre uno.
    # L'indice potrebbe spostarsi con i messaggi in arrivo; Il buffer non viene congelato tra le chiamate.

    VAR index = UO.LowJournal()
    IF index >= 0 THEN
        VAR text = UO.Journal(index)
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- index viene trasferito direttamente a Journal, senza sottrarre uno.
- L'indice potrebbe spostarsi con i messaggi in arrivo; Il buffer non viene congelato tra le chiamate.

---

[ru](API-UO-LowJournal) · [en](API-UO-LowJournal-en) · [uk](API-UO-LowJournal-uk) · [de](API-UO-LowJournal-de) · [fr](API-UO-LowJournal-fr) · [it](API-UO-LowJournal-it) · [es](API-UO-LowJournal-es) · [zh-tw](API-UO-LowJournal-zh-tw) · [ja](API-UO-LowJournal-ja) · [ko](API-UO-LowJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
