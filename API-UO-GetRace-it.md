# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la razza del personaggio dal modello client.

## Sintassi esatta

```text
UO.GetRace() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun carattere caricato. Questo non è body/graphic e nemmeno serial.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. RegisterCharacterGetterAliases

Legge la razza del personaggio dal modello client. I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate. Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCharacterGetterAliases`.

#### 2. Invoke

Legge la razza del personaggio dal modello client. Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun carattere caricato. Questo non è body/graphic e nemmeno serial.

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Invoke`.

Risultato del comando esterno: Integer - 1=human, 2=elf, 3=gargoyle in base al modello client. 0 significa nessun carattere caricato. Questo non è body/graphic e nemmeno serial.


## Esempi

### Mostra il valore attuale del tuo personaggio

```vb
# Mostra il valore attuale del tuo personaggio
#
# Legge la razza del personaggio dal modello client.
#
# Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun
# carattere caricato. Questo non è body/graphic e nemmeno serial.

SUB Main()
    # La chiamata senza argomenti si riferisce a self. La razza del personaggio viene salvata in
    # value.
    # STR converte il numero per l'output e non modifica il significato del risultato.

    # La chiamata senza argomenti si riferisce a self. La razza del personaggio viene salvata in value.
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata senza argomenti si riferisce a self. La razza del personaggio viene salvata in value.
- STR converte il numero per l'output e non modifica il significato del risultato.

### Utilizzare il valore nella convalida dell'applicazione

```vb
# Utilizzare il valore nella convalida dell'applicazione
#
# Legge la razza del personaggio dal modello client.
#
# Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun
# carattere caricato. Questo non è body/graphic e nemmeno serial.

SUB Main()
    # Il valore viene letto una volta senza argomenti. La razza del personaggio viene utilizzata nel
    # calcolo o nella condizione mostrata.
    # Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo
    # memorizza le unità server e le restrizioni sopra descritte.

    # Il valore viene letto una volta senza argomenti. La razza del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
    VAR value = UO.GetRace()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore viene letto una volta senza argomenti. La razza del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

### Vedi il cambiamento in un secondo

```vb
# Vedi il cambiamento in un secondo
#
# Legge la razza del personaggio dal modello client.
#
# Integer - 1=human, 2=elf, 3=gargoyle a seconda del modello del cliente. 0 significa nessun
# carattere caricato. Questo non è body/graphic e nemmeno serial.

SUB Main()
    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una
    # pausa in millisecondi tra le istantanee.
    # Cambiamento rispetto: razza del personaggio. Un esempio non cambia nulla al mondo e non
    # aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
- Cambiamento rispetto: razza del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
