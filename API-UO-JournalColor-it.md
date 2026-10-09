# UO.JournalColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.

## Sintassi esatta

```text
UO.JournalColor(index:Integer) -> String
```

## Parametri

- `index` — Obbligatorio Integer è l'indice corrente: 0 indica la riga più recente, 1 indica quella precedente. Gli indici vengono spostati quando arrivano i messaggi. Questo non è uno serial, non una variante ID del modello e non un risultato positivo di InJournal.

## Restituisce

String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.

## Comportamento

- Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), poi GetFoundedText/Line*. I valori nulli possono essere dati reali.
- Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633 . Il segno dei millisecondi è un adattamento a Now() di questo runtime.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. JournalColor

Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.

Moduli registrati:
```text
UO.JournalColor(index:Integer) -> String
```

Ogni chiamata legge la posizione corrente. Per testo e campi coerenti dello stesso record, prima Journal(index), quindi GetFoundedText/Line*. I valori nulli possono essere dati reali.

Frammento testato C#:
```csharp
public string JournalColor(int index) => bridge.JournalColor(index);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `JournalColor`.

#### 2. JournalColor

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Famiglia Basic Journal: https://forum.yoko.com.ua/viewtopic.php?p=27633. Il segno dei millisecondi è un adattamento a Now() di questo runtime.

Frammento verificato C#:
```csharp
public string JournalColor(int index) => GetJournalEntry(index) is JournalEntry entry ? $"0x{entry.Hue:X4}" : "0x0000";
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `JournalColor`.

String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.


## Esempi

### Nuovo campo di immissione

```vb
# Nuovo campo di immissione
#
# Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
#
# String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.

SUB Main()
    # 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
    # String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.

    IF UO.HighJournal() >= 0 THEN
        VAR value = UO.JournalColor(0)
        UO.Print(STR(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è l'indice della nuova riga. Viene verificata la presenza di un buffer.
- String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.

### Campo post precedente

```vb
# Campo post precedente
#
# Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
#
# String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.

SUB Main()
    # 1 è la riga precedente, non serial=1.
    # La voce GetFoundedText/Line* selezionata dalla ricerca non cambia.

    IF UO.HighJournal() >= 1 THEN
        VAR value = UO.JournalColor(1)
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
# Legge il campo hue della riga all'indice corrente senza modificare la voce selezionata.
#
# String - UO hue come 0x0044; se l'indice 0x0000 non è corretto. Questo non è RGB.

SUB Main()
    # value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
    # Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; potrebbe già essere qualcun altro
    # registrare.

    VAR value = UO.JournalColor(0)
    UO.Wait(100)
    UO.Print('Saved value: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value copia il campo al momento della chiamata. L'attesa non aggiorna la variabile.
- Per leggere nuovamente la riga corrente 0, richiamare nuovamente il comando; questa potrebbe già essere un'altra voce.

---

[ru](API-UO-JournalColor) · [en](API-UO-JournalColor-en) · [uk](API-UO-JournalColor-uk) · [de](API-UO-JournalColor-de) · [fr](API-UO-JournalColor-fr) · [it](API-UO-JournalColor-it) · [es](API-UO-JournalColor-es) · [zh-tw](API-UO-JournalColor-zh-tw) · [ja](API-UO-JournalColor-ja) · [ko](API-UO-JournalColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
