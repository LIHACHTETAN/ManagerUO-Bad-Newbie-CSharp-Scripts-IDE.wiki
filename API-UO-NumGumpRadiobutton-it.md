# UO.NumGumpRadiobutton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Imposta lo stato di un pulsante di opzione in un server gump per indice.

## Sintassi esatta

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.
- `RadiobuttonID` — Integer è l'esatto ID dell'elemento dalla descrizione del gump. Questo non è il numero di serie dell'elemento; il ID mancante non viene sostituito con un indice.
- `Value` — Integer - 1 abilita/seleziona, 0 disabilita. Vengono riconosciuti anche i valori numerici diversi da zero, true e checked. Si consigliano 0 e 1.

## Restituisce

Integer (Boolean) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde a quello specificato; 0 se l'indice non è valido, non è presente alcun tipo ID/elemento o se il campo non accetta un valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Cambia lo stato locale. I campi e i pulsanti di opzione selezionati vengono inviati seguiti dalla risposta del pulsante.
- La selezione di un pulsante di opzione deseleziona il pulsante di opzione adiacente dello stesso gruppo; le caselle di controllo regolari sono indipendenti.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Imposta lo stato di un pulsante di opzione in un server gump per indice.

Moduli registrati:
```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Cambia lo stato locale. I campi e i pulsanti di opzione selezionati vengono inviati seguiti dalla risposta del pulsante.

Frammento testato C#:
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

La selezione di un pulsante di opzione deseleziona il pulsante di opzione adiacente dello stesso gruppo; le caselle di controllo regolari sono indipendenti.

Frammento testato C#:
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TrySetGumpValue`.

Integer (Boolean) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde a quello specificato; 0 se l'indice non è valido, non è presente alcun tipo ID/elemento o se il campo non accetta un valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.


## Esempi

### Impostare il valore e controllare il risultato

```vb
# Impostare il valore e controllare il risultato
#
# Imposta lo stato di un pulsante di opzione in un server gump per indice.
#
# Integer (Boolean) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde
# dato; 0 se l'indice non è valido, non esiste ID/tipo di elemento o se il campo non lo è
# ha assunto il valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

SUB Main()
    # 0: indice della finestra; 33 - RadiobuttonID esatto; 1 - nuovo valore. Sostituisci 33 ID dal tuo
    # Gampa.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 1)
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0: indice della finestra; 33 - RadiobuttonID esatto; 1 - nuovo valore. Sostituisci 33 con ID dal tuo gump.

### Valore chiaro

```vb
# Valore chiaro
#
# Imposta lo stato di un pulsante di opzione in un server gump per indice.
#
# Integer (Boolean) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde
# dato; 0 se l'indice non è valido, non esiste ID/tipo di elemento o se il campo non lo è
# ha assunto il valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

SUB Main()
    # 0 cancella il campo o lo deseleziona. Viene restituito l'esito positivo della modifica, non il nuovo valore del campo.

    VAR ok = UO.NumGumpRadiobutton(0, 33, 0)
    UO.Print(STR(ok))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 cancella il campo o lo deseleziona. Viene restituito l'esito positivo della modifica, non il nuovo valore del campo.

### Compila prima di rispondere

```vb
# Compila prima di rispondere
#
# Imposta lo stato di un pulsante di opzione in un server gump per indice.
#
# Integer (Boolean) — 1, se l'elemento richiesto viene trovato e il suo valore finale corrisponde
# dato; 0 se l'indice non è valido, non esiste ID/tipo di elemento o se il campo non lo è
# ha assunto il valore esatto. Anche la reimpostazione di un valore già impostato ha esito positivo.

SUB Main()
    # 100 - esempio di conferma del server ButtonID; deve essere sostituito ID della tua finestra. 0 dentro
    # SendGumpSelect(0,100) — indice della finestra.
    # La risposta può chiudere il gump e cambiare gli indici. sent significa invio locale, non
    # il risultato dell'operazione confermato dal server.

    IF UO.NumGumpRadiobutton(0, 33, 1) THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 100 - esempio di conferma del server ButtonID; deve essere sostituito ID della tua finestra. Da 0 a SendGumpSelect(0,100) - indice della finestra.
- La risposta può chiudere il gump e cambiare gli indici. sent significa invio locale, risultato dell'operazione non confermato dal server.

---

[ru](API-UO-NumGumpRadiobutton) · [en](API-UO-NumGumpRadiobutton-en) · [uk](API-UO-NumGumpRadiobutton-uk) · [de](API-UO-NumGumpRadiobutton-de) · [fr](API-UO-NumGumpRadiobutton-fr) · [it](API-UO-NumGumpRadiobutton-it) · [es](API-UO-NumGumpRadiobutton-es) · [zh-tw](API-UO-NumGumpRadiobutton-zh-tw) · [ja](API-UO-NumGumpRadiobutton-ja) · [ko](API-UO-NumGumpRadiobutton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
