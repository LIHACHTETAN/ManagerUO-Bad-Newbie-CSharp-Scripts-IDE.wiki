# UO.moveOpenDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Tentativi di aprire le porte nella direzione di marcia.

## Sintassi esatta

```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```

## Parametri

- `value` — Nuovo valore facoltativo. 0 si spegne, il diverso da zero diventa 1. Uno openDoors esplicito in NewMoveXY/MoveXYZ sostituisce questo flag per la durata della chiamata.

## Restituisce

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.

## Comportamento

- L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.
- La restituzione del valore originale viene mostrata per il completamento normale. Dopo un arresto anomalo, le seguenti righe di ripristino non vengono eseguite.
- 0 predefinito. A 1, le celle delle porte sono considerate transitabili durante A*; prima del passo viene effettuato un tentativo di apertura di una specifica porta adiacente. Se non è noto alcun oggetto porta, viene utilizzata la query OpenDoor.
- Questa bandiera non chiude la porta stessa. Chiudere una porta aperta da un personaggio è un'impostazione client separata; una porta chiusa o un divieto del server possono interrompere il percorso.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Tentativi di aprire le porte nella direzione di marcia.

Moduli registrati:
```text
UO.moveOpenDoor() -> Any
UO.moveOpenDoor(value:Any) -> Any
```

L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.

Frammento testato C#:
```csharp
case "moveopendoor": if (arguments.Length > 0) state.MoveOpenDoor = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveOpenDoor);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Tentativi di aprire le porte nella direzione di marcia.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # Non ci sono argomenti, lo stato non cambia.
    # value è il valore numerico di questa impostazione.

    VAR value = UO.moveOpenDoor()
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti, lo stato non cambia.
- value è il valore numerico di questa impostazione.

### Imposta un valore esplicito

```vb
# Imposta un valore esplicito
#
# Tentativi di aprire le porte nella direzione di marcia.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # value=1. 0 si spegne, il diverso da zero diventa 1. openDoors esplicito in NewMoveXY/MoveXYZ sostituisce
    # questo flag è per tutta la durata della chiamata.
    # applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

    VAR applied = UO.moveOpenDoor(1)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=1. 0 si spegne, il diverso da zero diventa 1. Uno openDoors esplicito in NewMoveXY/MoveXYZ sostituisce questo flag per la durata della chiamata.
- applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

### Applicare a una sezione dello script

```vb
# Applicare a una sezione dello script
#
# Tentativi di aprire le porte nella direzione di marcia.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
    # L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

    VAR previous = UO.moveOpenDoor()
    UO.moveOpenDoor(1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveOpenDoor(previous)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
- L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

---

[ru](API-UO-moveOpenDoor) · [en](API-UO-moveOpenDoor-en) · [uk](API-UO-moveOpenDoor-uk) · [de](API-UO-moveOpenDoor-de) · [fr](API-UO-moveOpenDoor-fr) · [it](API-UO-moveOpenDoor-it) · [es](API-UO-moveOpenDoor-es) · [zh-tw](API-UO-moveOpenDoor-zh-tw) · [ja](API-UO-moveOpenDoor-ja) · [ko](API-UO-moveOpenDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
