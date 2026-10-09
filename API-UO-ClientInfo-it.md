# UO.ClientInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge brevi informazioni sul client in esecuzione.

## Sintassi esatta

```text
UO.ClientInfo() -> Array
```

## Parametri

Nessun parametro.

## Restituisce

Array di tre String: [0] - nome del prodotto, [1] - versione del client in esecuzione, [2] - directory del client. Gli indici iniziano con 0. Questa non è la stringa JSON o un dizionario.

## Comportamento

- I dati vengono letti da RuntimeProductName, RuntimeProductVersion e ClientPath. Il comando non cambia nulla e non invia nulla al server.
- Utilizzare GetArrayLength prima dell'indicizzazione in una funzione di supporto generale. Non confondere le informazioni sul client con le statistiche dei personaggi o la versione del server.
- Legge le informazioni sul client corrente ClassicUO.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge tre proprietà di bridge nell'ordine indicato.

Crea un nuovo array di tre stringhe InjectionValue.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

La funzione non elenca i plugin installati, l'hardware del computer o gli script disponibili.


## Esempi

### Leggi tutti e tre i campi

```vb
# Leggi tutti e tre i campi
#
# Legge brevi informazioni sul client in esecuzione.
#
# Array di tre String: [0] - nome del prodotto, [1] - versione del client in esecuzione, [2] -
# directory del client. Gli indici iniziano con 0. Questa non è la stringa JSON o un dizionario.

SUB Main()
    # 0 - prodotto, 1 - versione, 2 - catalogo. Il valore della versione viene preso all'avvio;
    # nell'esempio non è risolto.

    # 0 - prodotto, 1 - versione, 2 - catalogo. Il valore della versione viene preso all'avvio; nell'esempio non è risolto.
    VAR info = UO.ClientInfo()
    UO.Print("Product: " + info[0])
    UO.Print("Client version: " + info[1])
    UO.Print("Client folder: " + info[2])
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 - prodotto, 1 - versione, 2 - catalogo. Il valore della versione viene preso all'avvio; nell'esempio non è risolto.

### Passa attraverso l'array

```vb
# Passa attraverso l'array
#
# Legge brevi informazioni sul client in esecuzione.
#
# Array di tre String: [0] - nome del prodotto, [1] - versione del client in esecuzione, [2] -
# directory del client. Gli indici iniziano con 0. Questa non è la stringa JSON o un dizionario.

SUB Main()
    # GetArrayLength restituisce il numero di campi. L'ultimo indice valido è uguale alla lunghezza
    # meno 1.

    # GetArrayLength restituisce il numero di campi. L'ultimo indice valido è uguale alla lunghezza meno 1.
    VAR info = UO.ClientInfo()
    VAR i = 0
    WHILE i < GetArrayLength(info)
        UO.Print(CStr(i) + ": " + info[i])
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetArrayLength restituisce il numero di campi. L'ultimo indice valido è uguale alla lunghezza meno 1.

### Funzione completa per ottenere la firma del cliente

```vb
# Funzione completa per ottenere la firma del cliente
#
# Legge brevi informazioni sul client in esecuzione.
#
# Array di tre String: [0] - nome del prodotto, [1] - versione del client in esecuzione, [2] -
# directory del client. Gli indici iniziano con 0. Questa non è la stringa JSON o un dizionario.

SUB Main()
    # ClientCaption restituisce una stringa di titolo e versione. L'array originale non viene
    # modificato.

    # ClientCaption restituisce una stringa di titolo e versione. L'array originale non viene modificato.
    UO.Print(ClientCaption())
END SUB

FUNCTION ClientCaption()
    VAR info = UO.ClientInfo()
    IF GetArrayLength(info) < 2 THEN
        RETURN "Client information unavailable"
    END IF
    RETURN info[0] + " / " + info[1]
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ClientCaption restituisce una stringa di titolo e versione. L'array originale non viene modificato.

---

[ru](API-UO-ClientInfo) · [en](API-UO-ClientInfo-en) · [uk](API-UO-ClientInfo-uk) · [de](API-UO-ClientInfo-de) · [fr](API-UO-ClientInfo-fr) · [it](API-UO-ClientInfo-it) · [es](API-UO-ClientInfo-es) · [zh-tw](API-UO-ClientInfo-zh-tw) · [ja](API-UO-ClientInfo-ja) · [ko](API-UO-ClientInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
