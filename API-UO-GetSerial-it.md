# UO.GetSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa hex.

## Sintassi esatta

```text
UO.GetSerial() -> String
UO.GetSerial(id:String) -> String
```

## Parametri

- `id` — Stringa facoltativa: alias standard, nome AddObject o testo numerico (decimale/hex). Senza argomento, viene utilizzato serial del carattere corrente.

## Restituisce

String nella forma "0x40001234" è un oggetto serial/ID univoco, otto cifre hex dopo 0x. Il nome non risolto è dato da "0x00000000". Questo non è type. Il testo numerico viene formattato anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla da solo Exists.

## Comportamento

- I nomi degli alias vengono letti dallo stato dello script/client corrente. La stringa salvata serial non cambia automaticamente se l'alias punta successivamente a un oggetto diverso.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetSerial

Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa hex. I nomi degli alias vengono letti dallo stato corrente dello script/client. La stringa salvata serial non cambia automaticamente se l'alias punta successivamente ad un altro oggetto.

```csharp
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetSerial`.

#### 2. GetSerial

Il metodo `GetSerial` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetSerial`.

Risultato del comando esterno: String del formato "0x40001234" - un oggetto serial/ID univoco, otto cifre hex dopo 0x. Il nome non risolto è dato da "0x00000000". Questo non è type. Il testo numerico viene formattato anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla da solo Exists.


## Esempi

### Ottieni ID il tuo personaggio

```vb
# Ottieni ID il tuo personaggio
#
# Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa hex.
#
# String nella forma "0x40001234" è un oggetto serial/ID univoco, otto cifre hex dopo 0x. Il
# nome non risolto è dato da "0x00000000". Questo non è type. Il testo numerico viene formattato
# anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla da solo
# Exists.

SUB Main()
    # Non ci sono parametri, è selezionato self.
    # serial - hex-stringa. Il valore 0x00000000 indica l'assenza di un carattere serial.

    # Non ci sono parametri, è selezionato self.
    VAR serial = UO.GetSerial()
    UO.Print(serial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono parametri, è selezionato self.
- serial - hex-stringa. Il valore 0x00000000 indica l'assenza di un carattere serial.

### È sicuro utilizzare il cognome che hai scelto

```vb
# È sicuro utilizzare il cognome che hai scelto
#
# Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa hex.
#
# String nella forma "0x40001234" è un oggetto serial/ID univoco, otto cifre hex dopo 0x. Il
# nome non risolto è dato da "0x00000000". Questo non è type. Il testo numerico viene formattato
# anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla da solo
# Exists.

SUB Main()
    # id="lasttarget" si risolve in serial dell'ultimo bersaglio.
    # Exists verifica la presenza dell'oggetto, GetName ne legge il nome noto al client.

    # id="lasttarget" si risolve in serial dell'ultimo bersaglio.
    VAR serial = UO.GetSerial('lasttarget')
    IF UO.Exists(serial) THEN
        UO.Print(UO.GetName(serial))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id="lasttarget" si risolve in serial dell'ultimo bersaglio.
- Exists verifica la presenza dell'oggetto, GetName ne legge il nome noto al client.

### Confrontare rappresentazioni numeriche

```vb
# Confrontare rappresentazioni numeriche
#
# Risolve il nome dell'oggetto nel suo serial e formatta serial come una stringa hex.
#
# String nella forma "0x40001234" è un oggetto serial/ID univoco, otto cifre hex dopo 0x. Il
# nome non risolto è dato da "0x00000000". Questo non è type. Il testo numerico viene formattato
# anche se non viene caricato alcun oggetto di questo tipo; GetSerial non controlla da solo
# Exists.

SUB Main()
    # id è una stringa con decimale serial 1073746484.
    # Il risultato 0x40001234 mostra la formattazione. Questo è un esempio di numero, non crea un
    # oggetto e non ne garantisce l'esistenza.

    # id è una stringa con decimale serial 1073746484.
    VAR serial = UO.GetSerial('1073746484')
    UO.Print(serial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id è una stringa con decimale serial 1073746484.
- Il risultato 0x40001234 mostra la formattazione. Questo è un esempio di numero, non crea un oggetto e non ne garantisce l'esistenza.

---

[ru](API-UO-GetSerial) · [en](API-UO-GetSerial-en) · [uk](API-UO-GetSerial-uk) · [de](API-UO-GetSerial-de) · [fr](API-UO-GetSerial-fr) · [it](API-UO-GetSerial-it) · [es](API-UO-GetSerial-es) · [zh-tw](API-UO-GetSerial-zh-tw) · [ja](API-UO-GetSerial-ja) · [ko](API-UO-GetSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
