# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richieste di apertura di un contenitore.

## Sintassi esatta

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `timeout` — Integer opzionale, millisecondi; predefinito 0. Un valore negativo non aggiunge anticipazione.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.OpenContainer chiama UseObject(id), quindi Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.
- Senza timeout non c'è pausa. La fine della pausa non deve essere considerata come prova che il contenuto sia stato aperto o completamente caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. OpenContainer

Richieste di apertura di un contenitore.

Bridge.OpenContainer chiama UseObject(id), quindi Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer chiama UseObject(id), quindi Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `OpenContainer`.

Senza timeout non c'è pausa. La fine della pausa non deve essere considerata come prova che il contenuto sia stato aperto o completamente caricato.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richieste di apertura di un contenitore.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richieste di apertura di un contenitore.

    # Richieste di apertura di un contenitore.
    UO.OpenContainer("lasttarget")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richieste di apertura di un contenitore.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richieste di apertura di un contenitore.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.OpenContainer chiama UseObject(id), quindi Wait(timeout) solo se timeout>0. Pausa
    # fisso; la presenza/il contenuto del contenitore non vengono controllati.

    # Bridge.OpenContainer chiama UseObject(id), quindi Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.OpenContainer chiama UseObject(id), quindi Wait(timeout) solo se timeout>0. La pausa è fissa; la presenza/il contenuto del contenitore non vengono controllati.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richieste di apertura di un contenitore.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Senza timeout non c'è pausa. La fine di una pausa non deve essere considerata prova di un'apertura o di un completamento
    # scaricare contenuti.

    # Senza timeout non c'è pausa. La fine della pausa non deve essere considerata come prova che il contenuto sia stato aperto o completamente caricato.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza timeout non c'è pausa. La fine della pausa non deve essere considerata come prova che il contenuto sia stato aperto o completamente caricato.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
