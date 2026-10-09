# UO.SetAutoBuyDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Imposta il ritardo di acquisto automatico e salva il profilo corrente.

## Sintassi esatta

```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```

## Parametri

- `Value` — Numero richiesto di millisecondi. Un valore negativo è limitato a 0, un valore maggiore di 65535 è limitato al numero 65535. 0 disabilita il ritardo aggiuntivo, ma non disabilita il trading automatico stesso.

## Restituisce

Unit - nessun valore restituito. Chiamare su una linea separata, quindi utilizzare GetAutoBuyDelay() per leggere l'impostazione effettiva. Se non è presente alcun profilo, setter non salva nulla; getter in questo stato fornisce 3 ms standard.

## Comportamento

- L'impostazione è generale per il profilo corrente: le modifiche in un altro script o UI saranno visibili alla successiva lettura. Zero è un'impostazione valida, non un segno di dati mancanti e non un motivo per ripristinare la vecchia cache degli script.
- Il valore predefinito è 3 ms. Dopo aver inviato un'operazione automatica, il gestore imposta l'ora per la successiva operazione consentita. Gli elenchi fornitori arrivati ​​prima non vengono elaborati da questo passaggio; getter non attiva un'attesa e non invia un acquisto/vendita.
- Non si tratta di un ritardo per MassMove, Drag/Drop o per il trading manuale. Il nuovo valore viene applicato quando si pianifica il ritardo successivo; il momento già assegnato non viene ricalcolato.
- Directory primarie:  e 
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Imposta il ritardo di acquisto automatico e salva il profilo corrente.

Moduli registrati:
```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```

L'impostazione è generale per il profilo corrente: le modifiche in un altro script o UI saranno visibili alla successiva lettura. Zero è un'impostazione valida, non un segno di dati mancanti e non un motivo per ripristinare la vecchia cache degli script.

Frammento testato C#:
```csharp
case "setautobuydelay":
                    state.AutoBuyDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);
                    return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetAutoBuyDelay

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il valore predefinito è 3 ms. Dopo aver inviato un'operazione automatica, il gestore imposta l'ora per la successiva operazione consentita. Gli elenchi fornitori arrivati ​​prima non vengono elaborati da questo passaggio; getter non attiva un'attesa e non invia un acquisto/vendita.

Frammento testato C#:
```csharp
public void SetAutoBuyDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetAutoBuyDelay`.

Unit - nessun valore restituito. Chiamare su una linea separata, quindi utilizzare GetAutoBuyDelay() per leggere l'impostazione effettiva. Se non è presente alcun profilo, setter non salva nulla; getter in questo stato fornisce 3 ms standard.


## Esempi

### Imposta l'intervallo 350 ms

```vb
# Imposta l'intervallo 350 ms
#
# Imposta il ritardo di acquisto automatico e salva il profilo corrente.
#
# Unit - nessun valore restituito. Chiama su una linea separata, quindi utilizza
# GetAutoBuyDelay() per leggere l'impostazione corrente. Se non è presente alcun profilo setter, niente
# salva; getter in questo stato fornisce 3 ms standard.

SUB Main()
    # Value=350 - millisecondi tra le operazioni automatiche consentite.
    # L'impostazione viene salvata nel profilo corrente ed è visibile ad altri script.

    UO.SetAutoBuyDelay(350)
    UO.Print(STR(UO.GetAutoBuyDelay()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=350 - millisecondi tra le operazioni automatiche consentite.
- L'impostazione viene salvata nel profilo corrente ed è visibile ad altri script.

### Rimuovere ulteriore ritardo

```vb
# Rimuovere ulteriore ritardo
#
# Imposta il ritardo di acquisto automatico e salva il profilo corrente.
#
# Unit - nessun valore restituito. Chiama su una linea separata, quindi utilizza
# GetAutoBuyDelay() per leggere l'impostazione corrente. Se non è presente alcun profilo setter, niente
# salva; getter in questo stato fornisce 3 ms standard.

SUB Main()
    # Value=0 ha un significato autonomo; non viene sostituito dal precedente valore diverso da zero.
    # Cambia solo il ritardo. Vengono impostate regole, elenchi e cambio automatico generale del trading
    # separatamente.

    UO.SetAutoBuyDelay(0)
    VAR actual = UO.GetAutoBuyDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Value=0 ha un significato autonomo; non viene sostituito dal precedente valore diverso da zero.
- Cambia solo il ritardo. Le regole, gli elenchi e il cambio automatico generale del trading vengono impostati separatamente.

### Applicare il valore calcolato

```vb
# Applicare il valore calcolato
#
# Imposta il ritardo di acquisto automatico e salva il profilo corrente.
#
# Unit - nessun valore restituito. Chiama su una linea separata, quindi utilizza
# GetAutoBuyDelay() per leggere l'impostazione corrente. Se non è presente alcun profilo setter, niente
# salva; getter in questo stato fornisce 3 ms standard.

SUB Main()
    # requested=70000 supera il massimo. applied legge il profilo dopo le restrizioni di setter.
    # Quando il profilo viene caricato, il risultato sarà 65535. Per ripristinare il ritardo standard, chiamare esplicitamente
    # setter con 3.

    VAR requested = 70000
    UO.SetAutoBuyDelay(requested)
    VAR applied = UO.GetAutoBuyDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- requested=70000 supera il massimo. applied legge il profilo dopo le restrizioni di setter.
- Quando il profilo viene caricato, il risultato sarà 65535. Per ripristinare il ritardo standard, chiamare esplicitamente setter con 3.

---

[ru](API-UO-SetAutoBuyDelay) · [en](API-UO-SetAutoBuyDelay-en) · [uk](API-UO-SetAutoBuyDelay-uk) · [de](API-UO-SetAutoBuyDelay-de) · [fr](API-UO-SetAutoBuyDelay-fr) · [it](API-UO-SetAutoBuyDelay-it) · [es](API-UO-SetAutoBuyDelay-es) · [zh-tw](API-UO-SetAutoBuyDelay-zh-tw) · [ja](API-UO-SetAutoBuyDelay-ja) · [ko](API-UO-SetAutoBuyDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
