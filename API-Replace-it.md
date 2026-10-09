# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sostituisce tutte le occorrenze esatte di una sottostringa.

## Sintassi esatta

```text
Replace(value:String, search:String, replacement:String) -> String
```

## Parametri

- `value` — Testo di origine.
- `search` — Il testo non vuoto cercato; viene preso in considerazione il caso. Uno search vuoto conserva la stringa originale.
- `replacement` — Testo sostitutivo; una stringa vuota rimuove le corrispondenze.

## Restituisce

String - testo completo dopo le sostituzioni; se non ci sono corrispondenze, la stringa originale. Viene restituito il testo, non il numero di sostituzioni. Le nuove corrispondenze all'interno di replacement non vengono nuovamente sostituite.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BasicReplace

Sostituisce tutte le occorrenze esatte di una sottostringa. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicReplace`.

Risultato del comando esterno: String - testo completo dopo le sostituzioni; se non ci sono corrispondenze, la stringa originale. Viene restituito il testo, non il numero di sostituzioni. Le nuove corrispondenze all'interno di replacement non vengono nuovamente sostituite.


## Esempi

### Sostituire i separatori

```vb
# Sostituire i separatori
#
# Sostituisce tutte le occorrenze esatte di una sottostringa.
#
# String - testo completo dopo le sostituzioni; se non ci sono corrispondenze, la stringa
# originale. Viene restituito il testo, non il numero di sostituzioni. Le nuove corrispondenze
# all'interno di replacement non vengono nuovamente sostituite.

SUB Main()
    # value - elenco; search=","; replacement=";".
    # Risultato previsto: stringa a;b;c. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # value - elenco; search=","; replacement=";".
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- value - elenco; search=","; replacement=";".
- Risultato previsto: stringa a;b;c. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Rimuovi gli spazi

```vb
# Rimuovi gli spazi
#
# Sostituisce tutte le occorrenze esatte di una sottostringa.
#
# String - testo completo dopo le sostituzioni; se non ci sono corrispondenze, la stringa
# originale. Viene restituito il testo, non il numero di sostituzioni. Le nuove corrispondenze
# all'interno di replacement non vengono nuovamente sostituite.

SUB Main()
    # Ogni spazio normale viene sostituito con una stringa vuota.
    # Risultato previsto: stringa abc. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # Ogni spazio normale viene sostituito con una stringa vuota.
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni spazio normale viene sostituito con una stringa vuota.
- Risultato previsto: stringa abc. result memorizza il risultato dell'espressione; Print lo mostra solo.

### La ricerca degli spazi vuoti è sicura

```vb
# La ricerca degli spazi vuoti è sicura
#
# Sostituisce tutte le occorrenze esatte di una sottostringa.
#
# String - testo completo dopo le sostituzioni; se non ci sono corrispondenze, la stringa
# originale. Viene restituito il testo, non il numero di sostituzioni. Le nuove corrispondenze
# all'interno di replacement non vengono nuovamente sostituite.

SUB Main()
    # Uno search vuoto non inserisce x tra i caratteri.
    # Risultato previsto: stringa abc. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # Uno search vuoto non inserisce x tra i caratteri.
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Uno search vuoto non inserisce x tra i caratteri.
- Risultato previsto: stringa abc. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
