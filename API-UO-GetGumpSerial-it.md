# UO.GetGumpSerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge serial dell'istanza/proprietario della finestra in base all'indice Gump del server.

## Sintassi esatta

```text
UO.GetGumpSerial(GumpIndex:Any) -> Integer
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.

## Restituisce

Integer - 32-bit serial dell'istanza/proprietario della finestra. 0 è un indice non valido (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è lo type di un articolo o un indice.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Per una coppia abbinata serial/GumpID, utilizzare uno GetGumpInfo: campi info[0] e info[1].

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge serial dell'istanza/proprietario della finestra in base all'indice Gump del server. In questa fase vengono chiamati `GetGumpSerial`. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. Per una coppia serial/GumpID abbinata, utilizzare uno GetGumpInfo: campi info[0] e info[1].

```csharp
case "getgumpserial": return new InjectionValue(bridge.GetGumpSerial(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetGumpSerial

Il metodo `GetGumpSerial` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpSerial`.

Risultato del comando esterno: Integer - 32-bit serial dell'istanza/proprietario della finestra. 0 è un indice non valido (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è lo type di un articolo o un indice.


## Esempi

### Mostra da ID a hex

```vb
# Mostra da ID a hex
#
# Legge serial dell'istanza/proprietario della finestra in base all'indice Gump del server.
#
# Integer - 32-bit serial dell'istanza/proprietario della finestra. 0 è un indice non valido
# (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più
# significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è
# lo type di un articolo o un indice.

SUB Main()
    # 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del
    # negativo Integer.

    # 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del negativo Integer.
    VAR value = UO.GetGumpSerial(0)
    UO.Print(Hex(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del negativo Integer.

### Leggi il campo dallo snapshot

```vb
# Leggi il campo dallo snapshot
#
# Legge serial dell'istanza/proprietario della finestra in base all'indice Gump del server.
#
# Integer - 32-bit serial dell'istanza/proprietario della finestra. 0 è un indice non valido
# (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più
# significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è
# lo type di un articolo o un indice.

SUB Main()
    # Il campo [0] contiene serial dell'istanza/proprietario della finestra; l'istantanea contiene
    # contemporaneamente sia elementi ID che elementi finestra.

    # Il campo [0] contiene serial dell'istanza/proprietario della finestra; l'istantanea contiene contemporaneamente sia elementi ID che elementi finestra.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[0]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il campo [0] contiene serial dell'istanza/proprietario della finestra; l'istantanea contiene contemporaneamente sia elementi ID che elementi finestra.

### Limite della lista di controllo

```vb
# Limite della lista di controllo
#
# Legge serial dell'istanza/proprietario della finestra in base all'indice Gump del server.
#
# Integer - 32-bit serial dell'istanza/proprietario della finestra. 0 è un indice non valido
# (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più
# significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è
# lo type di un articolo o un indice.

SUB Main()
    # Con un elenco immutabile, count è dopo l'ultimo indice, quindi missing=0. L'ultimo indice
    # valido è count-1.

    # Con un elenco immutabile, count è dopo l'ultimo indice, quindi missing=0. L'ultimo indice valido è count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpSerial(count)
    UO.Print(Hex(missing))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Con un elenco immutabile, count è dopo l'ultimo indice, quindi missing=0. L'ultimo indice valido è count-1.

---

[ru](API-UO-GetGumpSerial) · [en](API-UO-GetGumpSerial-en) · [uk](API-UO-GetGumpSerial-uk) · [de](API-UO-GetGumpSerial-de) · [fr](API-UO-GetGumpSerial-fr) · [it](API-UO-GetGumpSerial-it) · [es](API-UO-GetGumpSerial-es) · [zh-tw](API-UO-GetGumpSerial-zh-tw) · [ja](API-UO-GetGumpSerial-ja) · [ko](API-UO-GetGumpSerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
