# UO.GetFoundedTextIndex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.

## Sintassi esatta

```text
UO.GetFoundedTextIndex() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer è l'indice corrente di 0 (riga più recente). -1 significa che non c'è scelta o che la voce selezionata è già stata cancellata/sfrattata. Questo non è il risultato di InJournal: non è necessario sottrarre 1 dall'indice.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- L'indice viene ricalcolato in base all'identità del record. Nuovi messaggi lo aumentano. Il vecchio indice memorizzato non è permanente ID; GetFoundedText è più sicuro per il testo.
- Directory primaria:  ; l'ordine dell'indice è adattato a Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633 .

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetFoundedTextIndex

Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituisce -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. L'indice viene ricalcolato in base all'identità del record. Nuovi messaggi lo aumentano. Il vecchio indice salvato non è permanente ID; GetFoundedText è più sicuro per il testo. Directory primaria:  ; l'ordine dell'indice è adattato a Basic: https://forum.yoko.com.ua/viewtopic.php?p=27633.

```csharp
public int GetFoundedTextIndex() => selectedJournalEntry != null && bridge is IApiJournalReader reader
            ? reader.FindJournalEntryIndex(selectedJournalEntry.Identity) : foundedTextIndex;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetFoundedTextIndex`.

Risultato del comando esterno: Integer - indice corrente da 0 (riga più recente). -1 significa che non c'è scelta o che la voce selezionata è già stata cancellata/sfrattata. Questo non è il risultato di InJournal: non è necessario sottrarre 1 dall'indice.


## Esempi

### Indice del record trovato

```vb
# Indice del record trovato
#
# Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
#
# Integer è l'indice corrente di 0 (riga più recente). -1 significa che non c'è scelta o che la
# voce selezionata è già stata cancellata/sfrattata. Questo non è il risultato di InJournal: non
# è necessario sottrarre 1 dall'indice.

SUB Main()
    # Getter senza argomenti legge la selezione dello script corrente. 0 - nuova riga, -1 - nessuna
    # riga nel buffer corrente.
    # Il testo viene preso dalla voce salvata in modo che nuovi messaggi non lo sostituiscano.

    # Getter senza argomenti legge la selezione dello script corrente. 0 - nuova riga, -1 - nessuna riga nel buffer corrente.
    IF UO.InJournal('notice') > 0 THEN
        VAR index = UO.GetFoundedTextIndex()
        VAR text = UO.GetFoundedText()
        UO.Print(STR(index) + ': ' + text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Getter senza argomenti legge la selezione dello script corrente. 0 - nuova riga, -1 - nessuna riga nel buffer corrente.
- Il testo viene preso dalla voce salvata in modo che nuovi messaggi non lo sostituiscano.

### Controlla la lettura in avanti

```vb
# Controlla la lettura in avanti
#
# Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
#
# Integer è l'indice corrente di 0 (riga più recente). -1 significa che non c'è scelta o che la
# voce selezionata è già stata cancellata/sfrattata. Questo non è il risultato di InJournal: non
# è necessario sottrarre 1 dall'indice.

SUB Main()
    # Journal(0) seleziona l'ultima voce; il controllo esclude un log vuoto.
    # Per una voce valida è consentito un text vuoto.

    # Journal(0) seleziona l'ultima voce; il controllo esclude un log vuoto.
    VAR text = UO.Journal(0)
    IF UO.GetFoundedTextIndex() >= 0 THEN
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Journal(0) seleziona l'ultima voce; il controllo esclude un log vuoto.
- Per una voce valida è consentito un text vuoto.

### Aggiorna l'indice dopo l'attesa

```vb
# Aggiorna l'indice dopo l'attesa
#
# Restituisce l'indice corrente della voce selezionata, se è ancora memorizzato nel registro.
#
# Integer è l'indice corrente di 0 (riga più recente). -1 significa che non c'è scelta o che la
# voce selezionata è già stata cancellata/sfrattata. Questo non è il risultato di InJournal: non
# è necessario sottrarre 1 dall'indice.

SUB Main()
    # L'attesa 100 ms consente l'arrivo di nuovi messaggi. after trova di nuovo la stessa voce.
    # after può aumentare o diventare -1 una volta rimosso; GetFoundedText contiene ancora il testo
    # salvato.

    # L'attesa 100 ms consente l'arrivo di nuovi messaggi. after trova di nuovo la stessa voce.
    IF UO.InJournal('needle') > 0 THEN
        VAR before = UO.GetFoundedTextIndex()
        UO.Wait(100)
        VAR after = UO.GetFoundedTextIndex()
        UO.Print(STR(before) + ' -> ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'attesa 100 ms consente l'arrivo di nuovi messaggi. after trova di nuovo la stessa voce.
- after può aumentare o diventare -1 una volta rimosso; GetFoundedText contiene ancora il testo salvato.

---

[ru](API-UO-GetFoundedTextIndex) · [en](API-UO-GetFoundedTextIndex-en) · [uk](API-UO-GetFoundedTextIndex-uk) · [de](API-UO-GetFoundedTextIndex-de) · [fr](API-UO-GetFoundedTextIndex-fr) · [it](API-UO-GetFoundedTextIndex-it) · [es](API-UO-GetFoundedTextIndex-es) · [zh-tw](API-UO-GetFoundedTextIndex-zh-tw) · [ja](API-UO-GetFoundedTextIndex-ja) · [ko](API-UO-GetFoundedTextIndex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
