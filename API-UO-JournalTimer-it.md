# UO.JournalTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo timestamp della riga all'indice corrente senza modificare la voce selezionata.

## Sintassi esatta

```text
UO.JournalTimer(index:Integer) -> Integer
```

## Parametri

- `index` — Obbligatorio Integer è l'indice corrente: 0 indica la riga più recente, 1 indica quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è uno serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Restituisce

Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per la registrazione prima di avviare runtime; -1 per indice/ora non validi. Non si tratta dell'età della registrazione o dei decimi di secondo UO.Timer().

## Comportamento

- Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), poi GetFoundedText/Line*. I valori nulli possono essere dati reali.
- Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Il segno dei millisecondi è un adattamento a Now() di questo runtime.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. JournalTimer

Legge il campo timestamp della riga all'indice corrente senza modificare la voce selezionata.

Moduli registrati:
```text
UO.JournalTimer(index:Integer) -> Integer
```

Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), quindi GetFoundedText/Line*. I valori nulli possono essere dati reali.

Frammento testato C#:
```csharp
public int JournalTimer(int index) => JournalEntryTime(index);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `JournalTimer`.

Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per la registrazione prima di avviare runtime; -1 per indice/ora non validi. Non si tratta dell'età della registrazione o dei decimi di secondo UO.Timer().


## Esempi

### Nuovo campo di immissione

```vb
# Nuovo campo di immissione
#
# Legge il campo timestamp della riga all'indice corrente senza modificare la voce selezionata.
#
# Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per registrare fino a
# lancia runtime; -1 per indice/ora non validi. Questa non è l'età della registrazione e non i decimi di secondo
# UO.Timer().

SUB Main()
    # 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
    # Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per registrare fino a
    # lancia runtime; -1 per indice/ora non validi. Questa non è l'età della registrazione e non i decimi di secondo
    # UO.Timer().

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalTimer(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
- Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per la registrazione prima di avviare runtime; -1 per indice/ora non validi. Non si tratta dell'età della registrazione o dei decimi di secondo UO.Timer().

### Campo post precedente

```vb
# Campo post precedente
#
# Legge il campo timestamp della riga all'indice corrente senza modificare la voce selezionata.
#
# Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per registrare fino a
# lancia runtime; -1 per indice/ora non validi. Questa non è l'età della registrazione e non i decimi di secondo
# UO.Timer().

SUB Main()
    # 1 è la riga precedente, non serial=1.
    # La voce GetFoundedText/Line* selezionata dalla ricerca non cambia.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalTimer(1)
        UO.Print(STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1 è la riga precedente, non serial=1.
- La voce GetFoundedText/Line* selezionata dalla ricerca non cambia.

### Salva il valore prima dell'azione successiva

```vb
# Salva il valore prima dell'azione successiva
#
# Legge il campo timestamp della riga all'indice corrente senza modificare la voce selezionata.
#
# Integer - etichetta discografica in millisecondi dall'inizio di runtime, compatibile con Now(). 0 per registrare fino a
# lancia runtime; -1 per indice/ora non validi. Questa non è l'età della registrazione e non i decimi di secondo
# UO.Timer().

SUB Main()
    # value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
    # Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; potrebbe già essere qualcun altro
    # registrare.

    VAR value = UO.JournalTimer(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
- Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; questa potrebbe già essere un'altra voce.

---

[ru](API-UO-JournalTimer) · [en](API-UO-JournalTimer-en) · [uk](API-UO-JournalTimer-uk) · [de](API-UO-JournalTimer-de) · [fr](API-UO-JournalTimer-fr) · [it](API-UO-JournalTimer-it) · [es](API-UO-JournalTimer-es) · [zh-tw](API-UO-JournalTimer-zh-tw) · [ja](API-UO-JournalTimer-ja) · [ko](API-UO-JournalTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
