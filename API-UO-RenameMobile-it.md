# UO.RenameMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la modifica del nome del personaggio/animale domestico.

## Sintassi esatta

```text
UO.RenameMobile(MobID:Any, NewName:Any) -> Unit
```

## Parametri

- `mobile` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `MobID` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `newName` — SMS tramite ToString; salvato come trasmesso.
- `NewName` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, name). API non controlla CanChangeName e non modifica lo stesso Name locale.
- Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede la modifica del nome del personaggio/animale domestico.

L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, name). API non controlla CanChangeName e non modifica lo stesso Name locale.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RenameMobile

L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, name). API non controlla CanChangeName e non modifica lo stesso Name locale.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RenameMobile`.

Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede la modifica del nome del personaggio/animale domestico.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la modifica del nome del personaggio/animale domestico.

    # Richiede la modifica del nome del personaggio/animale domestico.
    Dim id = UO.GetSerial("lasttarget")
    If UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Companion")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la modifica del nome del personaggio/animale domestico.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la modifica del nome del personaggio/animale domestico.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial,
    # name). API non controlla CanChangeName e non modifica lo stesso Name locale.

    # L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, name). API non controlla CanChangeName e non modifica lo stesso Name locale.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) And UO.MobileCanBeRenamed(id) Then
        UO.RenameMobile(id, "Guardian")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- L'ordine è serial, poi il nuovo nome. Bridge.RenameMobile chiama GameActions.Rename(serial, name). API non controlla CanChangeName e non modifica lo stesso Name locale.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la modifica del nome del personaggio/animale domestico.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed;
    # la richiesta non garantisce l'accettazione del nome.

    # Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.
    RenamePet(UO.GetSerial("lasttarget"), "Companion")
End Sub

Sub RenamePet(id, name)
    # Il controllo degli attributi locali consente l'invio della richiesta
    If UO.MobileCanBeRenamed(id) And Len(name) > 0 Then
        UO.RenameMobile(id, name)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il server controlla l'autorizzazione a rinominare. Per gli animali domestici, controlla prima MobileCanBeRenamed; la richiesta non garantisce l'accettazione del nome.

---

[ru](API-UO-RenameMobile) · [en](API-UO-RenameMobile-en) · [uk](API-UO-RenameMobile-uk) · [de](API-UO-RenameMobile-de) · [fr](API-UO-RenameMobile-fr) · [it](API-UO-RenameMobile-it) · [es](API-UO-RenameMobile-es) · [zh-tw](API-UO-RenameMobile-zh-tw) · [ja](API-UO-RenameMobile-ja) · [ko](API-UO-RenameMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
