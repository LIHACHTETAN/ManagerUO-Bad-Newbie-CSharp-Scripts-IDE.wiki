# UO.Direction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la direzione del carattere dal modello client.

## Sintassi esatta

```text
UO.Direction() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Direzione Integer - mobile senza bit di rotazione: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per l'ignoto mobile il ritorno è 0, che significa anche nord.

## Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. RegisterCharacterGetterAliases

Legge la direzione del carattere dal modello client. I dati locali già ricevuti vengono letti. La richiesta non apre status e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate. Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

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

AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RegisterCharacterGetterAliases`.

#### 2. GetDir

Il metodo `GetDir` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetDir`.

Risultato del comando esterno: Integer - direzione mobile senza bit di marcia: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Per l'ignoto mobile il ritorno è 0, che significa anche nord.


## Esempi

### Mostra il valore attuale del tuo personaggio

```vb
# Mostra il valore attuale del tuo personaggio
#
# Legge la direzione del carattere dal modello client.
#
# Direzione Integer - mobile senza bit di rotazione: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Per l'ignoto mobile il ritorno è 0, che significa anche nord.

SUB Main()
    # La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene salvata in
    # value.
    # STR converte il numero per l'output e non modifica il significato del risultato.

    # La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene salvata in value.
    VAR value = UO.Direction()
    UO.Print('Direction: ' + STR(value))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La chiamata senza argomenti si riferisce a self. La direzione del personaggio viene salvata in value.
- STR converte il numero per l'output e non modifica il significato del risultato.

### Utilizzare il valore nella convalida dell'applicazione

```vb
# Utilizzare il valore nella convalida dell'applicazione
#
# Legge la direzione del carattere dal modello client.
#
# Direzione Integer - mobile senza bit di rotazione: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Per l'ignoto mobile il ritorno è 0, che significa anche nord.

SUB Main()
    # Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata
    # nel calcolo o nella condizione mostrata.
    # Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo
    # memorizza le unità server e le restrizioni sopra descritte.

    # Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
    VAR value = UO.Direction()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore viene letto una volta senza argomenti. La direzione del carattere viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

### Vedi il cambiamento in un secondo

```vb
# Vedi il cambiamento in un secondo
#
# Legge la direzione del carattere dal modello client.
#
# Direzione Integer - mobile senza bit di rotazione: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Per l'ignoto mobile il ritorno è 0, che significa anche nord.

SUB Main()
    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una
    # pausa in millisecondi tra le istantanee.
    # Cambiamento rispetto: direzione del personaggio. Un esempio non cambia nulla al mondo e non
    # aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

    # Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
    VAR before = UO.Direction()
    WAIT(1000)
    VAR after = UO.Direction()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. WAIT(1000) fornisce una pausa in millisecondi tra le istantanee.
- Cambiamento rispetto: direzione del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

---

[ru](API-UO-Direction) · [en](API-UO-Direction-en) · [uk](API-UO-Direction-uk) · [de](API-UO-Direction-de) · [fr](API-UO-Direction-fr) · [it](API-UO-Direction-it) · [es](API-UO-Direction-es) · [zh-tw](API-UO-Direction-zh-tw) · [ja](API-UO-Direction-ja) · [ko](API-UO-Direction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
