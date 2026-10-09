# UO.ClientPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce la directory di installazione/eseguibile del client.

## Sintassi esatta

```text
UO.ClientPath() -> String
```

## Parametri

Nessun parametro.

## Restituisce

String: percorso della directory. Questo non è Boolean, non un array e non ID. Un percorso vuoto significa che il valore non è disponibile; non utilizzarlo come cartella di lavoro corrente predefinita.

## Comportamento

- Legge CUOEnviroment.ExecutablePath. Questo non è un percorso di guida, un elenco di punti di passaggio, una cartella di script o un percorso per i dati di gioco.
- Il comando legge solo il percorso, non apre, crea o salva nulla. Il delimitatore finale non dovrebbe essere assunto; esempio helper lo aggiunge se necessario.
- Il nome è gioco/client API e scritto con UO. ClientPath restituisce la directory del client, ClientProfilePath restituisce la directory del profilo attivo.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Seleziona il ramo ClientPath e legge bridge.ClientPath.

Racchiude il percorso in InjectionValue con il valore String; non c'è alcuna richiesta di rete.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Legge CUOEnviroment.ExecutablePath. Questo non è un percorso di guida, un elenco di punti di passaggio, una cartella di script o un percorso per i dati di gioco.


## Esempi

### Leggi il percorso

```vb
# Leggi il percorso
#
# Restituisce la directory di installazione/eseguibile del client.
#
# String: percorso della directory. Questo non è Boolean, non un array e non ID. Un percorso
# vuoto significa che il valore non è disponibile; non utilizzarlo come cartella di lavoro
# corrente predefinita.

SUB Main()
    # Non ci sono argomenti. folder - stringa; un valore vuoto viene elaborato separatamente.

    # Non ci sono argomenti. folder - stringa; un valore vuoto viene elaborato separatamente.
    VAR folder = UO.ClientPath()
    IF folder = "" THEN
        UO.Print("Folder is not available")
        RETURN
    END IF
    UO.Print(folder)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. folder - stringa; un valore vuoto viene elaborato separatamente.

### Confronta la cartella del cliente con la cartella del profilo

```vb
# Confronta la cartella del cliente con la cartella del profilo
#
# Restituisce la directory di installazione/eseguibile del client.
#
# String: percorso della directory. Questo non è Boolean, non un array e non ID. Un percorso
# vuoto significa che il valore non è disponibile; non utilizzarlo come cartella di lavoro
# corrente predefinita.

SUB Main()
    # Queste cartelle hanno scopi diversi. Lo script restituisce entrambe le righe senza modificare
    # la configurazione o il profilo.

    # Queste cartelle hanno scopi diversi. Lo script restituisce entrambe le righe senza modificare la configurazione o il profilo.
    VAR client = UO.ClientPath()
    VAR profile = UO.ClientProfilePath()
    UO.Print("Client: " + client)
    IF profile = "" THEN
        UO.Print("No current profile")
    ELSE
        UO.Print("Profile: " + profile)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Queste cartelle hanno scopi diversi. Lo script restituisce entrambe le righe senza modificare la configurazione o il profilo.

### Funzione completa di creazione del percorso del file

```vb
# Funzione completa di creazione del percorso del file
#
# Restituisce la directory di installazione/eseguibile del client.
#
# String: percorso della directory. Questo non è Boolean, non un array e non ID. Un percorso
# vuoto significa che il valore non è disponibile; non utilizzarlo come cartella di lavoro
# corrente predefinita.

SUB Main()
    # ChildPath viene mostrato nella sua interezza: folder è la directory risultante, leaf è il nome
    # del file. Si tratta di una concatenazione di stringhe per un determinato nome, non di un
    # normalizzatore di percorso universale.
    # Il file non viene creato né letto; Per prima cosa puoi controllare la stringa risultante.

    VAR folder = UO.ClientPath()
    VAR filePath = ChildPath(folder, "sample.json")
    IF filePath <> "" THEN
        UO.Print("Example path: " + filePath)
    END IF
END SUB

FUNCTION ChildPath(folder, leaf)
    # Solo il nome del tuo file, ad esempio sample.json.
    IF folder = "" THEN
        RETURN ""
    END IF
    VAR last = Right(folder, 1)
    IF last = "/" OR last = "\" THEN
        RETURN folder + leaf
    END IF
    RETURN folder + "/" + leaf
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ChildPath viene mostrato nella sua interezza: folder è la directory risultante, leaf è il nome del file. Si tratta di una concatenazione di stringhe per un determinato nome, non di un normalizzatore di percorso universale.
- Il file non viene creato né letto; Per prima cosa puoi controllare la stringa risultante.

---

[ru](API-UO-ClientPath) · [en](API-UO-ClientPath-en) · [uk](API-UO-ClientPath-uk) · [de](API-UO-ClientPath-de) · [fr](API-UO-ClientPath-fr) · [it](API-UO-ClientPath-it) · [es](API-UO-ClientPath-es) · [zh-tw](API-UO-ClientPath-zh-tw) · [ja](API-UO-ClientPath-ja) · [ko](API-UO-ClientPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
