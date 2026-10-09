# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la presenza di un oggetto non eliminato nel mondo locale del client.

## Sintassi esatta

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## Parametri

- `id` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target.
- `ObjID` — serial/ID obbligatorio di un oggetto specifico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre nessun nuovo target.

## Restituisce

Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - l'oggetto è sconosciuto al client, eliminato o l'alias non è impostato. Questa non è una risposta del server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere sul server e qui fornire 0.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Verifica la presenza di un oggetto non eliminato nel mondo locale del client.

Moduli registrati:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.

Frammento testato C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. Exists

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

Frammento testato C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Exists`.

Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - l'oggetto è sconosciuto al client, eliminato o l'alias non è impostato. Questa non è una risposta del server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere sul server e qui fornire 0.


## Esempi

### Controlla se lo zaino è disponibile

```vb
# Controlla se lo zaino è disponibile
#
# Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
#
# Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - oggetto
# sconosciuto al client, cancellato o alias non installato. Questa non è una risposta del server sull'esistenza
# oggetto: un oggetto al di fuori dell'area visibile può esistere sul server e fornire qui 0.

SUB Main()
    # L'argomento backpack è un alias per lo zaino serial del tuo personaggio.
    # 1 non significa che il contenuto dello zaino sia già stato completamente ricevuto o che sia stato aperto.

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'argomento backpack è un alias per lo zaino serial del tuo personaggio.
- 1 non significa che il contenuto dello zaino sia già stato completamente ricevuto o che sia stato aperto.

### Ricontrolla lo serial salvato

```vb
# Ricontrolla lo serial salvato
#
# Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
#
# Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - oggetto
# sconosciuto al client, cancellato o alias non installato. Questa non è una risposta del server sull'esistenza
# oggetto: un oggetto al di fuori dell'area visibile può esistere sul server e fornire qui 0.

SUB Main()
    # target memorizza lo serial specifico. Il nuovo valore lasttarget non lo sostituirà.
    # Dopo una pausa di 500 ms, l'oggetto potrebbe non essere più visibile, quindi il controllo viene eseguito nuovamente.

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- target memorizza lo serial specifico. Il nuovo valore lasttarget non lo sostituirà.
- Dopo una pausa di 500 ms, l'oggetto potrebbe non essere più visibile, quindi il controllo viene eseguito nuovamente.

### Distinguere la formattazione ID dalla presenza di un oggetto

```vb
# Distinguere la formattazione ID dalla presenza di un oggetto
#
# Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
#
# Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - oggetto
# sconosciuto al client, cancellato o alias non installato. Questa non è una risposta del server sull'esistenza
# oggetto: un oggetto al di fuori dell'area visibile può esistere sul server e fornire qui 0.

SUB Main()
    # GetSerial formatta il numero 1073746484 come 0x40001234 anche se non è presente alcun oggetto.
    # Solo il controllo successivo riporta la presenza di questo serial nell'attuale mondo locale.

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetSerial formatta il numero 1073746484 come 0x40001234 anche se non è presente alcun oggetto.
- Solo il controllo successivo riporta la presenza di questo serial nell'attuale mondo locale.

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
