# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'attuale ritardo della vendita automatica dal profilo cliente.

## Sintassi esatta

```text
UO.GetAutoSellDelay() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer - ritardo corrente in millisecondi. I valori registrati da setter sono limitati a 0…65535. 0 significa nessun ritardo aggiuntivo; questo non è un errore Se non è presente alcun profilo caricato, viene restituito 3. La lettura non restituisce la quantità dell'articolo né conferma la transazione.

## Comportamento

- L'impostazione è generale per il profilo corrente: le modifiche in un altro script o UI saranno visibili alla successiva lettura. Zero è un'impostazione valida, non un segno di dati mancanti e non un motivo per ripristinare la vecchia cache degli script.
- Il valore predefinito è 3 ms. Dopo aver inviato un'operazione automatica, il gestore imposta l'ora per la successiva operazione consentita. Gli elenchi fornitori arrivati ​​prima non vengono elaborati da questo passaggio; getter non attiva un'attesa e non invia un acquisto/vendita.
- Non si tratta di un ritardo per MassMove, Drag/Drop o per il trading manuale. Il nuovo valore viene applicato quando si pianifica il ritardo successivo; il momento già assegnato non viene ricalcolato.
- Directory primarie:  e 

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge l'attuale ritardo della vendita automatica dal profilo cliente. In questa fase vengono chiamati `GetAutoSellDelay`. L'impostazione è generale per il profilo corrente: le modifiche in un altro script o UI saranno visibili alla successiva lettura. Zero è un'impostazione valida, non un segno di dati mancanti e non un motivo per ripristinare la vecchia cache degli script. Il valore predefinito è 3 ms. Dopo aver inviato un'operazione automatica, il gestore imposta l'ora per la successiva operazione consentita. Gli elenchi fornitori arrivati ​​prima non vengono elaborati da questo passaggio; getter non attiva un'attesa e non invia un acquisto/vendita. Questo non è un ritardo per MassMove, Drag/Drop o per il trading manuale. Il nuovo valore viene applicato quando si pianifica il ritardo successivo; il momento già assegnato non viene ricalcolato. Directory primarie:  e 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

Il metodo `GetAutoSellDelay` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetAutoSellDelay`.

Risultato del comando esterno: Integer - ritardo attuale in millisecondi. I valori registrati da setter sono limitati a 0…65535. 0 significa nessun ritardo aggiuntivo; questo non è un errore Se non è presente alcun profilo caricato, viene restituito 3. La lettura non restituisce la quantità dell'articolo né conferma la transazione.


## Esempi

### Visualizza il ritardo attuale

```vb
# Visualizza il ritardo attuale
#
# Legge l'attuale ritardo della vendita automatica dal profilo cliente.
#
# Integer - ritardo corrente in millisecondi. I valori registrati da setter sono limitati a
# 0…65535. 0 significa nessun ritardo aggiuntivo; questo non è un errore Se non è presente alcun
# profilo caricato, viene restituito 3. La lettura non restituisce la quantità dell'articolo né
# conferma la transazione.

SUB Main()
    # Non ci sono argomenti. delay: tempo in millisecondi.
    # Il valore riflette il profilo al momento della chiamata. Lo VAR salvato non verrà aggiornato
    # in seguito.

    # Non ci sono argomenti. delay: tempo in millisecondi.
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. delay: tempo in millisecondi.
- Il valore riflette il profilo al momento della chiamata. Lo VAR salvato non verrà aggiornato in seguito.

### Modificare l'impostazione e leggere il valore limitato

```vb
# Modificare l'impostazione e leggere il valore limitato
#
# Legge l'attuale ritardo della vendita automatica dal profilo cliente.
#
# Integer - ritardo corrente in millisecondi. I valori registrati da setter sono limitati a
# 0…65535. 0 significa nessun ritardo aggiuntivo; questo non è un errore Se non è presente alcun
# profilo caricato, viene restituito 3. La lettura non restituisce la quantità dell'articolo né
# conferma la transazione.

SUB Main()
    # setter riceve 70000 ms; il massimo consentito è 65535. Nell'esempio viene modificata
    # l'impostazione del profilo.
    # actual deve contenere 65535 quando il profilo viene caricato. Getter restituisce il valore
    # vincolato effettivo anziché l'argomento originale 70000.

    # setter riceve 70000 ms; il massimo consentito è 65535. Nell'esempio viene modificata l'impostazione del profilo.
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- setter riceve 70000 ms; il massimo consentito è 65535. Nell'esempio viene modificata l'impostazione del profilo.
- actual deve contenere 65535 quando il profilo viene caricato. Getter restituisce il valore vincolato effettivo anziché l'argomento originale 70000.

### Distinguere tra latenza zero e diversa da zero

```vb
# Distinguere tra latenza zero e diversa da zero
#
# Legge l'attuale ritardo della vendita automatica dal profilo cliente.
#
# Integer - ritardo corrente in millisecondi. I valori registrati da setter sono limitati a
# 0…65535. 0 significa nessun ritardo aggiuntivo; questo non è un errore Se non è presente alcun
# profilo caricato, viene restituito 3. La lettura non restituisce la quantità dell'articolo né
# conferma la transazione.

SUB Main()
    # Lo zero viene controllato esplicitamente. Questo esempio non modifica il profilo.
    # La latenza zero non significa che l'operazione è stata completata. Per l'esito della
    # transazione, controlla gli oggetti del gioco.

    # Lo zero viene controllato esplicitamente. Questo esempio non modifica il profilo.
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Lo zero viene controllato esplicitamente. Questo esempio non modifica il profilo.
- La latenza zero non significa che l'operazione è stata completata. Per l'esito della transazione, controlla gli oggetti del gioco.

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
