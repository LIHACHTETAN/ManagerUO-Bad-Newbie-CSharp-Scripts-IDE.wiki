# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Seleziona un server esistente gump per le chiamate successive.

## Sintassi esatta

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## Parametri

- `id` — Integer: corrisponde prima a LocalSerial o ServerSerial, quindi all'indice zero nell'elenco corrente gumps. Questi non sono pulsanti ID.
- `gumpId` — Integer: corrisponde prima a LocalSerial o ServerSerial, quindi all'indice zero nell'elenco corrente gumps. Questi non sono pulsanti ID.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.SelectGump salva _selectedServerGump. Se serial non corrisponde, prende l'indice 0..count-1. Non trovato: lo gump selezionato diventa null e viene visualizzato un messaggio.
- Gump non si apre e non viene inviata alcuna risposta al server. Gli indici cambiano quando le finestre vengono aperte/chiuse; per la selezione di stable utilizzare l'attuale serial/id.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Seleziona un server esistente gump per le chiamate successive.

Bridge.SelectGump salva _selectedServerGump. Se serial non corrisponde, prende l'indice 0..count-1. Non trovato: lo gump selezionato diventa null e viene visualizzato un messaggio.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump salva _selectedServerGump. Se serial non corrisponde, prende l'indice 0..count-1. Non trovato: lo gump selezionato diventa null e viene visualizzato un messaggio.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SelectGump`.

Gump non si apre e non viene inviata alcuna risposta al server. Gli indici cambiano quando le finestre vengono aperte/chiuse; per la selezione di stable utilizzare l'attuale serial/id.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Seleziona un server esistente gump per le chiamate successive.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Seleziona un server esistente gump per le chiamate successive.

    # Seleziona un server esistente gump per le chiamate successive.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Seleziona un server esistente gump per le chiamate successive.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Seleziona un server esistente gump per le chiamate successive.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.SelectGump salva _selectedServerGump. Se serial non corrisponde, prende l'indice
    # 0..count-1. Non trovato: lo gump selezionato diventa null e viene visualizzato un messaggio.

    # Bridge.SelectGump salva _selectedServerGump. Se serial non corrisponde, prende l'indice 0..count-1. Non trovato: lo gump selezionato diventa null e viene visualizzato un messaggio.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.SelectGump salva _selectedServerGump. Se serial non corrisponde, prende l'indice 0..count-1. Non trovato: lo gump selezionato diventa null e viene visualizzato un messaggio.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Seleziona un server esistente gump per le chiamate successive.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Gump non si apre e non viene inviata alcuna risposta al server. Gli indici cambiano durante l'apertura/chiusura
    # finestre; per la selezione di stable utilizzare l'attuale serial/id.

    # Gump non si apre e non viene inviata alcuna risposta al server. Gli indici cambiano quando le finestre vengono aperte/chiuse; per la selezione di stable utilizzare l'attuale serial/id.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Gump non si apre e non viene inviata alcuna risposta al server. Gli indici cambiano quando le finestre vengono aperte/chiuse; per la selezione di stable utilizzare l'attuale serial/id.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
