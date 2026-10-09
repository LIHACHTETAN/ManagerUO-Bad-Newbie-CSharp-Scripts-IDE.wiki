# UO.GetGumpTextLines

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori gump del server.

## Sintassi esatta

```text
UO.GetGumpTextLines(GumpIndex:Any) -> Array
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.

## Restituisce

Array<String> - testi non vuoti di etichette, HTML, campi di input ed etichette di pulsanti di opzione. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il controllo ID.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Solo testo; ButtonID, dimensioni e struttura non incluse. Non stampa nulla in più.
- GetGumpTextLines non apre una finestra di testo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori gump del server. In questa fase vengono chiamati `GetGumpTextLines`. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. Solo testo; ButtonID, dimensioni e struttura non incluse. Non stampa nulla in più. GetGumpTextLines non apre una finestra di testo.

```csharp
case "getgumptextlines": return StringArray(bridge.GetGumpTextLines(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. StringArray

Il metodo `StringArray` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `StringArray`.

#### 3. StringArray

Il metodo `StringArray` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `StringArray`.

#### 4. GetGumpTextLines

Il metodo `GetGumpTextLines` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpTextLines`.

Risultato del comando esterno: Array<String> - testi non vuoti di etichette, HTML, campi di input e etichette di commutazione. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il controllo ID.


## Esempi

### Leggi la prima riga

```vb
# Leggi la prima riga
#
# Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori
# gump del server.
#
# Array<String> - testi non vuoti di etichette, HTML, campi di input ed etichette di pulsanti di
# opzione. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia
# con 0; non è il controllo ID.

SUB Main()
    # 0 — indice della finestra. GetArrayLength verifica la presenza della stringa prima di chiamare
    # lines[0].

    # 0 — indice della finestra. GetArrayLength verifica la presenza della stringa prima di chiamare lines[0].
    VAR lines = UO.GetGumpTextLines(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 — indice della finestra. GetArrayLength verifica la presenza della stringa prima di chiamare lines[0].

### Attraversa tutte le linee senza finestra automatica

```vb
# Attraversa tutte le linee senza finestra automatica
#
# Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori
# gump del server.
#
# Array<String> - testi non vuoti di etichette, HTML, campi di input ed etichette di pulsanti di
# opzione. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia
# con 0; non è il controllo ID.

SUB Main()
    # SetSilentMode(1) disabilita la finestra di testo aggiuntiva. L'esplicito Print nell'esempio
    # restituisce ancora stringhe.
    # i — indice dell'array; Prendere ID del pulsante/interruttore desiderato dalla descrizione
    # corrispondente.

    # SetSilentMode(1) disabilita la finestra di testo aggiuntiva. L'esplicito Print nell'esempio restituisce ancora stringhe.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpTextLines(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- SetSilentMode(1) disabilita la finestra di testo aggiuntiva. L'esplicito Print nell'esempio restituisce ancora stringhe.
- i — indice dell'array; Prendere ID del pulsante/interruttore desiderato dalla descrizione corrispondente.

### Leggi gli stessi dati in un'unica istantanea

```vb
# Leggi gli stessi dati in un'unica istantanea
#
# Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori
# gump del server.
#
# Array<String> - testi non vuoti di etichette, HTML, campi di input ed etichette di pulsanti di
# opzione. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia
# con 0; non è il controllo ID.

SUB Main()
    # GetGumpInfo restituisce lo ID corrispondente e tre array. Il campo [4] contiene descrizioni
    # complete; [2] - testi, [3] - pulsanti.

    # GetGumpInfo restituisce lo ID corrispondente e tre array. Il campo [4] contiene descrizioni complete; [2] - testi, [3] - pulsanti.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetGumpInfo restituisce lo ID corrispondente e tre array. Il campo [4] contiene descrizioni complete; [2] - testi, [3] - pulsanti.

---

[ru](API-UO-GetGumpTextLines) · [en](API-UO-GetGumpTextLines-en) · [uk](API-UO-GetGumpTextLines-uk) · [de](API-UO-GetGumpTextLines-de) · [fr](API-UO-GetGumpTextLines-fr) · [it](API-UO-GetGumpTextLines-it) · [es](API-UO-GetGumpTextLines-es) · [zh-tw](API-UO-GetGumpTextLines-zh-tw) · [ja](API-UO-GetGumpTextLines-ja) · [ko](API-UO-GetGumpTextLines-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
