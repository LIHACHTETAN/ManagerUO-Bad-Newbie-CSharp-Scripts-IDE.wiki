# UO.GumpExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Verifica la presenza del server Gump utilizzando un selettore o la coppia esatta serial/GumpID.

## Sintassi esatta

```text
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
UO.GumpExists(id:Any) -> Integer
```

## Parametri

- `id` — Forma ad un argomento: numerico serial, GumpID o indice con 0. -1 non seleziona l'ultimo gump qui.
- `firstId` — Forma a due argomenti: numerico 32-bit serial, incluso Integer negativo con il bit più significativo.
- `secondId` — Forma a due argomenti: 32-bit esatto GumpID. 0 è il numero esatto, non wildcard. Solo -1 torna al controllo ad argomento singolo firstId come serial/GumpID/indice.

## Restituisce

Integer — 1, se la finestra corrispondente esiste adesso; 0 altrimenti. Non restituisce l'indice, serial o il numero di corrispondenze.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Il controllo non seleziona una finestra e non la riserva. La coppia ID viene controllata nel suo insieme; ID con il bit più significativo non disabilita il filtro.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GumpExists

Verifica la presenza del server Gump utilizzando un selettore o la coppia esatta serial/GumpID.

Moduli registrati:
```text
UO.GumpExists(id:Any) -> Integer
UO.GumpExists(firstId:Any, secondId:Any) -> Integer
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
public int GumpExists(InjectionValue id) => bridge.GumpExists(NumberConversions.ToInt(id), -1);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GumpExists`.

#### 2. GumpExists

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il controllo non seleziona una finestra e non la riserva. La coppia ID viene controllata nel suo insieme; ID con il bit più significativo non disabilita il filtro.

Frammento testato C#:
```csharp
public int GumpExists(InjectionValue firstId, InjectionValue secondId)
            => bridge.GumpExists(NumberConversions.ToInt(firstId), NumberConversions.ToInt(secondId));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GumpExists`.

#### 3. GumpExists

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il controllo non seleziona una finestra e non la riserva. La coppia ID viene controllata nel suo insieme; ID con il bit più significativo non disabilita il filtro.

Frammento testato C#:
```csharp
public int GumpExists(int firstId, int secondId) => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (secondId != -1)
            {
                return gumps.Any(g => g.LocalSerial == (uint)firstId && g.ServerSerial == (uint)secondId) ? 1 : 0;
            }
            return gumps.Any(g => g.LocalSerial == (uint)firstId || g.ServerSerial == (uint)firstId)
                || firstId >= 0 && firstId < gumps.Count ? 1 : 0;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GumpExists`.

Integer — 1, se la finestra corrispondente esiste adesso; 0 altrimenti. Non restituisce l'indice, serial o il numero di corrispondenze.


## Esempi

### Controlla ID noto

```vb
# Controlla ID noto
#
# Verifica la presenza del server Gump utilizzando un selettore o la coppia esatta serial/GumpID.
#
# Integer — 1, se la finestra corrispondente esiste adesso; 0 altrimenti. Non restituisce indice
# serial o numero di corrispondenze.

SUB Main()
    # 0x87654321 - lo GumpID o serial desiderato. Un argomento non fa distinzione tra questi spazi ID.

    VAR exists = UO.GumpExists(0x87654321)
    UO.Print(STR(exists))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x87654321 - lo GumpID o serial desiderato. Un argomento non fa distinzione tra questi spazi ID.

### Controlla la coppia esatta

```vb
# Controlla la coppia esatta
#
# Verifica la presenza del server Gump utilizzando un selettore o la coppia esatta serial/GumpID.
#
# Integer — 1, se la finestra corrispondente esiste adesso; 0 altrimenti. Non restituisce indice
# serial o numero di corrispondenze.

SUB Main()
    # Il primo numero è serial, il secondo è GumpID. Entrambi sono negativi nella sigla Integer, ma il confronto
    # salva tutti i bit 32.

    VAR exists = UO.GumpExists(0x87654321, 0x98765432)
    IF exists THEN
        UO.Print('Matching pair exists')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo numero è serial, il secondo è GumpID. Entrambi sono negativi nel segno Integer, ma il confronto preserva tutti i bit 32.

### Controlla gli ID salvati

```vb
# Controlla gli ID salvati
#
# Verifica la presenza del server Gump utilizzando un selettore o la coppia esatta serial/GumpID.
#
# Integer — 1, se la finestra corrispondente esiste adesso; 0 altrimenti. Non restituisce indice
# serial o numero di corrispondenze.

SUB Main()
    # info[0]/info[1] appartengono alla stessa immagine. exists=1 significa che la coppia è ora disponibile; di nuovo
    # una finestra aperta con la stessa coppia non è diversa dalla precedente.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR exists = UO.GumpExists(info[0], info[1])
        UO.Print(STR(exists))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- info[0]/info[1] appartengono alla stessa immagine. exists=1 significa che la coppia è ora disponibile; una finestra riaperta con la stessa coppia non è diversa dalla precedente.

---

[ru](API-UO-GumpExists) · [en](API-UO-GumpExists-en) · [uk](API-UO-GumpExists-uk) · [de](API-UO-GumpExists-de) · [fr](API-UO-GumpExists-fr) · [it](API-UO-GumpExists-it) · [es](API-UO-GumpExists-es) · [zh-tw](API-UO-GumpExists-zh-tw) · [ja](API-UO-GumpExists-ja) · [ko](API-UO-GumpExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
