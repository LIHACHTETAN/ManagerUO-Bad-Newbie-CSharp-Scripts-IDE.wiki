# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Formatta Integer come stringa hexadecimal serial.

## Sintassi esatta

```text
UO.Int2Hex(value:Any) -> String
```

## Parametri

- `value` — Integer o testo numerico/hex; Decimal viene troncato a zero con un controllo di overflow. Impossibile trovare l'alias dell'oggetto.

## Restituisce

String "0xXXXXXXXX": otto cifre hex, tutti i bit 32 Integer. Un valore negativo è rappresentato nel complemento a due.

## Comportamento

- NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 dà "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.
- Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata separatamente da UO.Exists.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Int2Hex

Formatta Integer come stringa hexadecimal serial.

NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 dà "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 dà "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.

Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata separatamente da UO.Exists.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; funzione `ToInt`.

#### 3. ToHex

Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata separatamente da UO.Exists.

String "0xXXXXXXXX": otto cifre hex, tutti i bit 32 Integer. Un valore negativo è rappresentato nel complemento a due.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; funzione `ToHex`.

Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata separatamente da UO.Exists.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Formatta Integer come stringa hexadecimal serial.
#
# String "0xXXXXXXXX": otto cifre hex, tutti i bit 32 Integer. Valore negativo rappresentato
# nel codice aggiuntivo.

Sub Main()
    # Formatta Integer come stringa hexadecimal serial.

    # Formatta Integer come stringa hexadecimal serial.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Formatta Integer come stringa hexadecimal serial.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Formatta Integer come stringa hexadecimal serial.
#
# String "0xXXXXXXXX": otto cifre hex, tutti i bit 32 Integer. Valore negativo rappresentato
# nel codice aggiuntivo.

Sub Main()
    # NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Per esempio
    # -1 dà "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un controllo di esistenza
    # serial.

    # NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 dà "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- NumberConversions.ToInt esegue la conversione, quindi ToHex utilizza il formato X8. Ad esempio -1 dà "0xFFFFFFFF". Il testo numerico non valido causa un errore; questo non è un test per l'esistenza di serial.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Formatta Integer come stringa hexadecimal serial.
#
# String "0xXXXXXXXX": otto cifre hex, tutti i bit 32 Integer. Valore negativo rappresentato
# nel codice aggiuntivo.

Sub Main()
    # Per rappresentare un numero è sufficiente la conversione; viene verificata la presenza dell'oggetto UO.Exists
    # separatamente.

    # Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata separatamente da UO.Exists.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Per rappresentare un numero è sufficiente la conversione; la presenza dell'oggetto viene verificata separatamente da UO.Exists.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
