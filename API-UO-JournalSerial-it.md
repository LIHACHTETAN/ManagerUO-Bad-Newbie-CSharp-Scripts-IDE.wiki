# UO.JournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.

## Sintassi esatta

```text
UO.JournalSerial(index:Integer) -> String
```

## Parametri

- `index` — Obbligatorio Integer è l'indice corrente: 0 indica la riga più recente, 1 indica quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è uno serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Restituisce

String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

## Comportamento

- Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), poi GetFoundedText/Line*. I valori nulli possono essere dati reali.
- Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Il segno dei millisecondi è un adattamento a Now() di questo runtime.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. JournalSerial

Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.

Moduli registrati:
```text
UO.JournalSerial(index:Integer) -> String
```

Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), quindi GetFoundedText/Line*. I valori nulli possono essere dati reali.

Frammento testato C#:
```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `JournalSerial`.

#### 2. JournalSerial

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. Il segno dei millisecondi è un adattamento a Now() di questo runtime.

Frammento verificato C#:
```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `JournalSerial`.

String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.


## Esempi

### Nuovo campo di immissione

```vb
# Nuovo campo di immissione
#
# Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
#
# String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

SUB Main()
    # 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
    # String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalSerial(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
- String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

### Campo post precedente

```vb
# Campo post precedente
#
# Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
#
# String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

SUB Main()
    # 1 è la riga precedente, non serial=1.
    # La voce GetFoundedText/Line* selezionata dalla ricerca non cambia.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalSerial(1)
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
# Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.
#
# String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

SUB Main()
    # value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
    # Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; potrebbe già essere qualcun altro
    # registrare.

    VAR value = UO.JournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
- Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; questa potrebbe già essere un'altra voce.

---

[ru](API-UO-JournalSerial) · [en](API-UO-JournalSerial-en) · [uk](API-UO-JournalSerial-uk) · [de](API-UO-JournalSerial-de) · [fr](API-UO-JournalSerial-fr) · [it](API-UO-JournalSerial-it) · [es](API-UO-JournalSerial-es) · [zh-tw](API-UO-JournalSerial-zh-tw) · [ja](API-UO-JournalSerial-ja) · [ko](API-UO-JournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
