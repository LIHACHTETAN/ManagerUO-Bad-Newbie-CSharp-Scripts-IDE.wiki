# UO.LastMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il testo della voce di registro locale più recente.

## Sintassi esatta

```text
UO.LastMessage() -> String
```

## Parametri

Nessun parametro.

## Restituisce

String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene testo vuoto.

## Comportamento

- Questo getter legge la nuova voce ma mantiene la selezione precedente GetFoundedText/Line*. Per selezionare l'ultima voce, utilizzare LastJournalMessage o Journal(0).
- Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. LastMessage

Legge il testo della voce di registro locale più recente.

Moduli registrati:
```text
UO.LastMessage() -> String
```

Questo getter legge la nuova voce ma mantiene la selezione precedente GetFoundedText/Line*. Per selezionare l'ultima voce, utilizzare LastJournalMessage o Journal(0).

Frammento testato C#:
```csharp
public string LastMessage() => bridge.LastMessage();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `LastMessage`.

#### 2. LastMessage

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Directory principale: https://forum.yoko.com.ua/viewtopic.php?p=27633.

Frammento testato C#:
```csharp
public string LastMessage() => GetJournalText(0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `LastMessage`.

String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene testo vuoto.


## Esempi

### Leggere e salvare il testo

```vb
# Leggere e salvare il testo
#
# Legge il testo della voce di registro locale più recente.
#
# String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene una stringa vuota
# testo.

SUB Main()
    # Non ci sono argomenti; text copia l'ultima riga corrente.
    # La stampa dopo la lettura potrebbe diventare essa stessa l'ultimo messaggio.

    VAR text = UO.LastMessage()
    UO.Print(text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; text copia l'ultima riga corrente.
- La stampa dopo la lettura potrebbe diventare essa stessa l'ultimo messaggio.

### Controlla la sottostringa

```vb
# Controlla la sottostringa
#
# Legge il testo della voce di registro locale più recente.
#
# String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene una stringa vuota
# testo.

SUB Main()
    # InStr restituisce la posizione da 1 o 0. Viene controllata solo l'ultima riga.
    # Per cercare nell'intera rivista, utilizzare InJournal.

    VAR text = UO.LastMessage()
    IF InStr(text, 'bank') > 0 THEN
        UO.Print('Text contains bank')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- InStr restituisce la posizione da 1 o 0. Viene controllata solo l'ultima riga.
- Per cercare nell'intera rivista, utilizzare InJournal.

### Confronta con il risultato della ricerca

```vb
# Confronta con il risultato della ricerca
#
# Legge il testo della voce di registro locale più recente.
#
# String — testo della nuova voce; stringa vuota se non è presente alcun registro o la voce stessa contiene una stringa vuota
# testo.

SUB Main()
    # matched viene salvato finché non viene letto latest, quindi non cambia con una nuova selezione.
    # L'ultimo messaggio potrebbe essere diverso da quello trovato; found > 0 significa ricerca riuscita.

    VAR found = UO.InJournal('needle')
    VAR matched = UO.GetFoundedText()
    VAR latest = UO.LastMessage()
    UO.Print('Found: ' + matched)
    UO.Print('Latest: ' + latest)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- matched viene salvato finché non viene letto latest, quindi non cambia con una nuova selezione.
- L'ultimo messaggio potrebbe essere diverso da quello trovato; found > 0 significa ricerca riuscita.

---

[ru](API-UO-LastMessage) · [en](API-UO-LastMessage-en) · [uk](API-UO-LastMessage-uk) · [de](API-UO-LastMessage-de) · [fr](API-UO-LastMessage-fr) · [it](API-UO-LastMessage-it) · [es](API-UO-LastMessage-es) · [zh-tw](API-UO-LastMessage-zh-tw) · [ja](API-UO-LastMessage-ja) · [ko](API-UO-LastMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
