# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

## Sintassi esatta

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## Parametri

- `type` — Graphic/type Integer, hex-string o nome installato type. Questo non è un articolo serial.
- `color` — Opzionale Integer hue; per impostazione predefinita -1 è di qualsiasi colore.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Regione: ground/container selector 1 senza ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.
- Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitTargetGround

Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

Regione: ground/container selector 1 senza ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetGround`.

#### 2. FindType

Regione: ground/container selector 1 senza ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.

Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindType`.

#### 3. WaitTargetObject

Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

    # Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
    UO.WaitTargetGround("0x0E21")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Regione: ground/container selector 1 senza ricerca ricorsiva. Bridge.FindType ritorna
    # trovato serial; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non lo fanno direttamente
    # aggiornare runtime TicksTarget.

    # Regione: ground/container selector 1 senza ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Regione: ground/container selector 1 senza ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems;
    # la squadra non utilizza l'oggetto trovato e non aspetta cursor.

    # Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
