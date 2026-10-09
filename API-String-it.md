# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ripete un carattere un numero specificato di volte.

## Sintassi esatta

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## Parametri

- `count` — Numero di ripetizioni; <=0 restituisce una stringa vuota. Numeri molto grandi richiedono molta memoria.
- `value` — La forma della stringa prende solo il primo UTF-16 da value, la stringa vuota seleziona NUL. La forma numerica limita characterCode all'intervallo 0..65535; questo è uno UTF-16 char, al contrario di Chr con il codice Unicode completo.
- `characterCode` — La forma della stringa prende solo il primo UTF-16 da value, la stringa vuota seleziona NUL. La forma numerica limita characterCode all'intervallo 0..65535; questo è uno UTF-16 char, al contrario di Chr con il codice Unicode completo.

## Restituisce

String - count ripetizioni di uno char. La riga "abc" ripete solo "a", non l'intero testo. Per un carattere Unicode completo esterno a BMP, questo comando non sostituisce Chr.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BasicString

Ripete un carattere un numero specificato di volte. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicString`.

#### 2. BasicString

Il metodo `BasicString` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicString`.

Risultato del comando esterno: String - count ripetizioni di uno char. La riga "abc" ripete solo "a", non l'intero testo. Per un carattere Unicode completo esterno a BMP, questo comando non sostituisce Chr.


## Esempi

### linea di demarcazione

```vb
# linea di demarcazione
#
# Ripete un carattere un numero specificato di volte.
#
# String - count ripetizioni di uno char. La riga "abc" ripete solo "a", non l'intero testo. Per
# un carattere Unicode completo esterno a BMP, questo comando non sostituisce Chr.

SUB Main()
    # count=5, value="-".
    # Risultato previsto: stringa -----. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- count=5, value="-".
- Risultato previsto: stringa -----. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Codice carattere numerico

```vb
# Codice carattere numerico
#
# Ripete un carattere un numero specificato di volte.
#
# String - count ripetizioni di uno char. La riga "abc" ripete solo "a", non l'intero testo. Per
# un carattere Unicode completo esterno a BMP, questo comando non sostituisce Chr.

SUB Main()
    # characterCode=65 significa A, count=3.
    # Risultato previsto: stringa AAA. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # characterCode=65 significa A, count=3.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- characterCode=65 significa A, count=3.
- Risultato previsto: stringa AAA. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Stringa di più caratteri

```vb
# Stringa di più caratteri
#
# Ripete un carattere un numero specificato di volte.
#
# String - count ripetizioni di uno char. La riga "abc" ripete solo "a", non l'intero testo. Per
# un carattere Unicode completo esterno a BMP, questo comando non sostituisce Chr.

SUB Main()
    # Viene presa solo la prima unità UTF-16 da value.
    # Risultato previsto: stringa aaa. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # Viene presa solo la prima unità UTF-16 da value.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene presa solo la prima unità UTF-16 da value.
- Risultato previsto: stringa aaa. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
