# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Tenta di scrivere il testo su textentry dell'attuale gump.

## Sintassi esatta

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Parametri

- `Value` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.
- Il futuro gump non aspetta, non apre prompt e non registra hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Tenta di scrivere il testo su textentry dell'attuale gump.

ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.

Il futuro gump non aspetta, non apre prompt e non registra hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Il futuro gump non aspetta, non apre prompt e non registra hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TrySetGumpValueUnsafe`.

Il futuro gump non aspetta, non apre prompt e non registra hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Tenta di scrivere il testo su textentry dell'attuale gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Tenta di scrivere il testo su textentry dell'attuale gump.

    # Tenta di scrivere il testo su textentry dell'attuale gump.
    UO.WaitTextEntry("Example")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Tenta di scrivere il testo su textentry dell'attuale gump.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Tenta di scrivere il testo su textentry dell'attuale gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no
    # è un normale indice zero: la scrittura è possibile solo se il campo esiste
    # mappa su tale ID nell'implementazione gump.

    # ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility chiama SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 non è un normale indice nullo: la scrittura è possibile solo se un campo esistente è mappato a tale ID nell'implementazione gump.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Tenta di scrivere il testo su textentry dell'attuale gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il futuro gump non aspetta, non apre prompt e non registra hook. Se non esiste un campo adatto,
    # SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.

    # Il futuro gump non aspetta, non apre prompt e non registra hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il futuro gump non aspetta, non apre prompt e non registra hook. Se non è presente alcun campo corrispondente, SetGumpValue visualizza un messaggio. Per un campo noto, utilizzare SetGump con un ID/indice esplicito.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
