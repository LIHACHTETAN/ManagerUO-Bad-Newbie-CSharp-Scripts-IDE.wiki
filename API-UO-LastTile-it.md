# UO.LastTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'ultimo target tile salvato.

## Sintassi esatta

```text
UO.LastTile() -> String
UO.LastTile(index:Any) -> Integer
```

## Parametri

- `index` — Opzionale Integer 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Fuori portata - 0. Senza indice, viene restituita la riga dell'intero record.

## Restituisce

Senza argomenti String "graphic X Y Z" con campi decimali; con index - Integer di un campo. La voce mancante/breve è riempita con zeri.

## Comportamento

- NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare una coordinata/graphic reale o nessun campo.
- Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. LastTile

Legge l'ultimo target tile salvato.

NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare una coordinata/graphic reale o nessun campo.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `LastTile`.

#### 2. NormalizeLastTile

NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare una coordinata/graphic reale o nessun campo.

Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `NormalizeLastTile`.

#### 3. LastTile

Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.

Senza argomenti String "graphic X Y Z" con campi decimali; con index - Integer di un campo. La voce mancante/breve è riempita con zeri.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `LastTile`.

Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge l'ultimo target tile salvato.
#
# Senza argomenti String "graphic X Y Z" con campi decimali; con index - Integer di un campo.
# La voce mancante/breve è riempita con zeri.

Sub Main()
    # Legge l'ultimo target tile salvato.

    # Legge l'ultimo target tile salvato.
    UO.Print(UO.LastTile())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge l'ultimo target tile salvato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge l'ultimo target tile salvato.
#
# Senza argomenti String "graphic X Y Z" con campi decimali; con index - Integer di un campo.
# La voce mancante/breve è riempita con zeri.

Sub Main()
    # NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial.
    # Il valore 0 può significare una coordinata/graphic reale o nessun campo.

    # NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare una coordinata/graphic reale o nessun campo.
    UO.Print(UO.LastTile(1))
    UO.Print(UO.LastTile(2))
    UO.Print(UO.LastTile(3))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- NormalizeLastTile completa i campi mancanti fino a quattro. La riga non contiene map/hue/serial. Il valore 0 può significare una coordinata/graphic reale o nessun campo.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge l'ultimo target tile salvato.
#
# Senza argomenti String "graphic X Y Z" con campi decimali; con index - Integer di un campo.
# La voce mancante/breve è riempita con zeri.

Sub Main()
    # Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella.
    # WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.

    # Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.
    Dim graphic = UO.LastTile(0)
    Dim x = UO.LastTile(1)
    Dim y = UO.LastTile(2)
    Dim z = UO.LastTile(3)
    UO.Print(STR(graphic) & " " & STR(x) & " " & STR(y) & " " & STR(z))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il comando legge solo il target tile salvato; non crea target e non seleziona una nuova cella. WaitTargetTile("lasttile") utilizza un controllo di disponibilità dei record separato.

---

[ru](API-UO-LastTile) · [en](API-UO-LastTile-en) · [uk](API-UO-LastTile-uk) · [de](API-UO-LastTile-de) · [fr](API-UO-LastTile-fr) · [it](API-UO-LastTile-it) · [es](API-UO-LastTile-es) · [zh-tw](API-UO-LastTile-zh-tw) · [ja](API-UO-LastTile-ja) · [ko](API-UO-LastTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
