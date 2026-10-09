# UO.LineCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il numero di righe corrispondenti dall'ultima ricerca.

## Sintassi esatta

```text
UO.LineCount() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer è il numero di record corrispondenti nell'ultima area selezionata. 0 se non ci sono corrispondenze; con newestOnly=TRUE non più di 1. Questo non è il numero di righe nell'intero log, né il numero di occorrenze di una sottostringa in un messaggio, né la posizione del testo trovato.

## Comportamento

- La ricerca prende in considerazione limite, tempo, serial, hue e SetJournalLine ad argomento singolo. Direct Journal/GetJournal non ricalcola il contatore. La pulizia lo ripristina. Il contatore appartiene al bridge dello script corrente.
- Directory principale: 

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge il numero di righe corrispondenti dall'ultima ricerca.

Moduli registrati:
```text
UO.LineCount() -> Any
```

La ricerca prende in considerazione limite, tempo, serial, hue e SetJournalLine ad argomento singolo. Diretto Journal/GetJournal non ricalcola il contatore. La pulizia lo ripristina. Il contatore appartiene al bridge dello script corrente.

Frammento testato C#:
```csharp
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. JournalMatchCount

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory principale: 

Frammento testato C#:
```csharp
public int JournalMatchCount() => _journalMatchCount;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `JournalMatchCount`.

Integer è il numero di record corrispondenti nell'ultima area selezionata. 0 se non ci sono corrispondenze; con newestOnly=TRUE non più di 1. Questo non è il numero di righe nell'intero log, né il numero di occorrenze di una sottostringa in un messaggio, né la posizione del testo trovato.


## Esempi

### Tutte le partite

```vb
# Tutte le partite
#
# Legge il numero di righe corrispondenti dall'ultima ricerca.
#
# Integer è il numero di record corrispondenti nell'ultima area selezionata. 0 in assenza
# coincidenze; con newestOnly=TRUE non più di 1. Questo non è il numero di righe dell'intero registro, né il numero
# occorrenze della sottostringa in un messaggio e non la posizione del testo trovato.

SUB Main()
    # Cerca senza limiti e registrati. Vengono contate le righe, non il numero di ore all'interno della riga.
    # result - posizione più 1; matches - quantità separata.

    VAR result = UO.InJournal('ore', -1)
    VAR matches = UO.LineCount()
    UO.Print(STR(matches))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cerca senza limiti e registrati. Vengono contate le righe, non il numero di ore all'interno della riga.
- result - posizione più 1; matches - quantità separata.

### Corrispondenze tra le ultime dieci righe

```vb
# Corrispondenze tra le ultime dieci righe
#
# Legge il numero di righe corrispondenti dall'ultima ricerca.
#
# Integer è il numero di record corrispondenti nell'ultima area selezionata. 0 in assenza
# coincidenze; con newestOnly=TRUE non più di 1. Questo non è il numero di righe dell'intero registro, né il numero
# occorrenze della sottostringa in un messaggio e non la posizione del testo trovato.

SUB Main()
    # 10 — numero massimo di linee da controllare; viene preso in considerazione il caso.
    # Il numero può variare da 0 a 10, anche se ci sono molte più corrispondenze più vecchie.

    VAR result = UO.InJournal('ore', 10)
    UO.Print(STR(UO.LineCount()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 10 — numero massimo di linee da controllare; viene preso in considerazione il caso.
- Il numero può variare da 0 a 10, anche se ci sono molte più corrispondenze più vecchie.

### Ricerca di fine anticipata

```vb
# Ricerca di fine anticipata
#
# Legge il numero di righe corrispondenti dall'ultima ricerca.
#
# Integer è il numero di record corrispondenti nell'ultima area selezionata. 0 in assenza
# coincidenze; con newestOnly=TRUE non più di 1. Questo non è il numero di righe dell'intero registro, né il numero
# occorrenze della sottostringa in un messaggio e non la posizione del testo trovato.

SUB Main()
    # serial/color=-1, ora=0/0 - i filtri sono disabilitati. TRUE ferma la ricerca al primo adatto
    # linea.
    # checkedMatches è uguale a 0 o 1 e non indica il numero totale di corrispondenze nell'intero registro.

    VAR result = UO.InJournal('ore', -1, -1, 0, 0, TRUE, FALSE)
    VAR checkedMatches = UO.LineCount()
    UO.Print(STR(checkedMatches))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- serial/color=-1, ora=0/0 - i filtri sono disabilitati. TRUE interrompe la ricerca alla prima riga corrispondente.
- checkedMatches è uguale a 0 o 1 e non indica il numero totale di corrispondenze nell'intero registro.

---

[ru](API-UO-LineCount) · [en](API-UO-LineCount-en) · [uk](API-UO-LineCount-uk) · [de](API-UO-LineCount-de) · [fr](API-UO-LineCount-fr) · [it](API-UO-LineCount-it) · [es](API-UO-LineCount-es) · [zh-tw](API-UO-LineCount-zh-tw) · [ja](API-UO-LineCount-ja) · [ko](API-UO-LineCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
