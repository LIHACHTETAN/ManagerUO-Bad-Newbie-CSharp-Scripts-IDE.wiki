# UO.FindFullQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il totale delle unità memorizzato dall’ultima ricerca.

## Sintassi esatta

```text
UO.FindFullQuantity() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer — somma di max(1, Amount) degli oggetti trovati, più 1 per ogni personaggio trovato. Nessun risultato: 0. Due pile da 50 danno 100; FindCount() dà 2. Il totale è memorizzato al momento della ricerca.

## Comportamento

- FindType con 1–5 argomenti, FindTypeEx e Count/CountEx/CountGround sostituiscono i risultati di questo script. Una ricerca senza corrispondenze svuota l’istantanea. Salvare i valori utili prima di una nuova ricerca.
- Queste chiamate non avviano ricerche, non aprono contenitori, non spostano oggetti e non inviano pacchetti. Usano i dati caricati dal client. FindCount(id) non richiede una ricerca precedente e non ne modifica i risultati.
- FindItem/FindCount()/FindFullQuantity sono istantanee della ricerca. FindQuantity e FindCount(id) leggono la quantità attuale; l’oggetto può cambiare o sparire dopo la ricerca.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Legge il numero totale di unità nell'ultima istantanea di ricerca. In questa fase vengono chiamati `FindFullQuantity`. I dati appartengono all'ultima ricerca normale di questo script. FindType con argomenti 1–5, FindTypeEx, Count/CountEx/CountGround sostituiscono i risultati. Non sono necessari comandi avanzati di caratteri filtrati per modificare questa istantanea. Una nuova ricerca senza corrispondenze reimposta FindItem, FindCount e FindFullQuantity e cancella GetFoundItems. La sola lettura di un risultato non attiva una nuova ricerca.

```csharp
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. FindFullQuantity

Il metodo `FindFullQuantity` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindFullQuantity`.

Risultato del comando esterno: Integer - la somma di max(1, Amount) degli elementi trovati; Ogni carattere trovato aggiunge 1. 0 nessuna corrispondenza. Due stack di 50 danno 100, mentre FindCount dà 2. Questa è un'istantanea al momento della ricerca, non un importo costantemente aggiornato.


## Esempi

### Leggere una ricerca d’oro

```vb
# Leggere una ricerca d’oro
#
# Legge il totale delle unità memorizzato dall’ultima ricerca.
#
# Integer — somma di max(1, Amount) degli oggetti trovati, più 1 per ogni personaggio trovato.
# Nessun risultato: 0. Due pile da 50 danno 100; FindCount() dà 2. Il totale è memorizzato al
# momento della ricerca.

SUB Main()
    # type=0x0EED è oro; color=-1 accetta ogni colore; backpack seleziona il contenuto diretto in
    # questa forma di FindType. value conserva il risultato; STR lo mostra come testo.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type=0x0EED è oro; color=-1 accetta ogni colore; backpack seleziona il contenuto diretto in questa forma di FindType. value conserva il risultato; STR lo mostra come testo.

### Confrontare oggetti, pila e totale

```vb
# Confrontare oggetti, pila e totale
#
# Legge il totale delle unità memorizzato dall’ultima ricerca.
#
# Integer — somma di max(1, Amount) degli oggetti trovati, più 1 per ogni personaggio trovato.
# Nessun risultato: 0. Due pile da 50 danno 100; FindCount() dà 2. Il totale è memorizzato al
# momento della ricerca.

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
# Legge il totale delle unità memorizzato dall’ultima ricerca.
#
# Integer — somma di max(1, Amount) degli oggetti trovati, più 1 per ogni personaggio trovato.
# Nessun risultato: 0. Due pile da 50 danno 100; FindCount() dà 2. Il totale è memorizzato al
# momento della ricerca.

SUB Main()
    # Il primo type è oro; 0x0F7A è un altro reagente. Il secondo FindType sostituisce l’istantanea.
    # saved conserva il valore precedente; l’ultima lettura usa il nuovo risultato.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindFullQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindFullQuantity()))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo type è oro; 0x0F7A è un altro reagente. Il secondo FindType sostituisce l’istantanea. saved conserva il valore precedente; l’ultima lettura usa il nuovo risultato.

---

[ru](API-UO-FindFullQuantity) · [en](API-UO-FindFullQuantity-en) · [uk](API-UO-FindFullQuantity-uk) · [de](API-UO-FindFullQuantity-de) · [fr](API-UO-FindFullQuantity-fr) · [it](API-UO-FindFullQuantity-it) · [es](API-UO-FindFullQuantity-es) · [zh-tw](API-UO-FindFullQuantity-zh-tw) · [ja](API-UO-FindFullQuantity-ja) · [ko](API-UO-FindFullQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
