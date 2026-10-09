# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea una stringa da spazi regolari.

## Sintassi esatta

```text
Space(count:Integer) -> String
```

## Parametri

- `count` — Numero di spazi U+0020. <=0 restituisce una stringa vuota. Valori più grandi richiedono una quantità adeguata di memoria.

## Restituisce

String da spazi count o una stringa vuota con count<=0. Questa non è una pausa nell'esecuzione.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Register

Crea una stringa da spazi regolari. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Register`.

Risultato del comando esterno: String da spazi count, oppure una riga vuota con count<=0. Questa non è una pausa nell'esecuzione.


## Esempi

### Firme divise

```vb
# Firme divise
#
# Crea una stringa da spazi regolari.
#
# String da spazi count o una stringa vuota con count<=0. Questa non è una pausa
# nell'esecuzione.

SUB Main()
    # count=3 inserisce tre spazi tra A e B.
    # Risultato previsto: stringa A B. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # count=3 inserisce tre spazi tra A e B.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- count=3 inserisce tre spazi tra A e B.
- Risultato previsto: stringa A B. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Controlla la lunghezza

```vb
# Controlla la lunghezza
#
# Crea una stringa da spazi regolari.
#
# String da spazi count o una stringa vuota con count<=0. Questa non è una pausa
# nell'esecuzione.

SUB Main()
    # Cinque spazi occupano cinque unità UTF-16.
    # Risultato atteso: 5. result memorizza il risultato dell'espressione; Print lo mostra solo.

    # Cinque spazi occupano cinque unità UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cinque spazi occupano cinque unità UTF-16.
- Risultato atteso: 5. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Quantità nulla

```vb
# Quantità nulla
#
# Crea una stringa da spazi regolari.
#
# String da spazi count o una stringa vuota con count<=0. Questa non è una pausa
# nell'esecuzione.

SUB Main()
    # Zero crea una stringa vuota.
    # Risultato atteso: 0. result memorizza il risultato dell'espressione; Print lo mostra solo.

    # Zero crea una stringa vuota.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Zero crea una stringa vuota.
- Risultato atteso: 0. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
