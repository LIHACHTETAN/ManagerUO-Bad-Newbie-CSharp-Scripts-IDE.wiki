# UO.WaitTargetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

## Sintassi esatta

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```

## Parametri

- `type` — Graphic/type Integer, hex-string o nome installato type. Questo non è un articolo serial.
- `color` — Opzionale Integer hue; per impostazione predefinita -1 è di qualsiasi colore.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Ambito: Zaino con ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.
- Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitTargetType

Cerca un oggetto in graphic/hue e lo inserisce nella coda del bersaglio successivo.

Ambito: Zaino con ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetType`.

#### 2. FindType

Ambito: Zaino con ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.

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
    UO.WaitTargetType("0x0E21")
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
    # Ambito: Zaino con ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; a
    # serial>0 viene chiamato da bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime
    # TicksTarget.

    # Ambito: Zaino con ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.
    UO.WaitTargetType("0x0E21", -1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ambito: Zaino con ricerca ricorsiva. Bridge.FindType restituisce lo serial trovato; quando serial>0 si chiama bridge.WaitTargetObject. Questi metodi non aggiornano direttamente runtime TicksTarget.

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
    UO.WaitTargetType("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Nessun articolo: messaggio e CancelNextTarget. La ricerca può cambiare il generale FindItem/FoundItems; la squadra non utilizza l'oggetto trovato e non aspetta cursor.

---

[ru](API-UO-WaitTargetType) · [en](API-UO-WaitTargetType-en) · [uk](API-UO-WaitTargetType-uk) · [de](API-UO-WaitTargetType-de) · [fr](API-UO-WaitTargetType-fr) · [it](API-UO-WaitTargetType-it) · [es](API-UO-WaitTargetType-es) · [zh-tw](API-UO-WaitTargetType-zh-tw) · [ja](API-UO-WaitTargetType-ja) · [ko](API-UO-WaitTargetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
