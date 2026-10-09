# UO.SendGumpSelect

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Invia ButtonID per il server selezionato gump.

## Sintassi esatta

```text
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
```

## Parametri

- `triggerId` — Integer o stringa numerica - server ButtonID. 0 di solito significa chiusura/fallimento, ma l'azione esatta è determinata dal server. Non è necessario uno ButtonID visibile nell'albero.
- `gumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere. Utilizzato solo nella forma a due argomenti (gumpIndex, triggerId).
- `serial` — Nei moduli con argomenti 3/4: numerico 32-bit serial. 0 o -1 disabilita il filtro serial; i restanti numeri, compresi quelli negativi con il bit più significativo, vengono confrontati esattamente.
- `gumpId` — Nei moduli con argomenti 3/4: numerico 32-bit GumpID. 0 o -1 disabilita il filtro GumpID. Sono consentite stringhe Hex; i nomi AddObject non sono ammessi qui.
- `timeout` — Quarto argomento opzionale, Integer millisecondi di attesa per una coppia ID corrispondente. Per impostazione predefinita, 0 è un tentativo immediato; il negativo è limitato a 0. Intervallo di ripetizione del test 20 ms.

## Restituisce

Integer - 1, se viene trovato un gump del server live e viene chiamata la risposta; 0 se la finestra non viene trovata prima della scadenza del timeout. Non restituisce lo ID selezionato e non attende la conferma del risultato da parte del server.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Un argomento seleziona il gump precedentemente selezionato da questo script; se è chiuso/non selezionato - l'ultimo elemento dell'elenco corrente. Due argomenti specificano un indice rigoroso. Tre/quattro: una coppia di ID con filtri.
- La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SendGumpSelect

Invia ButtonID per il server gump selezionato.

Moduli registrati:
```text
UO.SendGumpSelect(triggerId:Integer) -> Integer
UO.SendGumpSelect(triggerId:String) -> Integer
UO.SendGumpSelect(gumpIndex:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any) -> Integer
UO.SendGumpSelect(serial:Any, gumpId:Any, triggerId:Any, timeout:Any) -> Integer
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
public int SendGumpSelect(string triggerId) => SendGumpSelect(NumberConversions.ToInt(triggerId));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SendGumpSelect`.

#### 2. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Un argomento seleziona il gump precedentemente selezionato da questo script; se è chiuso/non selezionato - l'ultimo elemento dell'elenco corrente. Due argomenti specificano un indice rigoroso. Tre/quattro: una coppia di ID con filtri.

Frammento testato C#:
```csharp
public int SendGumpSelect(int triggerId) => bridge.SendGumpSelect(triggerId);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SendGumpSelect`.

#### 3. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(InjectionValue gumpIndex, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(gumpIndex), NumberConversions.ToInt(triggerId));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SendGumpSelect`.

#### 4. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId), NumberConversions.ToInt(triggerId));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SendGumpSelect`.

