# UO.FindQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la quantità attuale del primo risultato.

## Sintassi esatta

```text
UO.FindQuantity() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer — Amount attuale dell’oggetto indicato da FindItem(); 1 per un personaggio presente, 0 per un oggetto assente/eliminato. Non somma altre pile. Il valore viene letto durante la chiamata.

## Comportamento

- FindType con 1–5 argomenti, FindTypeEx e Count/CountEx/CountGround sostituiscono i risultati di questo script. Una ricerca senza corrispondenze svuota l’istantanea. Salvare i valori utili prima di una nuova ricerca.
- Queste chiamate non avviano ricerche, non aprono contenitori, non spostano oggetti e non inviano pacchetti. Usano i dati caricati dal client. FindCount(id) non richiede una ricerca precedente e non ne modifica i risultati.
- FindItem/FindCount()/FindFullQuantity sono istantanee della ricerca. FindQuantity e FindCount(id) leggono la quantità attuale; l’oggetto può cambiare o sparire dopo la ricerca.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge la quantità corrente nel primo risultato della ricerca. In questa fase vengono chiamati `FindQuantity`. I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea. Una nuova ricerca senza corrispondenze reimposta FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

```csharp
case "findquantity": return new InjectionValue(bridge.FindQuantity());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. FindQuantity

Il metodo `FindQuantity` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int FindQuantity() => Invoke(() =>
        {
            Item item = _world.Items.Get(unchecked((uint)_findItem));
            if (item != null && !item.IsDestroyed)
            {
                return item.Amount;
            }

            Mobile mobile = _world.Mobiles.Get(unchecked((uint)_findItem));
            return mobile != null && !mobile.IsDestroyed ? 1 : 0;
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindQuantity`.

Riepilogo dei comandi esterni: Integer - Amount corrente di un elemento con serial FindItem, 1 per un carattere esistente, 0 per un oggetto mancante/eliminato. Gli altri stack trovati non sono cumulativi. A differenza di FindFullQuantity, la quantità viene letta dall'oggetto corrente quando viene chiamato.


## Esempi

### Leggere una ricerca d’oro

```vb
# Leggere una ricerca d’oro
#
# Legge la quantità attuale del primo risultato.
#
# Integer — Amount attuale dell’oggetto indicato da FindItem(); 1 per un personaggio presente, 0
# per un oggetto assente/eliminato. Non somma altre pile. Il valore viene letto durante la
# chiamata.

SUB Main()
    # type=0x0EED è oro; color=-1 accetta ogni colore; backpack seleziona il contenuto diretto in
    # questa forma di FindType. value conserva il risultato; STR lo mostra come testo.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindQuantity()
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type=0x0EED è oro; color=-1 accetta ogni colore; backpack seleziona il contenuto diretto in questa forma di FindType. value conserva il risultato; STR lo mostra come testo.

### Confrontare oggetti, pila e totale

```vb
# Confrontare oggetti, pila e totale
#
# Legge la quantità attuale del primo risultato.
#
# Integer — Amount attuale dell’oggetto indicato da FindItem(); 1 per un personaggio presente, 0
# per un oggetto assente/eliminato. Non somma altre pile. Il valore viene letto durante la
# chiamata.

SUB Main()
    # Le quattro letture seguono la stessa ricerca. Due pile da 50: oggetti=2, prima pila=50,
    # totale=100. FindItem è l’ID univoco della prima pila, non il suo type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Le quattro letture seguono la stessa ricerca. Due pile da 50: oggetti=2, prima pila=50, totale=100. FindItem è l’ID univoco della prima pila, non il suo type.

### Conservare un valore prima di cercare

```vb
# Conservare un valore prima di cercare
#
# Legge la quantità attuale del primo risultato.
#
# Integer — Amount attuale dell’oggetto indicato da FindItem(); 1 per un personaggio presente, 0
# per un oggetto assente/eliminato. Non somma altre pile. Il valore viene letto durante la
# chiamata.

SUB Main()
    # Il primo type è oro; 0x0F7A è un altro reagente. Il secondo FindType sostituisce l’istantanea.
    # saved conserva il valore precedente; l’ultima lettura usa il nuovo risultato.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindQuantity()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo type è oro; 0x0F7A è un altro reagente. Il secondo FindType sostituisce l’istantanea. saved conserva il valore precedente; l’ultima lettura usa il nuovo risultato.

---

[ru](API-UO-FindQuantity) · [en](API-UO-FindQuantity-en) · [uk](API-UO-FindQuantity-uk) · [de](API-UO-FindQuantity-de) · [fr](API-UO-FindQuantity-fr) · [it](API-UO-FindQuantity-it) · [es](API-UO-FindQuantity-es) · [zh-tw](API-UO-FindQuantity-zh-tw) · [ja](API-UO-FindQuantity-ja) · [ko](API-UO-FindQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
