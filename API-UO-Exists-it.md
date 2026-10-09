# UO.Exists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la presenza di un oggetto non eliminato nel mondo locale del client.

## Sintassi esatta

```text
UO.Exists(id:Integer) -> Integer
UO.Exists(id:String) -> Integer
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

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Exists

Verifica la presenza di un oggetto non eliminato nel mondo locale del client. Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento. Il risultato si riferisce al momento della lettura. Dopo WAIT o un'altra azione, l'oggetto e i suoi flag potrebbero cambiare.

```csharp
public int Exists(string id) => Exists(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Exists`.

#### 2. Exists

Il metodo `Exists` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Exists`.

```csharp
public int Exists(int id) => bridge.Exists(id);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Exists`.

#### 3. Exists

Il metodo `Exists` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Exists`.

Riepilogo dei comandi esterni: Integer 1 - serial ora si risolve nell'oggetto caricato o mobile. Integer 0 - l'oggetto è sconosciuto al client, eliminato o l'alias non è impostato. Questa non è una risposta del server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere sul server e qui fornire 0.


## Esempi

### Controlla se lo zaino è disponibile

```vb
# Controlla se lo zaino è disponibile
#
# Verifica la presenza di un oggetto non eliminato nel mondo locale del client.
#
# Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - l'oggetto è
# sconosciuto al client, eliminato o l'alias non è impostato. Questa non è una risposta del
# server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere
# sul server e qui fornire 0.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # L'argomento backpack è un alias per lo zaino serial del tuo personaggio.
    # 1 non significa che il contenuto dello zaino sia già stato completamente ricevuto o che sia
    # stato aperto.

    # L'argomento backpack è un alias per lo zaino serial del tuo personaggio.
    VAR present = UO.Exists('backpack')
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
# Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - l'oggetto è
# sconosciuto al client, eliminato o l'alias non è impostato. Questa non è una risposta del
# server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere
# sul server e qui fornire 0.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # target memorizza lo serial specifico. Il nuovo valore lasttarget non lo sostituirà.
    # Dopo una pausa di 500 ms, l'oggetto potrebbe non essere più visibile, quindi il controllo
    # viene eseguito nuovamente.

    # target memorizza lo serial specifico. Il nuovo valore lasttarget non lo sostituirà.
    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.Exists(target) THEN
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
# Integer 1 - serial ora si risolve in un oggetto caricato o mobile. Integer 0 - l'oggetto è
# sconosciuto al client, eliminato o l'alias non è impostato. Questa non è una risposta del
# server sull'esistenza di un oggetto: un elemento al di fuori dell'area visibile può esistere
# sul server e qui fornire 0.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # GetSerial formatta il numero 1073746484 come 0x40001234 anche se non è presente alcun oggetto.
    # Solo il controllo successivo riporta la presenza di questo serial nell'attuale mondo locale.

    # GetSerial formatta il numero 1073746484 come 0x40001234 anche se non è presente alcun oggetto.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.Exists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetSerial formatta il numero 1073746484 come 0x40001234 anche se non è presente alcun oggetto.
- Solo il controllo successivo riporta la presenza di questo serial nell'attuale mondo locale.

---

[ru](API-UO-Exists) · [en](API-UO-Exists-en) · [uk](API-UO-Exists-uk) · [de](API-UO-Exists-de) · [fr](API-UO-Exists-fr) · [it](API-UO-Exists-it) · [es](API-UO-Exists-es) · [zh-tw](API-UO-Exists-zh-tw) · [ja](API-UO-Exists-ja) · [ko](API-UO-Exists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