#### 5. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(InjectionValue serial, InjectionValue gumpId, InjectionValue triggerId, InjectionValue timeout)
            => bridge.SendGumpSelect(NumberConversions.ToInt(serial), NumberConversions.ToInt(gumpId),
                NumberConversions.ToInt(triggerId), Math.Max(0, NumberConversions.ToInt(timeout)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SendGumpSelect`.

#### 6. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(int triggerId) => Invoke(() =>
        {
            Gump gump = _selectedServerGump != null && !_selectedServerGump.IsDisposed
                ? _selectedServerGump : ServerGumpsUnsafe().LastOrDefault();
            return SendGumpButtonUnsafe(gump, triggerId, "no active server gump");
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SendGumpSelect`.

#### 7. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(int gumpIndex, int triggerId) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(gumpIndex);
            return SendGumpButtonUnsafe(gump, triggerId, $"gump index {gumpIndex} was not found");
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SendGumpSelect`.

#### 8. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId)
            => SendGumpSelect(serial, gumpId, triggerId, 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SendGumpSelect`.

#### 9. SendGumpSelect

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere una risposta diretta del server con un cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

Frammento testato C#:
```csharp
public int SendGumpSelect(int serial, int gumpId, int triggerId, int timeoutMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, timeoutMs));
            do
            {
                int sent = Invoke(() => SendGumpButtonUnsafe(ServerGumpsUnsafe().LastOrDefault(item =>
                    (serial is 0 or -1 || item.LocalSerial == unchecked((uint)serial))
                    && (gumpId is 0 or -1 || item.ServerSerial == unchecked((uint)gumpId))), triggerId, string.Empty));
                if (sent != 0)
                    return sent;
                if (DateTime.UtcNow >= deadline)
                    break;
                Wait(20);
            }
            while (true);

            Error($"UO.SendGumpSelect: gump serial=0x{serial:X8}, id=0x{gumpId:X8} was not found");
            return 0;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SendGumpSelect`.

Integer - 1, se viene trovato un gump del server live e viene chiamata la risposta; 0 se la finestra non viene trovata prima della scadenza del timeout. Non restituisce lo ID selezionato e non attende la conferma del risultato da parte del server.


## Esempi

### Rispondi alla finestra selezionata

```vb
# Rispondi alla finestra selezionata
#
# Invia ButtonID per il server selezionato gump.
#
# Integer - 1, se viene trovato un gump del server live e viene chiamata la risposta; 0 se la finestra non viene trovata
# prima che l'attesa scada. Non restituisce lo ID selezionato e non attende la conferma del risultato da parte del server.

SUB Main()
    # SelectGump seleziona tipo/serial 0x12345678 oppure segnala assenza; 100-ButtonID.
    # Se non c'è più una finestra selezionata, il modulo con un argomento utilizza l'ultima finestra disponibile. Per
    # Per un'identità rigorosa, utilizzare il modulo con due ID.

    UO.SelectGump(0x12345678)
    VAR sent = UO.SendGumpSelect(100)
    UO.Print(STR(sent))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- SelectGump seleziona tipo/serial 0x12345678 oppure segnala assenza; 100-ButtonID.
- Se non c'è più una finestra selezionata, il modulo con un argomento utilizza l'ultima finestra disponibile. Per un'identità rigorosa, utilizzare un modulo con due ID.

### Rispondi al primo elemento dell'elenco

```vb
# Rispondi al primo elemento dell'elenco
#
# Invia ButtonID per il server selezionato gump.
#
# Integer - 1, se viene trovato un gump del server live e viene chiamata la risposta; 0 se la finestra non viene trovata
# prima che l'attesa scada. Non restituisce lo ID selezionato e non attende la conferma del risultato da parte del server.

SUB Main()
    # 0 - indice, 100 - ButtonID. Questo non è serial=0 e nemmeno GumpID=100.

    VAR sent = UO.SendGumpSelect(0, 100)
    IF sent = 0 THEN
        UO.Print('No gump at index zero')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 - indice, 100 - ButtonID. Questo non è serial=0 e nemmeno GumpID=100.

### Rispondi specificamente alla finestra dalla foto

```vb
# Rispondi specificamente alla finestra dalla foto
#
# Invia ButtonID per il server selezionato gump.
#
# Integer - 1, se viene trovato un gump del server live e viene chiamata la risposta; 0 se la finestra non viene trovata
# prima che l'attesa scada. Non restituisce lo ID selezionato e non attende la conferma del risultato da parte del server.

SUB Main()
    # info[0] - serial, info[1] - GumpID, 100 - ButtonID. La modifica dell'indice non reindirizzerà la risposta
    # ad altro tipo/proprietario.
    # Serial/GumpID con valori 0/-1 sono filtri senza limitazione; le coppie identiche non lo sono
    # distinguere tra le istanze riaperte.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR sent = UO.SendGumpSelect(info[0], info[1], 100)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. La modifica dell'indice non reindirizzerà la risposta a un tipo/proprietario diverso.
- Serial/GumpID con valori 0/-1 sono filtri senza limitazione; le coppie identiche non distinguono le istanze riaperte.

### Aspettatevi un tipo specifico

```vb
# Aspettatevi un tipo specifico
#
# Invia ButtonID per il server selezionato gump.
#
# Integer - 1, se viene trovato un gump del server live e viene chiamata la risposta; 0 se la finestra non viene trovata
# prima che l'attesa scada. Non restituisce lo ID selezionato e non attende la conferma del risultato da parte del server.

SUB Main()
    # 0 disabilita il filtro serial; 0x87654321: ID esatto con il bit più significativo; 100 - pulsante; 2000 —
    # attesa massima in ms. Non utilizzato come wildcard incondizionato.

    VAR sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000)
    UO.Print(STR(sent))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 disabilita il filtro serial; 0x87654321 - ID esatto con il bit più significativo; 100 - pulsante; 2000: attesa massima in ms. Non utilizzato come wildcard incondizionato.

---

[ru](API-UO-SendGumpSelect) · [en](API-UO-SendGumpSelect-en) · [uk](API-UO-SendGumpSelect-uk) · [de](API-UO-SendGumpSelect-de) · [fr](API-UO-SendGumpSelect-fr) · [it](API-UO-SendGumpSelect-it) · [es](API-UO-SendGumpSelect-es) · [zh-tw](API-UO-SendGumpSelect-zh-tw) · [ja](API-UO-SendGumpSelect-ja) · [ko](API-UO-SendGumpSelect-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
