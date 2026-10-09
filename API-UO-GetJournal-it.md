# UO.GetJournal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il testo della riga all'indice corrente e seleziona questa voce per GetFoundedText/Line*.

## Sintassi esatta

```text
UO.GetJournal(index:Integer) -> String
```

## Parametri

- `index` — Obbligatorio Integer è l'indice corrente: 0 indica la riga più recente, 1 indica quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è uno serial, non una variante ID del modello e non un risultato positivo di InJournal.
- `StringIndex` — Obbligatorio Integer è l'indice corrente: 0 indica la riga più recente, 1 indica quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è uno serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Restituisce

String - testo della riga o una riga vuota se l'indice non è corretto/il giornale è vuoto. Una riga esistente può anche avere testo vuoto: dopo aver letto LineIndex >= 0 conferma che la voce è stata selezionata. Non è il numero di righe.

## Comportamento

- Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione.
- La lettura diretta ripristina le alternative ID; GetFoundedTextID/FoundedParamId dopo aver dato 0. Journal stesso non ricalcola LineCount.
- Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetJournalText

Legge il testo della riga all'indice corrente e seleziona questa voce per GetFoundedText/Line*. Cerca e Journal/GetJournal/LastJournalMessage salvano il testo e i campi di un record nello script corrente. I nuovi messaggi non sostituiscono questi campi. Se un record viene eliminato da un giornale limitato, i campi conservati rimangono, ma LineIndex/GetFoundedTextIndex restituiscono -1. La successiva ricerca o lettura seleziona un'altra voce; una ricerca non riuscita, un indice non valido e la cancellazione tramite questo script reimpostano la selezione. La lettura diretta ripristina le alternative ID; GetFoundedTextID/FoundedParamId dopo aver dato 0. Journal stesso non ricalcola LineCount. Directory primarie: https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

```csharp
public string GetJournalText(int index)
        {
            SelectJournalEntry(ReadJournalSnapshot(index));
            return selectedJournalEntry?.Text ?? string.Empty;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetJournalText`.

Risultato del comando esterno: String - testo della riga o una riga vuota se l'indice non è corretto/log vuoto. Una riga esistente può anche avere testo vuoto: dopo aver letto LineIndex >= 0 conferma che la voce è stata selezionata. Non è il numero di righe.


## Esempi

### L'ultima riga e il suo autore

```vb
# L'ultima riga e il suo autore
#
# Legge il testo della riga all'indice corrente e seleziona questa voce per
# GetFoundedText/Line*.
#
# String - testo della riga o una riga vuota se l'indice non è corretto/il giornale è vuoto. Una
# riga esistente può anche avere testo vuoto: dopo aver letto LineIndex >= 0 conferma che la
# voce è stata selezionata. Non è il numero di righe.

SUB Main()
    # 0 è la linea più recente. Innanzitutto vengono letti il ​​testo e l'autore, quindi viene
    # visualizzato il risultato.
    # Print può aggiungere un messaggio; salvato text/author si riferiscono alla voce
    # precedentemente selezionata.

    # 0 è la linea più recente. Innanzitutto vengono letti il ​​testo e l'autore, quindi viene visualizzato il risultato.
    VAR text = UO.GetJournal(0)
    VAR author = UO.LineName()
    UO.Print(author + ': ' + text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è la linea più recente. Innanzitutto vengono letti il ​​testo e l'autore, quindi viene visualizzato il risultato.
- Print può aggiungere un messaggio; salvato text/author si riferiscono alla voce precedentemente selezionata.

### Riga precedente se esiste

```vb
# Riga precedente se esiste
#
# Legge il testo della riga all'indice corrente e seleziona questa voce per
# GetFoundedText/Line*.
#
# String - testo della riga o una riga vuota se l'indice non è corretto/il giornale è vuoto. Una
# riga esistente può anche avere testo vuoto: dopo aver letto LineIndex >= 0 conferma che la
# voce è stata selezionata. Non è il numero di righe.

SUB Main()
    # 1 è la voce precedente, HighJournal è l'indice massimo disponibile.
    # Il registro potrebbe cambiare tra una chiamata e l'altra. Per i dati di riga già trovati,
    # utilizzare GetFoundedText.

    # 1 è la voce precedente, HighJournal è l'indice massimo disponibile.
    IF UO.HighJournal() >= 1 THEN
        VAR text = UO.GetJournal(1)
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1 è la voce precedente, HighJournal è l'indice massimo disponibile.
- Il registro potrebbe cambiare tra una chiamata e l'altra. Per i dati di riga già trovati, utilizzare GetFoundedText.

### Distinguere tra testo vuoto e senza riga

```vb
# Distinguere tra testo vuoto e senza riga
#
# Legge il testo della riga all'indice corrente e seleziona questa voce per
# GetFoundedText/Line*.
#
# String - testo della riga o una riga vuota se l'indice non è corretto/il giornale è vuoto. Una
# riga esistente può anche avere testo vuoto: dopo aver letto LineIndex >= 0 conferma che la
# voce è stata selezionata. Non è il numero di righe.

SUB Main()
    # LineIndex=-1 significa che la voce selezionata è mancante/eliminata. Len(text)=0 di per sé non
    # significa questo.
    # Memorizzare il risultato del test finché l'output diagnostico non viene aggiunto al registro.

    # LineIndex=-1 significa che la voce selezionata è mancante/eliminata. Len(text)=0 di per sé non significa questo.
    VAR text = UO.GetJournal(0)
    VAR index = UO.LineIndex()
    IF index < 0 THEN
        UO.Print('No record')
    ELSE
        UO.Print('Text length: ' + STR(Len(text)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- LineIndex=-1 significa che la voce selezionata è mancante/eliminata. Len(text)=0 di per sé non significa questo.
- Memorizzare il risultato del test finché l'output diagnostico non viene aggiunto al registro.

---

[ru](API-UO-GetJournal) · [en](API-UO-GetJournal-en) · [uk](API-UO-GetJournal-uk) · [de](API-UO-GetJournal-de) · [fr](API-UO-GetJournal-fr) · [it](API-UO-GetJournal-it) · [es](API-UO-GetJournal-es) · [zh-tw](API-UO-GetJournal-zh-tw) · [ja](API-UO-GetJournal-ja) · [ko](API-UO-GetJournal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
