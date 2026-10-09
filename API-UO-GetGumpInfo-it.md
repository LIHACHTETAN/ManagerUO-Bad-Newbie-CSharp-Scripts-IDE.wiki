# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un’istantanea coerente di un gump del server e dei suoi controlli.

## Sintassi esatta

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Parametri

- `GumpIndex` — Integer obbligatorio: indice da 0 a GetGumpsCount()-1, non serial né GumpID. Un indice negativo o fuori elenco non è valido. Apertura, chiusura o riordino delle finestre possono cambiarlo.

## Restituisce

Array con cinque campi: [0] Integer serial; [1] Integer GumpID; [2] Array<String> di testi non vuoti; [3] Array<String> di descrizioni dei pulsanti normali; [4] Array<String> di tutti i controlli attivi, inclusi quelli annidati. Un gump non valido, chiuso o ignorato restituisce []. Gli ID con bit più alto sono Integer negativi; Hex ne mostra i bit.

## Comportamento

- Tutti i dati vengono copiati in una richiesta al thread di gioco. Modifiche o chiusure successive non cambiano gli array salvati. Sono inclusi solo gump attivi del server, non finestre locali di zaino, mappa o impostazioni.
- Questo array BASIC non è il record Pascal TGumpInfo né il pacchetto originale del layout. Le descrizioni includono tipo, page, ID, X/Y e dimensioni; i pulsanti aggiungono ButtonID, action, toPage e grafica; i selettori checked e inactive/active. Il testo può contenere spazi e =. I pulsanti di opzione sono in [4], non [3].
- AddGumpIgnoreByID/BySerial nascondono questo risultato nello script corrente; ClearGumpsIgnore rimuove il filtro. GetGumpsCount non cambia. Anche un gump esistente può avere array di testo vuoti. Usare GetArrayLength, non Len, per la lunghezza degli array.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Restituisce un'istantanea coerente degli identificatori e degli elementi di un singolo server gump. In questa fase vengono chiamati `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines`. Lo stato di `IgnoredGumpIds`, `IgnoredGumpSerials` viene letto o modificato. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. L'intera istantanea viene copiata in una richiesta del thread di gioco. La modifica/chiusura della finestra dopo il ritorno non modifica l'array salvato. Questo è il formato del progetto BASIC API, non Pascal TGumpInfo: i campi con nome Pascal non sono supportati. Gli elementi sono rappresentati da stringhe che descrivono i controlli correnti e non dal pacchetto di markup originale. La descrizione del comando indica tipo, pagina, ID, X/Y, dimensioni. I pulsanti contengono inoltre ButtonID, action, toPage e graphic; interruttori - ID, checked, inactive/active. I testi possono contenere spazi e =; La stringa non può essere analizzata incondizionatamente tramite spazi. AddGumpIgnoreByID/AddGumpIgnoreBySerial nasconde il risultato solo di questa lettura nello script corrente; Lo ClearGumpsIgnore rimuove questi filtri. GetGumpsCount non diminuisce.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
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

#### 4. GetGumpId

Il metodo `GetGumpId` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpId`.

#### 5. GetGumpSerial

Il metodo `GetGumpSerial` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpSerial`.

#### 6. GetGumpTextLines

Il metodo `GetGumpTextLines` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

Il metodo `GetGumpButtonsDescription` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

Il metodo `GetGumpFullLines` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpFullLines`.

Risultato del comando esterno: Array - esattamente cinque elementi: [0] Integer serial; [1] Integer GumpID; [2] Array<String> testi non vuoti; [3] Array<String> descrizioni dei pulsanti normali; [4] Array<String> descrizioni di tutti gli elementi viventi, compresi quelli annidati. Un gump non valido/chiuso o ignorato da questo script produce un array vuoto []. ID con il bit più significativo è rappresentato da Integer negativo. Un array di testo vuoto di per sé non significa che non ci sia una finestra.


## Esempi

### Leggere entrambi gli ID

```vb
# Leggere entrambi gli ID
#
# Legge un’istantanea coerente di un gump del server e dei suoi controlli.
#
# Array con cinque campi: [0] Integer serial; [1] Integer GumpID; [2] Array<String> di testi non
# vuoti; [3] Array<String> di descrizioni dei pulsanti normali; [4] Array<String> di tutti i
# controlli attivi, inclusi quelli annidati. Un gump non valido, chiuso o ignorato restituisce
# []. Gli ID con bit più alto sono Integer negativi; Hex ne mostra i bit.

SUB Main()
    # 0 seleziona il primo gump del server. Verificare GetArrayLength(info)=5 prima di accedere ai
    # campi. info[0] è serial, info[1] è GumpID della stessa istantanea.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 seleziona il primo gump del server. Verificare GetArrayLength(info)=5 prima di accedere ai campi. info[0] è serial, info[1] è GumpID della stessa istantanea.

### Elencare i veri ButtonID

```vb
# Elencare i veri ButtonID
#
# Legge un’istantanea coerente di un gump del server e dei suoi controlli.
#
# Array con cinque campi: [0] Integer serial; [1] Integer GumpID; [2] Array<String> di testi non
# vuoti; [3] Array<String> di descrizioni dei pulsanti normali; [4] Array<String> di tutti i
# controlli attivi, inclusi quelli annidati. Un gump non valido, chiuso o ignorato restituisce
# []. Gli ID con bit più alto sono Integer negativi; Hex ne mostra i bit.

SUB Main()
    # info[3] contiene descrizioni di pulsanti. i è l’indice della riga; il campo ButtonID della
    # descrizione è l’ID da usare nella risposta. I pulsanti di opzione appartengono all’elenco
    # completo.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- info[3] contiene descrizioni di pulsanti. i è l’indice della riga; il campo ButtonID della descrizione è l’ID da usare nella risposta. I pulsanti di opzione appartengono all’elenco completo.

### Conservare il testo prima della chiusura

```vb
# Conservare il testo prima della chiusura
#
# Legge un’istantanea coerente di un gump del server e dei suoi controlli.
#
# Array con cinque campi: [0] Integer serial; [1] Integer GumpID; [2] Array<String> di testi non
# vuoti; [3] Array<String> di descrizioni dei pulsanti normali; [4] Array<String> di tutti i
# controlli attivi, inclusi quelli annidati. Un gump non valido, chiuso o ignorato restituisce
# []. Gli ID con bit più alto sono Integer negativi; Hex ne mostra i bit.

SUB Main()
    # info[2] è una copia del testo. CloseSimpleGump(0) chiude localmente solo senza NoClose e non
    # restituisce un valore. Il testo salvato resta disponibile; verificare la lunghezza prima di
    # texts[0].

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- info[2] è una copia del testo. CloseSimpleGump(0) chiude localmente solo senza NoClose e non restituisce un valore. Il testo salvato resta disponibile; verificare la lunghezza prima di texts[0].

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
