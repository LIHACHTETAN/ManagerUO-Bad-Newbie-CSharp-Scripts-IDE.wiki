# UO.Inj2EUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

## Sintassi esatta

```text
UO.Inj2EUO(serialValue:Any) -> String
```

## Parametri

- `serialValue` — Numera fino a NumberConversions.ToInt, quindi unsigned uint, preservando i bit. Per un alias, ottieni prima GetSerial/Hex2Int.

## Restituisce

String - cifre base regolari 26 con A=0..Z=25. Zero dà "A". Questo non è hex o il nome di un oggetto.

## Comportamento

- L'algoritmo inserisce la lettera A + value % 26 a sinistra e divide uint per 26 fino a zero. Questa è la conversione del progetto, non il numero di colonna Excel A1.
- EUO2Inj esegue la conversione inversa nella stringa hex. La codifica non crea un oggetto e non lo richiede al client.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Inj2EUO

Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

L'algoritmo inserisce la lettera A + value % 26 a sinistra e divide uint per 26 fino a zero. Questa è la conversione del progetto, non il numero di colonna Excel A1.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Inj2EUO`.

#### 2. EUO2Inj

L'algoritmo inserisce la lettera A + value % 26 a sinistra e divide uint per 26 fino a zero. Questa è la conversione del progetto, non il numero di colonna Excel A1.

String - cifre base regolari 26 con A=0..Z=25. Zero dà "A". Questo non è hex o il nome di un oggetto.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `EUO2Inj`.

EUO2Inj esegue la conversione inversa nella stringa hex. La codifica non crea un oggetto e non lo richiede al client.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.
#
# String - cifre base regolari 26 con A=0..Z=25. Zero dà "A". Questo non è hex o il nome di un oggetto.

Sub Main()
    # Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

    # Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.
    UO.Print(UO.Inj2EUO(0))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.
#
# String - cifre base regolari 26 con A=0..Z=25. Zero dà "A". Questo non è hex o il nome di un oggetto.

Sub Main()
    # L'algoritmo inserisce la lettera A + value % 26 a sinistra e divide uint per 26 fino a zero. Questo è il tuo
    # conversione del progetto, non il numero di colonna Excel A1.

    # L'algoritmo inserisce la lettera A + value % 26 a sinistra e divide uint per 26 fino a zero. Questa è la conversione del progetto, non il numero di colonna Excel A1.
    UO.Print(UO.Inj2EUO(26))
    UO.Print(UO.Inj2EUO(25))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'algoritmo inserisce la lettera A + value % 26 a sinistra e divide uint per 26 fino a zero. Questa è la conversione del progetto, non il numero di colonna Excel A1.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Codifica il numero di bit 32 serial con le lettere A..Z per EasyUO.
#
# String - cifre base regolari 26 con A=0..Z=25. Zero dà "A". Questo non è hex o il nome di un oggetto.

Sub Main()
    # EUO2Inj esegue la conversione inversa nella stringa hex. La codifica non crea un oggetto e non lo fa
    # lo richiede al cliente.

    # EUO2Inj esegue la conversione inversa nella stringa hex. La codifica non crea un oggetto e non lo richiede al client.
    Dim value = UO.Hex2Int("0x40001234")
    Dim encoded = UO.Inj2EUO(value)
    UO.Print(encoded)
    UO.Print(UO.EUO2Inj(encoded))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- EUO2Inj esegue la conversione inversa nella stringa hex. La codifica non crea un oggetto e non lo richiede al client.

---

[ru](API-UO-Inj2EUO) · [en](API-UO-Inj2EUO-en) · [uk](API-UO-Inj2EUO-uk) · [de](API-UO-Inj2EUO-de) · [fr](API-UO-Inj2EUO-fr) · [it](API-UO-Inj2EUO-it) · [es](API-UO-Inj2EUO-es) · [zh-tw](API-UO-Inj2EUO-zh-tw) · [ja](API-UO-Inj2EUO-ja) · [ko](API-UO-Inj2EUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
