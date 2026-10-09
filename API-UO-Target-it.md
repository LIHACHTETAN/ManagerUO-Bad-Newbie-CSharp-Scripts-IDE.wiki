# UO.Target

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.

## Sintassi esatta

```text
UO.Target() -> Unit
UO.Target(object:Any) -> Unit
UO.Target(targetKey:Any, target:Any) -> Unit
UO.Target(targetKey:Any, target:Any, targetType:Any, type:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parametri

- `object` — Un argomento: serial/alias viene impostato tramite WaitTargetObject. Senza argomenti - CancelTarget.
- `targetKey` — Nelle forme 2/7 gli argomenti Integer ID target richiedono, solitamente UO.TargetID(). Viene inviato direttamente al pacchetto, non è keypress.
- `target` — Modulo 2: serial/alias o "lasttile". Modulo 7: oggetto serial; "ground" lascia serial=0.
- `targetType` — Solo modulo 7: tipo di protocollo target, solitamente oggetto 0, 1 tile. Ridotto a byte.
- `type` — Solo modulo 7: graphic e coordinate mondiali per tile/oggetto sconosciuto; graphic/X/Y si riducono a ushort, Z a sbyte. Per i noti entity, bridge li sostituisce con i campi attuali entity.
- `x` — Solo modulo 7: graphic e coordinate mondiali per tile/oggetto sconosciuto; graphic/X/Y si riducono a ushort, Z a sbyte. Per i noti entity, bridge li sostituisce con i campi attuali entity.
- `y` — Solo modulo 7: graphic e coordinate mondiali per tile/oggetto sconosciuto; graphic/X/Y si riducono a ushort, Z a sbyte. Per i noti entity, bridge li sostituisce con i campi attuali entity.
- `z` — Solo modulo 7: graphic e coordinate mondiali per tile/oggetto sconosciuto; graphic/X/Y si riducono a ushort, Z a sbyte. Per i noti entity, bridge li sostituisce con i campi attuali entity.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- I moduli senza/uno argomento vanno a ExecuteLegacyManualAlias e gestiscono la coda. I moduli 2/7 chiamano direttamente Target e inviano Send_TargetObject, non la coda del target successivo.
- Nella forma 2 "lasttile" prende graphic/X/Y/Z del target tile salvato; la sua assenza visualizza un messaggio. Anche un alias di oggetto sconosciuto visualizza un messaggio. Il modulo 7 con targetType=0 tenta di risolvere serial; gli altri tipi lasciano serial=0.
- Bridge.Target non controlla la corrispondenza cursor/targetKey attiva; passare l'attuale ID. Non utilizzare il vecchio key della richiesta precedente. La chiamata non attende di essere accettata dal server.
- Le forme esplicite con 2/7 argomenti inviano direttamente il pacchetto: serial negativo diventa 0, targetKey viene convertito in uint; il ramo non cancella il cursore/la coda locale e non aggiorna TicksTarget. TargetToObject/TargetToTile usano un altro percorso per il cursore attivo del client.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.

I moduli senza/uno argomento vanno a ExecuteLegacyManualAlias e gestiscono la coda. I moduli 2/7 chiamano direttamente Target e inviano Send_TargetObject, non la coda del target successivo.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. Target

I moduli senza/uno argomento vanno a ExecuteLegacyManualAlias e gestiscono la coda. I moduli 2/7 chiamano direttamente Target e inviano Send_TargetObject, non la coda del target successivo.

Nella forma 2 "lasttile" prende graphic/X/Y/Z del target tile salvato; la sua assenza visualizza un messaggio. Anche un alias di oggetto sconosciuto visualizza un messaggio. Il modulo 7 con targetType=0 tenta di risolvere serial; gli altri tipi lasciano serial=0.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Target`.

#### 3. Target

Nella forma 2 "lasttile" prende graphic/X/Y/Z del target tile salvato; la sua assenza visualizza un messaggio. Anche un alias di oggetto sconosciuto visualizza un messaggio. Il modulo 7 con targetType=0 tenta di risolvere serial; gli altri tipi lasciano serial=0.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Target`.

Bridge.Target non controlla la corrispondenza cursor/targetKey attiva; passare l'attuale ID. Non utilizzare il vecchio key della richiesta precedente. La chiamata non attende di essere accettata dal server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.

    # Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.
    UO.Target("self")
    UO.Print(UO.Waiting())
    UO.Target()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # I moduli senza/uno argomento vanno a ExecuteLegacyManualAlias e gestiscono la coda. Moduli 2/7
    # chiama direttamente Target e invia Send_TargetObject, non la coda del bersaglio successivo.

    # I moduli senza/uno argomento vanno a ExecuteLegacyManualAlias e gestiscono la coda. I moduli 2/7 chiamano direttamente Target e inviano Send_TargetObject, non la coda del target successivo.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "self")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- I moduli senza/uno argomento vanno a ExecuteLegacyManualAlias e gestiscono la coda. I moduli 2/7 chiamano direttamente Target e inviano Send_TargetObject, non la coda del target successivo.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Annulla/imposta la destinazione prevista o invia un pacchetto target esplicito.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.Target non controlla la corrispondenza cursor/targetKey attiva; passare l'attuale ID. No
    # utilizzare il vecchio key della richiesta precedente. La chiamata non attende di essere accettata dal server.

    # Bridge.Target non controlla la corrispondenza cursor/targetKey attiva; passare l'attuale ID. Non utilizzare il vecchio key della richiesta precedente. La chiamata non attende di essere accettata dal server.
    If UO.TargetPresent() Then
        UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.Target non controlla la corrispondenza cursor/targetKey attiva; passare l'attuale ID. Non utilizzare il vecchio key della richiesta precedente. La chiamata non attende di essere accettata dal server.

---

[ru](API-UO-Target) · [en](API-UO-Target-en) · [uk](API-UO-Target-uk) · [de](API-UO-Target-de) · [fr](API-UO-Target-fr) · [it](API-UO-Target-it) · [es](API-UO-Target-es) · [zh-tw](API-UO-Target-zh-tw) · [ja](API-UO-Target-ja) · [ko](API-UO-Target-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
