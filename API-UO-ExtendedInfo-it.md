# UO.ExtendedInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce quattro campi della configurazione della connessione client corrente.

## Sintassi esatta

```text
UO.ExtendedInfo() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].

## Comportamento

- L'ordine dei campi è fisso. ClientPath e CurrentProfilePath sono percorsi client. GameServerAddress e GameServerPort leggono Settings.GlobalSettings.IP/Port globali: questo è un indirizzo configurato, non controlla l'effettiva sessione del manager peer. L'elenco non contiene una password e non richiede informazioni al server. Sono possibili valori vuoti prima di selezionare un profilo/connessione.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce quattro campi della configurazione della connessione client corrente. L'ordine dei campi è fisso. ClientPath e CurrentProfilePath sono percorsi client. GameServerAddress e GameServerPort leggono Settings.GlobalSettings.IP/Port globali: questo è un indirizzo configurato, non controlla l'effettiva sessione del manager peer. L'elenco non contiene una password e non richiede informazioni al server. Sono possibili valori vuoti prima di selezionare un profilo/connessione.

```csharp
case "extendedinfo":
                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

Risultato del comando esterno: Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String, GameServerPort:Integer].


## Esempi

### Campi di output

```vb
# Campi di output
#
# Restituisce quattro campi della configurazione della connessione client corrente.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # L'array contiene tipi misti, quindi viene utilizzato CStr.

    # L'array contiene tipi misti, quindi viene utilizzato CStr.
    VAR info = UO.ExtendedInfo()
    FOR i = 0 TO GetArrayLength(info)-1
        UO.Print(CStr(info[i]))
    NEXT
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'array contiene tipi misti, quindi viene utilizzato CStr.

### Stampa indirizzo e porta

```vb
# Stampa indirizzo e porta
#
# Restituisce quattro campi della configurazione della connessione client corrente.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # Indici 2 e 3 - indirizzo e porta.

    # Indici 2 e 3 - indirizzo e porta.
    VAR info = UO.ExtendedInfo()
    UO.Print(CStr(info[2])+':'+CStr(info[3]))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Indici 2 e 3 - indirizzo e porta.

### Leggi il percorso del profilo

```vb
# Leggi il percorso del profilo
#
# Restituisce quattro campi della configurazione della connessione client corrente.
#
# Array [ClientPath:String, CurrentProfilePath:String, GameServerAddress:String,
# GameServerPort:Integer].

SUB Main()
    # L'indice 1 è CurrentProfilePath, non ClientPath.

    # L'indice 1 è CurrentProfilePath, non ClientPath.
    VAR info = UO.ExtendedInfo()
    VAR path = info[1]
    UO.Print(path)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'indice 1 è CurrentProfilePath, non ClientPath.

---

[ru](API-UO-ExtendedInfo) · [en](API-UO-ExtendedInfo-en) · [uk](API-UO-ExtendedInfo-uk) · [de](API-UO-ExtendedInfo-de) · [fr](API-UO-ExtendedInfo-fr) · [it](API-UO-ExtendedInfo-it) · [es](API-UO-ExtendedInfo-es) · [zh-tw](API-UO-ExtendedInfo-zh-tw) · [ja](API-UO-ExtendedInfo-ja) · [ko](API-UO-ExtendedInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
