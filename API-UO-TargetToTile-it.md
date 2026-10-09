# UO.TargetToTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.

## Sintassi esatta

```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

## Parametri

- `Tile` — Piastrella Graphic/type, 0..65535, non serial. Zero indica un target di coordinate senza grafica specificata.
- `X` — Coordinata mondiale X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `x` — Coordinata mondiale X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `Y` — Coordinata mondiale Y sulla mappa corrente, 0..65535.
- `y` — Coordinata mondiale Y sulla mappa corrente, 0..65535.
- `Z` — L'altezza del punto di gioco, per la rete target utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.
- `z` — L'altezza del punto di gioco, per la rete target utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.

## Restituisce

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

## Comportamento

- Senza un cursore del server attivo, non fa nulla e non crea una risposta differita. Per la preparazione preliminare, utilizzare WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- ClientRequest* locale e altri mirini callback non vengono elaborati da questo comando.
- Un bersaglio con graphic=0 richiede un mirino; Il mirino dell'oggetto non accetta il terreno.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.

Moduli registrati:
```text
UO.TargetToTile(Tile:Any, X:Any, Y:Any, Z:Any) -> Unit
```

Senza un cursore del server attivo, non fa nulla e non crea una risposta differita. Per la preparazione preliminare, utilizzare WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Frammento testato C#:
```csharp
case "targettotile":
                    bridge.TargetToTile(Arg(0), Arg(1), Arg(2), Arg(3)); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. TargetToTile

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

ClientRequest* locale e altri mirini callback non vengono elaborati da questo comando.

Frammento testato C#:
```csharp
public void TargetToTile(int type, int x, int y, int z) => Invoke(() =>
        {
            if (_world.TargetManager.IsServerTarget)
                _world.TargetManager.Target((ushort)type, (ushort)x, (ushort)y, (short)z);
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TargetToTile`.

Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.


## Esempi

### Rispondi per aprire la vista

```vb
# Rispondi per aprire la vista
#
# Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # I parametri impostano un esempio di punto reale: sostituire le coordinate e graphic con i valori desiderati.
    # Non viene aggiunto nulla alla coda dell'ambito futuro.

    IF UO.TargetPresent() THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- I parametri impostano un esempio di punto reale: sostituire le coordinate e graphic con i valori desiderati.
- Non viene aggiunto nulla alla coda dell'ambito futuro.

### Prima aspetta la vista

```vb
# Prima aspetta la vista
#
# Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # 3000: attesa massima in millisecondi; l'azione richiesta dalla vista deve essere eseguita
    # prima.
    # Il comando viene chiamato solo dopo la comparsa della vista; l'azione di gioco può quindi terminare
    # guasto del server.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 3000: attesa massima in millisecondi; L'azione che ha richiesto la vista deve essere eseguita in precedenza.
- Il comando viene chiamato solo dopo la comparsa della vista; l'azione di gioco potrebbe quindi terminare con un guasto del server.

### Controlla se c'è una risposta differita

```vb
# Controlla se c'è una risposta differita
#
# Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.
#
# Unit - Non esiste alcun valore restituito. Chiama su una linea separata; non utilizzare come true/false,
# serial o type. I metadati Any per i moduli compatibili non modificano il risultato effettivo Unit.

SUB Main()
    # CancelTarget chiude il vecchio ambito e cancella la coda.
    # In assenza di un nuovo ambito, la sfida non crea anticipazione. L'output della coda rimane 0 se diverso
    # La sceneggiatura non l'ha cambiato.

    UO.CancelTarget()
    UO.TargetToTile(0x0CCA, 1445, 1690, 0)
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- CancelTarget chiude il vecchio ambito e cancella la coda.
- In assenza di un nuovo ambito, la sfida non crea anticipazione. L'output della coda rimane 0 a meno che un altro script non lo abbia modificato.

---

[ru](API-UO-TargetToTile) · [en](API-UO-TargetToTile-en) · [uk](API-UO-TargetToTile-uk) · [de](API-UO-TargetToTile-de) · [fr](API-UO-TargetToTile-fr) · [it](API-UO-TargetToTile-it) · [es](API-UO-TargetToTile-es) · [zh-tw](API-UO-TargetToTile-zh-tw) · [ja](API-UO-TargetToTile-ja) · [ko](API-UO-TargetToTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
