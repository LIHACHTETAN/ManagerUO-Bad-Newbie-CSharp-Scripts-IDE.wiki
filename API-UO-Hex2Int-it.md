# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Converte un valore numerico o un testo numerico in Integer.

## Sintassi esatta

```text
UO.Hex2Int(value:Any) -> Integer
```

## Parametri

- `value` — Testo Integer, Decimal, decimal o testo hex con 0x. Sono ammessi spazi attorno ai bordi e al cartello. Le stringhe alias "self"/"lasttarget" non sono consentite qui.

## Restituisce

Integer con punte 32; hex 0xFFFFFFFF dà -1. Decimal viene troncato a zero con un controllo della portata. Array e Unit in NumberConversions.ToInt danno 0.

## Comportamento

- Nonostante il nome, è accettato il testo decimale. Il testo non valido fornisce FormatException, tipo non supportato: InvalidCastException; overflow Decimal - errore di conversione.
- Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Hex2Int

Converte un valore numerico o un testo numerico in Integer.

Nonostante il nome, è accettato il testo decimale. Il testo non valido fornisce FormatException, tipo non supportato: InvalidCastException; overflow Decimal - errore di conversione.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Hex2Int`.

#### 2. ToInt

Nonostante il nome, è accettato il testo decimale. Il testo non valido fornisce FormatException, tipo non supportato: InvalidCastException; overflow Decimal - errore di conversione.

Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; funzione `ToInt`.

#### 3. TryStr2Int

Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

Integer con punte 32; hex 0xFFFFFFFF dà -1. Decimal viene troncato a zero con un controllo della portata. Array e Unit in NumberConversions.ToInt danno 0.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; funzione `TryStr2Int`.

Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Converte un valore numerico o un testo numerico in Integer.
#
# Integer con punte 32; hex 0xFFFFFFFF dà -1. Decimal viene troncato a zero con un controllo della portata.
# Array e Unit in NumberConversions.ToInt danno 0.

Sub Main()
    # Converte un valore numerico o un testo numerico in Integer.

    # Converte un valore numerico o un testo numerico in Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Converte un valore numerico o un testo numerico in Integer.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Converte un valore numerico o un testo numerico in Integer.
#
# Integer con punte 32; hex 0xFFFFFFFF dà -1. Decimal viene troncato a zero con un controllo della portata.
# Array e Unit in NumberConversions.ToInt danno 0.

Sub Main()
    # Nonostante il nome, è accettato il testo decimale. Il testo errato dà FormatException,
    # tipo non supportato: InvalidCastException; overflow Decimal - errore di conversione.

    # Nonostante il nome, è accettato il testo decimale. Il testo non valido fornisce FormatException, tipo non supportato: InvalidCastException; overflow Decimal - errore di conversione.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nonostante il nome, è accettato il testo decimale. Il testo non valido fornisce FormatException, tipo non supportato: InvalidCastException; overflow Decimal - errore di conversione.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Converte un valore numerico o un testo numerico in Integer.
#
# Integer con punte 32; hex 0xFFFFFFFF dà -1. Decimal viene troncato a zero con un controllo della portata.
# Array e Unit in NumberConversions.ToInt danno 0.

Sub Main()
    # Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

    # Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Formattazione inversa: UO.Int2Hex. Una trasformazione non prova l'esistenza di un oggetto.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
