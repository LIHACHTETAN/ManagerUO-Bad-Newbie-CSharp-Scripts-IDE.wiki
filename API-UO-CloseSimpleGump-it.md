# UO.CloseSimpleGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Chiude localmente un server gump che può essere chiuso da un indice rigoroso.

## Sintassi esatta

```text
UO.CloseSimpleGump(GumpIndex:Any) -> Unit
```

## Parametri

- `GumpIndex` — Obbligatorio Integer è l'indice del server gump attivo, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; Controllare GetGumpID/GetGumpSerial prima di procedere.

## Restituisce

Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del server o di Boolean.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Un indice non valido e NoClose non cambiano nulla. Il comando non invia la risposta del pulsante al server. Per questa risposta, usa SendGumpSelect.
- La chiusura modifica l'elenco e gli indici. Per chiudere in massa, attraversa l'elenco dall'ultimo indice al primo.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Chiude localmente un server gump che può essere chiuso da un indice rigoroso. In questa fase vengono chiamati `CloseSimpleGump`. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco. Un indice non valido e NoClose non cambiano nulla. Il comando non invia la risposta del pulsante al server. Per questa risposta, usa SendGumpSelect. La chiusura modifica l'elenco e gli indici. Per chiudere in massa, attraversa l'elenco dall'ultimo indice al primo.

```csharp
case "closesimplegump":
                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));
                    else bridge.CloseSimpleGump(Arg(0));
                    return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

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

Risultato del comando esterno: Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del server o di Boolean.


## Esempi

### Chiudi la prima finestra

```vb
# Chiudi la prima finestra
#
# Chiude localmente un server gump che può essere chiuso da un indice rigoroso.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del
# server o di Boolean.

SUB Main()
    # 0 è un indice, non ID. Se la finestra impedisce la chiusura, rimane aperta.

    # 0 è un indice, non ID. Se la finestra impedisce la chiusura, rimane aperta.
    UO.CloseSimpleGump(0)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0 è un indice, non ID. Se la finestra impedisce la chiusura, rimane aperta.

### Chiudi tutte le finestre abilitate

```vb
# Chiudi tutte le finestre abilitate
#
# Chiude localmente un server gump che può essere chiuso da un indice rigoroso.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del
# server o di Boolean.

SUB Main()
    # L'attraversamento inverso riduce l'impatto degli spostamenti dell'indice post-chiusura. Quando
    # si aprono nuove finestre in parallelo, controllare nuovamente l'elenco.

    # L'attraversamento inverso riduce l'impatto degli spostamenti dell'indice post-chiusura. Quando si aprono nuove finestre in parallelo, controllare nuovamente l'elenco.
    VAR i = UO.GetGumpsCount() - 1
    WHILE i >= 0
        UO.CloseSimpleGump(i)
        i = i - 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'attraversamento inverso riduce l'impatto degli spostamenti dell'indice post-chiusura. Quando si aprono nuove finestre in parallelo, controllare nuovamente l'elenco.

### Salvare le informazioni prima della chiusura

```vb
# Salvare le informazioni prima della chiusura
#
# Chiude localmente un server gump che può essere chiuso da un indice rigoroso.
#
# Unit - non restituisce nulla. Il risultato non può essere interpretato come conferma del
# server o di Boolean.

SUB Main()
    # info[1] - GumpID salvato. L'azione non restituisce nulla, quindi il risultato non viene
    # assegnato alla variabile.

    # info[1] - GumpID salvato. L'azione non restituisce nulla, quindi il risultato non viene assegnato alla variabile.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.CloseSimpleGump(0)
        UO.Print(Hex(info[1]))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- info[1] - GumpID salvato. L'azione non restituisce nulla, quindi il risultato non viene assegnato alla variabile.

---

[ru](API-UO-CloseSimpleGump) · [en](API-UO-CloseSimpleGump-en) · [uk](API-UO-CloseSimpleGump-uk) · [de](API-UO-CloseSimpleGump-de) · [fr](API-UO-CloseSimpleGump-fr) · [it](API-UO-CloseSimpleGump-it) · [es](API-UO-CloseSimpleGump-es) · [zh-tw](API-UO-CloseSimpleGump-zh-tw) · [ja](API-UO-CloseSimpleGump-ja) · [ko](API-UO-CloseSimpleGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
