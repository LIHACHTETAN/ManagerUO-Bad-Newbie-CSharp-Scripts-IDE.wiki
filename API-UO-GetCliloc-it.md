# UO.GetCliloc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi.

## Sintassi esatta

```text
UO.GetCliloc(ObjID:Any) -> Any
```

## Parametri

- `ObjID` — Obbligatorio oggetto serial/ID, non type e non cliloc. Sono consentiti Integer, stringa decimale/hex, self, backpack, lasttarget, finditem o il nome AddObject. 0 significa nessun oggetto.

## Restituisce

String — il nome e il testo delle proprietà, separati da una nuova riga, o solo la parte non vuota. Stringa vuota se ObjID=0 o se le proprietà non vengono ricevute. Questo è un testo già pronto; numerico ID cliloc e i parametri vengono restituiti da GetTooltipRec.

## Comportamento

- Se la voce esiste già in OPL, il suo testo viene restituito immediatamente. Se non è presente alcuna voce, viene inviata una richiesta di proprietà e si attende una risposta fino a 200 ms con un controllo ogni 10 ms. Una pausa non garantisce una risposta.
- Abbiamo bisogno di un oggetto accessibile e del supporto per le proprietà da parte del server. Un risultato vuoto non è prova dell'assenza dell'oggetto: utilizzare solo Exists.
- Il testo può contenere markup del server. Non analizzare le proprietà numeriche in base alla posizione della riga; per questo utilizzare GetTooltipRec.
- Directory principale: 

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono sinonimi. In questa fase vengono chiamati `GetTooltip`. Se la voce esiste già in OPL, il suo testo viene restituito immediatamente. Se non è presente alcuna voce, viene inviata una richiesta di proprietà e si attende una risposta fino a 200 ms con un controllo ogni 10 ms. Una pausa non garantisce una risposta. Abbiamo bisogno di un oggetto accessibile e del supporto per le proprietà da parte del server. Un risultato vuoto non è prova dell'assenza dell'oggetto: utilizzare solo Exists. Il testo può contenere markup del server. Non analizzare le proprietà numeriche in base alla posizione della riga; per questo utilizzare GetTooltipRec. Directory principale: 

```csharp
case "getcliloc":
                case "gettooltip":
                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetTooltip

Il metodo `GetTooltip` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetTooltip(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return string.Empty;

            string ReadTooltip() => Invoke(() =>
            {
                if (!_world.OPL.TryGetNameAndData(serial, out string name, out string data))
                    return null;
                if (string.IsNullOrWhiteSpace(name)) return data ?? string.Empty;
                if (string.IsNullOrWhiteSpace(data)) return name;
                return name + Environment.NewLine + data;
            });

            string tooltip = ReadTooltip();
            if (tooltip != null)
                return tooltip;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 200;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                tooltip = ReadTooltip();
                if (tooltip != null)
                    return tooltip;
            }

            return string.Empty;
        }
        public int[] GetTooltipClilocs(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<int>();

            int[] ReadClilocs() => Invoke(() => _world.OPL.GetClilocs(serial));
            int[] clilocs = ReadClilocs();
            if (clilocs.Length != 0)
                return clilocs;

            Invoke(() => _world.OPL.Contains(serial));
            const int timeoutMs = 120;
            const int pollMs = 10;
            for (int waited = 0; waited < timeoutMs && !_cancellationToken.IsCancellationRequested; waited += pollMs)
            {
                _cancellationToken.WaitHandle.WaitOne(pollMs);
                clilocs = ReadClilocs();
                if (clilocs.Length != 0)
                    return clilocs;
            }

            return Array.Empty<int>();
        }
        public (int ClilocID, string[] Parameters)[] GetTooltipRecords(int objectId)
        {
            uint serial = unchecked((uint)objectId);
            if (serial == 0)
                return Array.Empty<(int, string[])>();

            (int ClilocID, string[] Parameters)[] ReadRecords() => Invoke(() => _world.OPL.GetRecords(serial));
            var records = ReadRecords();
            if (records.Length != 0)
                return records;

            if (Invoke(() => _world.OPL.Contains(serial)))
                return records;
            for (int waited = 0; waited < 120; waited += 10)
            {
                _cancellationToken.ThrowIfCancellationRequested();
                _cancellationToken.WaitHandle.WaitOne(10);
                records = ReadRecords();
                if (records.Length != 0)
                    return records;
            }

            _cancellationToken.ThrowIfCancellationRequested();
            return Array.Empty<(int, string[])>();
        }

        public string GetClilocById(int clilocId, string[] parameters) => Invoke(() =>
            Client.UO.FileManager?.Clilocs?.Translate(clilocId, string.Join("\t", parameters ?? Array.Empty<string>()))
            ?? string.Empty);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetTooltip`.

