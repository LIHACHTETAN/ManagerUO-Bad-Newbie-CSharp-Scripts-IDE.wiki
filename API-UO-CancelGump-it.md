# UO.CancelGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Chiude il server selezionato gump tramite un risolutore compatibile CloseSimpleGump.

## Sintassi esatta

```text
UO.CancelGump() -> Unit
UO.CancelGump(gumpId:Any) -> Unit
```

## Parametri

- `gumpId` — Opzionale Integer/valore numerico. Il risolutore cerca prima uno server/local serial corrispondente, quindi l'indice del server gump. Senza argomenti, viene passato -1 e viene selezionato l'ultimo gump.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Un argomento denominato gumpId non garantisce la ricerca solo di ID. CloseGumpUnsafe per il server gump invia il pulsante 0, quindi elimina la finestra locale. Se gump non viene trovato, non è possibile eseguire alcuna azione. Questo non è CancelMenu, né sta cancellando lo WaitGump in sospeso.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Chiude il server selezionato gump tramite un risolutore CloseSimpleGump compatibile. In questa fase vengono chiamati `CloseSimpleGump`. Un argomento denominato gumpId non garantisce la ricerca solo di ID. CloseGumpUnsafe per il server gump invia il pulsante 0, quindi elimina la finestra locale. Se gump non viene trovato, non è possibile eseguire alcuna azione. Questo non è CancelMenu, né sta cancellando lo WaitGump in sospeso.

```csharp
case "cancelgump": bridge.CloseSimpleGump(arguments.Length > 0 ? Arg(0) : -1); break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. CloseSimpleGump

Il metodo `CloseSimpleGump` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void CloseSimpleGump(int index) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(index);
            CloseGumpUnsafe(gump);
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CloseSimpleGump`.

#### 3. ResolveGumpUnsafe

Il metodo `ResolveGumpUnsafe` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private Gump ResolveGumpUnsafe(int gumpId)
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            if (gumpId == -1)
            {
                return _selectedServerGump != null && !_selectedServerGump.IsDisposed ? _selectedServerGump : gumps.LastOrDefault();
            }
            return gumps.FirstOrDefault(g => g.LocalSerial == (uint)gumpId || g.ServerSerial == (uint)gumpId)
                ?? (gumpId >= 0 && gumpId < gumps.Count ? gumps[gumpId] : null);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ResolveGumpUnsafe`.

#### 4. CloseGumpUnsafe

Il metodo `CloseGumpUnsafe` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
private void CloseGumpUnsafe(Gump gump)
        {
            if (gump?.CanCloseWithRightClick == true)
            {
                gump.Dispose();
                if (ReferenceEquals(_selectedServerGump, gump))
                    _selectedServerGump = null;
            }
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CloseGumpUnsafe`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Chiudi l'ultimo gump

```vb
# Chiudi l'ultimo gump
#
# Chiude il server selezionato gump tramite un risolutore compatibile CloseSimpleGump.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il modulo senza argomento seleziona l'ultimo server disponibile gump.

    # Il modulo senza argomento seleziona l'ultimo server disponibile gump.
    UO.CancelGump()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il modulo senza argomento seleziona l'ultimo server disponibile gump.

### Chiudi gump dal noto ID

```vb
# Chiudi gump dal noto ID
#
# Chiude il server selezionato gump tramite un risolutore compatibile CloseSimpleGump.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Viene utilizzato l'attuale ID del primo gump; l'elenco potrebbe cambiare tra una chiamata e
    # l'altra.

    # Viene utilizzato l'attuale ID del primo gump; l'elenco potrebbe cambiare tra una chiamata e l'altra.
    VAR id = UO.GetGumpID(0)
    IF id <> 0 THEN
        UO.CancelGump(id)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene utilizzato l'attuale ID del primo gump; l'elenco potrebbe cambiare tra una chiamata e l'altra.

### Ultimo indice esplicito

```vb
# Ultimo indice esplicito
#
# Chiude il server selezionato gump tramite un risolutore compatibile CloseSimpleGump.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il valore -1 seleziona esplicitamente l'ultimo gump nel risolutore.

    # Il valore -1 seleziona esplicitamente l'ultimo gump nel risolutore.
    UO.CancelGump(-1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore -1 seleziona esplicitamente l'ultimo gump nel risolutore.

---

[ru](API-UO-CancelGump) · [en](API-UO-CancelGump-en) · [uk](API-UO-CancelGump-uk) · [de](API-UO-CancelGump-de) · [fr](API-UO-CancelGump-fr) · [it](API-UO-CancelGump-it) · [es](API-UO-CancelGump-es) · [zh-tw](API-UO-CancelGump-zh-tw) · [ja](API-UO-CancelGump-ja) · [ko](API-UO-CancelGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
