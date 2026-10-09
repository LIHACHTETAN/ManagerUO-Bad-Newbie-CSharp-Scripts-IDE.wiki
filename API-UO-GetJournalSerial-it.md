# UO.GetJournalSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata.

## Sintassi esatta

```text
UO.GetJournalSerial(index:Integer) -> String
```

## Parametri

- `index` — Obbligatorio Integer è l'indice corrente: 0 indica la riga più recente, 1 indica quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è uno serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Restituisce

String - serial dell'autore come 0x00001234; se l'indice 0x00000000 non è corretto.

## Comportamento

- Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), poi GetFoundedText/Line*. I valori nulli possono essere dati reali.
- Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Il segno dei millisecondi è un adattamento a Now() di questo runtime.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. JournalSerial

Legge il campo serial della riga all'indice corrente senza modificare la voce selezionata. In questa fase vengono chiamati `JournalSerial`. Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), quindi GetFoundedText/Line*. I valori nulli possono essere dati reali. Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Il segno dei millisecondi è un adattamento a Now() di questo runtime.

```csharp
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `JournalSerial`.

#### 2. JournalSerial

Il metodo `JournalSerial` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string JournalSerial(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Serial:X8}" : "0x00000000";
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `JournalSerial`.

Risultato del comando esterno: String - serial autore come 0x00001234; se l'indice 0x00000000 non è corretto.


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

    # 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.GetJournalSerial(0)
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

    # 1 è la riga precedente, non serial=1.
    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.GetJournalSerial(1)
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
    # Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; questa potrebbe
    # già essere un'altra voce.

    # value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
    VAR value = UO.GetJournalSerial(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
- Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; questa potrebbe già essere un'altra voce.

---

[ru](API-UO-GetJournalSerial) · [en](API-UO-GetJournalSerial-en) · [uk](API-UO-GetJournalSerial-uk) · [de](API-UO-GetJournalSerial-de) · [fr](API-UO-GetJournalSerial-fr) · [it](API-UO-GetJournalSerial-it) · [es](API-UO-GetJournalSerial-es) · [zh-tw](API-UO-GetJournalSerial-zh-tw) · [ja](API-UO-GetJournalSerial-ja) · [ko](API-UO-GetJournalSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
