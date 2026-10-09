# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Attiva un pulsante gump del server esistente tramite un indice di finestra rigoroso e ButtonID esatto.

## Sintassi esatta

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.
- `Value` — Integer - ButtonID dalla descrizione di un pulsante normale. Non il numero di riga, non il pulsante graphic, non GumpID.

## Restituisce

Integer (Boolean) - 1, se la finestra e il pulsante vengono trovati e viene eseguita l'azione locale; 0 se non è presente alcuna finestra/pulsante. Anche la modifica della pagina restituisce 1. Questa non è una conferma dell'elaborazione del server.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Il pulsante SwitchPage cambia la pagina localmente. Il pulsante Activate provoca una risposta energica; la finestra di solito si chiude. A differenza di SendGumpSelect, questo comando richiede un ButtonID esistente nell'albero di controllo.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Attiva un pulsante gump del server esistente tramite un indice di finestra rigoroso e ButtonID esatto.

Moduli registrati:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

Frammento testato C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

I valori di input e le chiamate vengono presi dalla fase precedente. Il metodo specifico legge/modifica solo i dati mostrati di seguito.

Il pulsante SwitchPage cambia la pagina localmente. Il pulsante Activate provoca una risposta energica; la finestra di solito si chiude. A differenza di SendGumpSelect, questo comando richiede uno ButtonID esistente nell'albero di controllo.

Frammento testato C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ActivateGumpButton`.

Integer (Boolean) - 1, se la finestra e il pulsante vengono trovati e viene eseguita l'azione locale; 0 se non è presente alcuna finestra/pulsante. Anche la modifica della pagina restituisce 1. Questa non è una conferma dell'elaborazione del server.


## Esempi

### Premi un pulsante noto

```vb
# Premi un pulsante noto
#
# Attiva un pulsante gump del server esistente tramite un indice di finestra rigoroso e ButtonID esatto.
#
# Integer (Boolean) - 1, se la finestra e il pulsante vengono trovati e viene eseguita l'azione locale; 0 in caso contrario
# finestre/pulsanti. Anche la modifica della pagina restituisce 1. Questa non è una conferma dell'elaborazione del server.

SUB Main()
    # 0 è l'indice della finestra, 77 è un esempio di ButtonID dall'ispettore. Per il tuo modulo hai bisogno del suo vero ID.

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è l'indice della finestra, 77 è un esempio di ButtonID dall'ispettore. Per il tuo modulo hai bisogno del suo vero ID.

### Controlla prima il tipo di finestra

```vb
# Controlla prima il tipo di finestra
#
# Attiva un pulsante gump del server esistente tramite un indice di finestra rigoroso e ButtonID esatto.
#
# Integer (Boolean) - 1, se la finestra e il pulsante vengono trovati e viene eseguita l'azione locale; 0 in caso contrario
# finestre/pulsanti. Anche la modifica della pagina restituisce 1. Questa non è una conferma dell'elaborazione del server.

SUB Main()
    # 0x12345678 - previsto GumpID, 100 - ButtonID. Questi due numeri appartengono a spazi diversi
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x12345678 - previsto GumpID, 100 - ButtonID. Questi due numeri appartengono a spazi diversi ID.

### Modifica la casella di controllo prima di un pulsante

```vb
# Modifica la casella di controllo prima di un pulsante
#
# Attiva un pulsante gump del server esistente tramite un indice di finestra rigoroso e ButtonID esatto.
#
# Integer (Boolean) - 1, se la finestra e il pulsante vengono trovati e viene eseguita l'azione locale; 0 in caso contrario
# finestre/pulsanti. Anche la modifica della pagina restituisce 1. Questa non è una conferma dell'elaborazione del server.

SUB Main()
    # 33 - casella di controllo ID, 1 - abilita, 100 - pulsante ID. Lo stato di bandiera sarà incluso nella risposta solo per
    # pulsanti Activate.

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 33 - casella di controllo ID, 1 - abilita, 100 - pulsante ID. Lo stato della casella di controllo verrà incluso nella risposta solo per il pulsante Activate.

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
