# UO.GetGumpID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'identificatore del tipo di finestra GumpID dall'indice Gump del server.

## Sintassi esatta

```text
UO.GetGumpID(GumpIndex:Any) -> Integer
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.

## Restituisce

Integer — Identificatore 32-bit del tipo di finestra GumpID. 0 è un indice non valido (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è lo type di un articolo o un indice.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Per una coppia abbinata serial/GumpID, utilizzare uno GetGumpInfo: campi info[0] e info[1].

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge l'identificatore del tipo di finestra GumpID dall'indice Gump del server. In questa fase vengono chiamati `GetGumpId`. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. Per una coppia serial/GumpID abbinata, utilizzare uno GetGumpInfo: campi info[0] e info[1].

```csharp
case "getgumpid": return new InjectionValue(bridge.GetGumpId(Arg(0)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetGumpId

Il metodo `GetGumpId` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpId`.

Risultato del comando esterno: Integer - Identificatore 32-bit del tipo di finestra GumpID. 0 è un indice non valido (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è lo type di un articolo o un indice.


## Esempi

### Mostra da ID a hex

```vb
# Mostra da ID a hex
#
# Legge l'identificatore del tipo di finestra GumpID dall'indice Gump del server.
#
# Integer — Identificatore 32-bit del tipo di finestra GumpID. 0 è un indice non valido
# (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più
# significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è
# lo type di un articolo o un indice.

SUB Main()
    # 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del
    # negativo Integer.

    # 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del negativo Integer.
    VAR value = UO.GetGumpID(0)
    UO.Print(Hex(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è il primo indice dell'elenco dei server. Hex memorizza la rappresentazione in bit del negativo Integer.

### Leggi il campo dallo snapshot

```vb
# Leggi il campo dallo snapshot
#
# Legge l'identificatore del tipo di finestra GumpID dall'indice Gump del server.
#
# Integer — Identificatore 32-bit del tipo di finestra GumpID. 0 è un indice non valido
# (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più
# significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è
# lo type di un articolo o un indice.

SUB Main()
    # Il campo [1] contiene l'identificatore del tipo di finestra GumpID; l'istantanea contiene
    # contemporaneamente sia elementi ID che elementi finestra.

    # Il campo [1] contiene l'identificatore del tipo di finestra GumpID; l'istantanea contiene contemporaneamente sia elementi ID che elementi finestra.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR value = info[1]
        UO.Print(Hex(value))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il campo [1] contiene l'identificatore del tipo di finestra GumpID; l'istantanea contiene contemporaneamente sia elementi ID che elementi finestra.

### Limite della lista di controllo

```vb
# Limite della lista di controllo
#
# Legge l'identificatore del tipo di finestra GumpID dall'indice Gump del server.
#
# Integer — Identificatore 32-bit del tipo di finestra GumpID. 0 è un indice non valido
# (serial=0 potrebbe essere presente anche nella finestra stessa). Quando è impostato il bit più
# significativo, Integer è negativo: utilizzare Hex(value) per la visualizzazione. Questo non è
# lo type di un articolo o un indice.

SUB Main()
    # Con un elenco immutabile, count è dopo l'ultimo indice, quindi missing=0. L'ultimo indice
    # valido è count-1.

    # Con un elenco immutabile, count è dopo l'ultimo indice, quindi missing=0. L'ultimo indice valido è count-1.
    VAR count = UO.GetGumpsCount()
    VAR missing = UO.GetGumpID(count)
    UO.Print(Hex(missing))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Con un elenco immutabile, count è dopo l'ultimo indice, quindi missing=0. L'ultimo indice valido è count-1.

---

[ru](API-UO-GetGumpID) · [en](API-UO-GetGumpID-en) · [uk](API-UO-GetGumpID-uk) · [de](API-UO-GetGumpID-de) · [fr](API-UO-GetGumpID-fr) · [it](API-UO-GetGumpID-it) · [es](API-UO-GetGumpID-es) · [zh-tw](API-UO-GetGumpID-zh-tw) · [ja](API-UO-GetGumpID-ja) · [ko](API-UO-GetGumpID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
