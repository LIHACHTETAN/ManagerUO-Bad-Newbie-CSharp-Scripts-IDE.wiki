# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il sesso e il codice razziale dal modello client.

## Sintassi esatta

```text
UO.GetSex() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer - codice compatibile: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Senza carattere anche 0, quindi verificare la disponibilità di Exists(self). Questo non è un semplice Boolean female.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. RegisterCharacterGetterAliases

Legge il sesso e il codice razziale dal modello client. I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate. Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCharacterGetterAliases`.

#### 2. Invoke

Legge il sesso e il codice razziale dal modello client. Integer - codice compatibile: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Senza carattere anche 0, quindi verificare la disponibilità di Exists(self). Questo non è un semplice Boolean female.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Invoke`.

Riepilogo comandi esterni: Integer - codice compatibile: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Senza carattere anche 0, quindi verificare la disponibilità di Exists(self). Questo non è un semplice Boolean female.


## Esempi

### Mostra il valore attuale del tuo personaggio

```vb
# Mostra il valore attuale del tuo personaggio
#
# Legge il sesso e il codice razziale dal modello client.
#
# Integer - codice compatibile: 0=human male, 1=human female, 2=elf male, 3=elf female,
# 4=gargoyle male, 5=gargoyle female. Senza carattere anche 0, quindi verificare la
# disponibilità di Exists(self). Questo non è un semplice Boolean female.

SUB Main()
    # La chiamata senza argomenti si riferisce a self. Il sesso e il codice razza sono memorizzati
    # in value.
    # STR converte il numero per l'output e non modifica il significato del risultato.

    # La chiamata senza argomenti si riferisce a self. Il sesso e il codice razza sono memorizzati in value.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata senza argomenti si riferisce a self. Il sesso e il codice razza sono memorizzati in value.
- STR converte il numero per l'output e non modifica il significato del risultato.

### Utilizzare il valore nella convalida dell'applicazione

```vb
# Utilizzare il valore nella convalida dell'applicazione
#
# Legge il sesso e il codice razziale dal modello client.
#
# Integer - codice compatibile: 0=human male, 1=human female, 2=elf male, 3=elf female,
# 4=gargoyle male, 5=gargoyle female. Senza carattere anche 0, quindi verificare la
# disponibilità di Exists(self). Questo non è un semplice Boolean female.

SUB Main()
    # Il valore viene letto una volta senza argomenti. Il sesso e il codice razza vengono utilizzati
    # nel calcolo o nella condizione mostrata.
    # Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo
    # memorizza le unità server e le restrizioni sopra descritte.

    # Il valore viene letto una volta senza argomenti. Il sesso e il codice razza vengono utilizzati nel calcolo o nella condizione mostrata.
    VAR value = UO.GetSex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore viene letto una volta senza argomenti. Il sesso e il codice razza vengono utilizzati nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

### Vedi il cambiamento in un secondo

```vb
# Vedi il cambiamento in un secondo
#
# Legge il sesso e il codice razziale dal modello client.
#
# Integer - codice compatibile: 0=human male, 1=human female, 2=elf male, 3=elf female,
# 4=gargoyle male, 5=gargoyle female. Senza carattere anche 0, quindi verificare la
# disponibilità di Exists(self). Questo non è un semplice Boolean female.

SUB Main()
    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una
    # pausa in millisecondi tra le istantanee.
    # Il cambiamento viene confrontato: genere e codice razziale. Un esempio non cambia nulla al
    # mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
- Il cambiamento viene confrontato: genere e codice razziale. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
