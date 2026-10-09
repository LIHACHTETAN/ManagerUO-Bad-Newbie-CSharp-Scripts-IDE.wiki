# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Il numero richiesto di apparizioni di server menu è limitato.

## Sintassi esatta

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Parametri

- `delay` — Integer timeout in millisecondi, il negativo diventa 0. Anche con 0 viene eseguito un controllo.
- `delayValue` — Integer timeout in millisecondi, il negativo diventa 0. Anche con 0 viene eseguito un controllo.
- `menuCount` — Numero opzionale di presenze, minimo 1; predefinito 1. Questo non è il numero di voci di menu.
- `menuCountValue` — Numero opzionale di presenze, minimo 1; predefinito 1. Questo non è il numero di voci di menu.
- `blockMenu` — Un numero opzionale diverso da zero chiude menu quando la condizione è soddisfatta; 0 lo lascia.
- `blockMenuValue` — Un numero opzionale diverso da zero chiude menu quando la condizione è soddisfatta; 0 lo lascia.
- `menuName` — Titolo esatto facoltativo, con distinzione tra maiuscole e minuscole; vuoto permette a chiunque.
- `menuNameValue` — Titolo esatto facoltativo, con distinzione tra maiuscole e minuscole; vuoto permette a chiunque.
- `skillOrSerial` — Ultimo argomento facoltativo: TriggerWaitAction può prima utilizzare l'abilità denominata o l'oggetto denominato serial. Per impostazione predefinita, 0 non è alcuna azione.

## Restituisce

Integer Boolean: 1 - almeno menuCount si sono notate diverse presenze e l'ultima ha il titolo desiderato; 0-timeout. Il menu esistente può essere contato immediatamente.

## Comportamento

- Dopo TriggerWaitAction si legge GetLastMenuIdentity; il nuovo identity aumenta il contatore. Uno identity vuoto resetta la memoria del precedente, così lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.
- Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitingForMenu

Il numero richiesto di apparizioni di server menu è limitato.

Dopo TriggerWaitAction si legge GetLastMenuIdentity; il nuovo identity aumenta il contatore. Uno identity vuoto resetta la memoria del precedente, così lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitingForMenu`.

#### 2. TriggerWaitAction

Dopo TriggerWaitAction si legge GetLastMenuIdentity; il nuovo identity aumenta il contatore. Uno identity vuoto resetta la memoria del precedente, così lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.

Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

Integer Boolean: 1 - almeno menuCount si sono notate diverse presenze e l'ultima ha il titolo desiderato; 0-timeout. Il menu esistente può essere contato immediatamente.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetLastMenuCaption`.

Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Il numero richiesto di apparizioni di server menu è limitato.
#
# Integer Boolean: 1 - sono stati notati un minimo di menuCount aspetti diversi e l'ultimo ha il desiderato
# titolo; 0 - timeout. Il menu esistente può essere contato immediatamente.

Sub Main()
    # Il numero richiesto di apparizioni di server menu è limitato.

    # Il numero richiesto di apparizioni di server menu è limitato.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero richiesto di apparizioni di server menu è limitato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Il numero richiesto di apparizioni di server menu è limitato.
#
# Integer Boolean: 1 - sono stati notati un minimo di menuCount aspetti diversi e l'ultimo ha il desiderato
# titolo; 0 - timeout. Il menu esistente può essere contato immediatamente.

Sub Main()
    # Dopo TriggerWaitAction si legge GetLastMenuIdentity; il nuovo identity aumenta il contatore. Vuoto
    # identity ripristina la memoria di quello precedente, quindi lo stesso menu dopo la chiusura/riapertura può
    # contare di nuovo.

    # Dopo TriggerWaitAction si legge GetLastMenuIdentity; il nuovo identity aumenta il contatore. Uno identity vuoto resetta la memoria del precedente, così lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo TriggerWaitAction si legge GetLastMenuIdentity; il nuovo identity aumenta il contatore. Uno identity vuoto resetta la memoria del precedente, così lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Il numero richiesto di apparizioni di server menu è limitato.
#
# Integer Boolean: 1 - sono stati notati un minimo di menuCount aspetti diversi e l'ultimo ha il desiderato
# titolo; 0 - timeout. Il menu esistente può essere contato immediatamente.

Sub Main()
    # Il confine count viene controllato solo con un nuovo identity. Se corrisponde, blockMenu si chiude
    # menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

    # Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il confine count viene controllato solo con un nuovo identity. Se e corrisponde, blockMenu chiude menu. Tra i controlli da Wait a 25 ms; l'intestazione viene controllata da Ordinal, non substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
