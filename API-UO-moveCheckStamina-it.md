# UO.moveCheckStamina

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Resistenza minima per i comandi di movimento.

## Sintassi esatta

```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

## Parametri

- `value` — Nuovo valore facoltativo. Intero >=0; il negativo diventa 0. Lo zero disabilita il controllo della soglia.

## Restituisce

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.

## Comportamento

- L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.
- La restituzione del valore originale viene mostrata per il completamento normale. Dopo un arresto anomalo, le seguenti righe di ripristino non vengono eseguite.
- L'impostazione predefinita è 1. Il valore 0 disabilita questo controllo locale; positivo imposta la resistenza minima. Al di sotto della soglia, il lancio viene rifiutato o il movimento viene interrotto anziché attendere il ripristino della resistenza.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Resistenza minima per i comandi di movimento.

Moduli registrati:
```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

L'impostazione è memorizzata nello stato runtime e viene utilizzata dai comandi corrispondenti all'avvio; la modifica non sovrascrive automaticamente il percorso già creato.

Frammento testato C#:
```csharp
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con un argomento restituisce il valore dopo aver applicato le regole precedenti. Questa è un'impostazione, non il risultato del movimento.


## Esempi

### Leggi l'impostazione

```vb
# Leggi l'impostazione
#
# Resistenza minima per i comandi di movimento.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # Non ci sono argomenti, lo stato non cambia.
    # value è il valore numerico di questa impostazione.

    VAR value = UO.moveCheckStamina()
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
# Resistenza minima per i comandi di movimento.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # value=15. Intero >=0; il negativo diventa 0. Lo zero disabilita il controllo della soglia.
    # applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

    VAR applied = UO.moveCheckStamina(15)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value=15. Intero >=0; il negativo diventa 0. Lo zero disabilita il controllo della soglia.
- applied mostra il valore salvato, non il raggiungimento riuscito dell'obiettivo.

### Applicare a una sezione dello script

```vb
# Applicare a una sezione dello script
#
# Resistenza minima per i comandi di movimento.
#
# Integer è il valore attualmente salvato. Senza discussione si limita a leggere; con argomenti restituiti
# il valore dopo l'applicazione delle regole è più alto. Questa è un'impostazione, non il risultato del movimento.

SUB Main()
    # previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
    # L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- previous memorizza l'impostazione originale; NewMoveXY è limitato a 3000 ms.
- L'ultimo comando ripristina l'impostazione dopo il ritorno al movimento normale.

---

[ru](API-UO-moveCheckStamina) · [en](API-UO-moveCheckStamina-en) · [uk](API-UO-moveCheckStamina-uk) · [de](API-UO-moveCheckStamina-de) · [fr](API-UO-moveCheckStamina-fr) · [it](API-UO-moveCheckStamina-it) · [es](API-UO-moveCheckStamina-es) · [zh-tw](API-UO-moveCheckStamina-zh-tw) · [ja](API-UO-moveCheckStamina-ja) · [ko](API-UO-moveCheckStamina-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