Risultato del comando esterno: String - il nome e il testo delle proprietà, separati da un avanzamento riga, o solo la parte non vuota. Stringa vuota se ObjID=0 o se le proprietà non vengono ricevute. Questo è un testo già pronto; numerico ID cliloc e i parametri vengono restituiti da GetTooltipRec.


## Esempi

### Proprietà dell'oggetto nello zaino

```vb
# Proprietà dell'oggetto nello zaino
#
# Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono
# sinonimi.
#
# String — il nome e il testo delle proprietà, separati da una nuova riga, o solo la parte non
# vuota. Stringa vuota se ObjID=0 o se le proprietà non vengono ricevute. Questo è un testo già
# pronto; numerico ID cliloc e i parametri vengono restituiti da GetTooltipRec.

SUB Main()
    # FindType: oro 0x0EED, qualsiasi hue=-1, contenuto diretto di backpack. ObjID=item - trovato
    # serial.
    # Il risultato di getter è il testo, non la quantità di oro. Per la quantità utilizzare
    # FindCount(item).

    # FindType: oro 0x0EED, qualsiasi hue=-1, contenuto diretto di backpack. ObjID=item - trovato serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        UO.Print(UO.GetCliloc(item))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- FindType: oro 0x0EED, qualsiasi hue=-1, contenuto diretto di backpack. ObjID=item - trovato serial.
- Il risultato di getter è il testo, non la quantità di oro. Per la quantità utilizzare FindCount(item).

### Non gestire alcuna risposta

```vb
# Non gestire alcuna risposta
#
# Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono
# sinonimi.
#
# String — il nome e il testo delle proprietà, separati da una nuova riga, o solo la parte non
# vuota. Stringa vuota se ObjID=0 o se le proprietà non vengono ricevute. Questo è un testo già
# pronto; numerico ID cliloc e i parametri vengono restituiti da GetTooltipRec.

SUB Main()
    # ObjID=lasttarget dovrebbe puntare all'oggetto desiderato.
    # Una stringa vuota viene elaborata separatamente; Non è necessario ripetere automaticamente la
    # richiesta in un ciclo infinito.

    # ObjID=lasttarget dovrebbe puntare all'oggetto desiderato.
    VAR text = UO.GetCliloc('lasttarget')
    IF text = '' THEN
        UO.Print('No properties received')
    ELSE
        UO.Print(text)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ObjID=lasttarget dovrebbe puntare all'oggetto desiderato.
- Una stringa vuota viene elaborata separatamente; Non è necessario ripetere automaticamente la richiesta in un ciclo infinito.

### Salva il testo fino all'azione successiva

```vb
# Salva il testo fino all'azione successiva
#
# Legge il testo delle proprietà dell'oggetto finito da OPL. GetTooltip e GetCliloc sono
# sinonimi.
#
# String — il nome e il testo delle proprietà, separati da una nuova riga, o solo la parte non
# vuota. Stringa vuota se ObjID=0 o se le proprietà non vengono ricevute. Questo è un testo già
# pronto; numerico ID cliloc e i parametri vengono restituiti da GetTooltipRec.

SUB Main()
    # id e saved sono variabili separate: un ID univoco di un oggetto e un'istantanea del suo testo.
    # saved non cambierà automaticamente se le proprietà sul server cambiano successivamente.

    # id e saved sono variabili separate: un ID univoco di un oggetto e un'istantanea del suo testo.
    VAR id = UO.GetSerial('lasttarget')
    VAR saved = UO.GetCliloc(id)
    UO.Print('Object: 0x' + Hex(id))
    UO.Print(saved)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id e saved sono variabili separate: un ID univoco di un oggetto e un'istantanea del suo testo.
- saved non cambierà automaticamente se le proprietà sul server cambiano successivamente.

---

[ru](API-UO-GetCliloc) · [en](API-UO-GetCliloc-en) · [uk](API-UO-GetCliloc-uk) · [de](API-UO-GetCliloc-de) · [fr](API-UO-GetCliloc-fr) · [it](API-UO-GetCliloc-it) · [es](API-UO-GetCliloc-es) · [zh-tw](API-UO-GetCliloc-zh-tw) · [ja](API-UO-GetCliloc-ja) · [ko](API-UO-GetCliloc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
