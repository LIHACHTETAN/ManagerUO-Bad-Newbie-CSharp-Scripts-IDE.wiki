# UO.GetGumpCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Versione breve GetGumpsCount: numero di server gump attivi.

## Sintassi esatta

```text
UO.GetGumpCount() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer >= 0 - il numero di finestre, non l'indice dell'ultima finestra. 0 - l'elenco è vuoto.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetGumpCount

Versione breve GetGumpsCount: numero di server gump attivi. In questa fase vengono chiamati `GetGumpCount`. Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.

```csharp
public int GetGumpCount() => bridge.GetGumpCount();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetGumpCount`.

#### 2. GetGumpCount

Il metodo `GetGumpCount` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetGumpCount() => Invoke(() => ServerGumpsUnsafe().Count);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetGumpCount`.

Risultato del comando esterno: Integer >= 0 - il numero di finestre, non l'indice dell'ultima finestra. 0 - l'elenco è vuoto.


## Esempi

### Controlla la presenza di finestre

```vb
# Controlla la presenza di finestre
#
# Versione breve GetGumpsCount: numero di server gump attivi.
#
# Integer >= 0 - il numero di finestre, non l'indice dell'ultima finestra. 0 - l'elenco è vuoto.

SUB Main()
    # Non ci sono argomenti. count=0 significa che non ci sono finestre del server nell'elenco
    # corrente.

    # Non ci sono argomenti. count=0 significa che non ci sono finestre del server nell'elenco corrente.
    VAR count = UO.GetGumpsCount()
    IF count = 0 THEN
        UO.Print('No server gumps')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti. count=0 significa che non ci sono finestre del server nell'elenco corrente.

### Elenco ID

```vb
# Elenco ID
#
# Versione breve GetGumpsCount: numero di server gump attivi.
#
# Integer >= 0 - il numero di finestre, non l'indice dell'ultima finestra. 0 - l'elenco è vuoto.

SUB Main()
    # i è un indice con 0. Il risultato ID identifica i tipi di finestra, non le posizioni
    # nell'elenco.
    # Se le finestre cambiano durante la passeggiata è necessario rileggere l'elenco; count non
    # blocca l'interfaccia.

    # i è un indice con 0. Il risultato ID identifica i tipi di finestra, non le posizioni nell'elenco.
    VAR count = UO.GetGumpsCount()
    VAR i = 0
    WHILE i < count
        UO.Print(Hex(UO.GetGumpID(i)))
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- i è un indice con 0. Il risultato ID identifica i tipi di finestra, non le posizioni nell'elenco.
- Se le finestre cambiano durante la passeggiata è necessario rileggere l'elenco; count non blocca l'interfaccia.

### Leggi l'ultimo elemento della lista

```vb
# Leggi l'ultimo elemento della lista
#
# Versione breve GetGumpsCount: numero di server gump attivi.
#
# Integer >= 0 - il numero di finestre, non l'indice dell'ultima finestra. 0 - l'elenco è vuoto.

SUB Main()
    # count-1 è l'ultimo indice dell'elenco corrente, non garantisce la finestra più recente. info è
    # vuoto se la finestra è scomparsa prima della lettura.

    # count-1 è l'ultimo indice dell'elenco corrente, non garantisce la finestra più recente. info è vuoto se la finestra è scomparsa prima della lettura.
    VAR count = UO.GetGumpsCount()
    IF count > 0 THEN
        VAR info = UO.GetGumpInfo(count - 1)
        UO.Print(GetArrayLength(info))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- count-1 è l'ultimo indice dell'elenco corrente, non garantisce la finestra più recente. info è vuoto se la finestra è scomparsa prima della lettura.

---

[ru](API-UO-GetGumpCount) · [en](API-UO-GetGumpCount-en) · [uk](API-UO-GetGumpCount-uk) · [de](API-UO-GetGumpCount-de) · [fr](API-UO-GetGumpCount-fr) · [it](API-UO-GetGumpCount-it) · [es](API-UO-GetGumpCount-es) · [zh-tw](API-UO-GetGumpCount-zh-tw) · [ja](API-UO-GetGumpCount-ja) · [ko](API-UO-GetGumpCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
