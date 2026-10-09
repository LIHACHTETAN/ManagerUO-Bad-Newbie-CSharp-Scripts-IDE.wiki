# UO.LoadHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Carica macro e tasti di scelta rapida salvati.

## Sintassi esatta

```text
UO.LoadHotkeys() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Carica macro e tasti di scelta rapida salvati.

LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. LoadHotkeys

LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `LoadHotkeys`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Carica macro e tasti di scelta rapida salvati.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Carica macro e tasti di scelta rapida salvati.

    # Carica macro e tasti di scelta rapida salvati.
    UO.LoadHotkeys()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Carica macro e tasti di scelta rapida salvati.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Carica macro e tasti di scelta rapida salvati.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita
    # dati del profilo locale.

    # LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.
    UO.Print(UO.ProfileName())
    UO.LoadHotkeys()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- LoadHotkeys chiama _world.Macros.Load tramite Invoke. La tabella macro corrente viene sostituita con i dati del profilo locale.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Carica macro e tasti di scelta rapida salvati.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.LoadHotkeys()
    UO.Print("Macros loaded")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-LoadHotkeys) · [en](API-UO-LoadHotkeys-en) · [uk](API-UO-LoadHotkeys-uk) · [de](API-UO-LoadHotkeys-de) · [fr](API-UO-LoadHotkeys-fr) · [it](API-UO-LoadHotkeys-it) · [es](API-UO-LoadHotkeys-es) · [zh-tw](API-UO-LoadHotkeys-zh-tw) · [ja](API-UO-LoadHotkeys-ja) · [ko](API-UO-LoadHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
