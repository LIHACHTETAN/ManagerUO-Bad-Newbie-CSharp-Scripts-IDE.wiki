# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica il campo di un server esistente gump.

## Sintassi esatta

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Parametri

- `gumpId` — Solo forma a quattro argomenti: serial/id o indice zero gump. Modulo con tre usi -1 - selezionato/ultimo gump.
- `identifier` — Stringa "checkbox", "radio" o "textentry", le maiuscole e minuscole non sono importanti. Un nome non supportato non modifica il campo.
- `key` — Integer: primo elemento LocalSerial/ID, quindi indice zero tra gli elementi del tipo specificato. Nessun elemento: messaggio di errore.
- `stateValue` — Per checkbox/radio: "checked", "true" senza distinzione tra maiuscole e minuscole o Integer riconosciuto diverso da zero include; l'altro si spegne. Per textentry: tutto il testo tramite ToString.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SetGumpValue chiama TrySetGumpValue; quando 0 visualizza un messaggio. Cambia il campo locale di uno gump già esistente e non registra hook in attesa di una nuova finestra.
- La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetGump

Modifica il campo di un server esistente gump.

SetGumpValue chiama TrySetGumpValue; quando 0 visualizza un messaggio. Cambia il campo locale di uno gump già esistente e non registra hook in attesa di una nuova finestra.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetGump`.

#### 2. SetGumpValue

SetGumpValue chiama TrySetGumpValue; quando 0 visualizza un messaggio. Cambia il campo locale di uno gump già esistente e non registra hook in attesa di una nuova finestra.

La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TrySetGumpValueUnsafe`.

La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Modifica il campo di un server esistente gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica il campo di un server esistente gump.

    # Modifica il campo di un server esistente gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica il campo di un server esistente gump.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Modifica il campo di un server esistente gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # SetGumpValue chiama TrySetGumpValue; quando 0 visualizza un messaggio. Modifica già il campo locale
    # gump esistente e non registra hook in attesa di una nuova finestra.

    # SetGumpValue chiama TrySetGumpValue; quando 0 visualizza un messaggio. Cambia il campo locale di uno gump già esistente e non registra hook in attesa di una nuova finestra.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- SetGumpValue chiama TrySetGumpValue; quando 0 visualizza un messaggio. Cambia il campo locale di uno gump già esistente e non registra hook in attesa di una nuova finestra.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Modifica il campo di un server esistente gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere, seleziona
    # pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.

    # La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La modifica di checkbox/textentry non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; i pulsanti di opzione vengono elaborati in una vista separata.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
