# UO.SaveHotkeys

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Salva macro e tasti di scelta rapida.

## Sintassi esatta

```text
UO.SaveHotkeys() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SaveHotkeys chiama _world.Macros.Save tramite Invoke. Viene salvata la tabella macro locale del profilo corrente.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Salva macro e tasti di scelta rapida.

SaveHotkeys chiama _world.Macros.Save tramite Invoke. Viene salvata la tabella macro locale del profilo corrente.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SaveHotkeys

SaveHotkeys chiama _world.Macros.Save tramite Invoke. Viene salvata la tabella macro locale del profilo corrente.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SaveHotkeys`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Salva macro e tasti di scelta rapida.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Salva macro e tasti di scelta rapida.

    # Salva macro e tasti di scelta rapida.
    UO.SaveHotkeys()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva macro e tasti di scelta rapida.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Salva macro e tasti di scelta rapida.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # SaveHotkeys chiama _world.Macros.Save tramite Invoke. La tabella macro locale viene salvata
    # profilo attuale.

    # SaveHotkeys chiama _world.Macros.Save tramite Invoke. Viene salvata la tabella macro locale del profilo corrente.
    UO.Print(UO.ProfileName())
    UO.SaveHotkeys()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- SaveHotkeys chiama _world.Macros.Save tramite Invoke. Viene salvata la tabella macro locale del profilo corrente.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Salva macro e tasti di scelta rapida.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.SaveHotkeys()
    UO.LoadHotkeys()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-SaveHotkeys) · [en](API-UO-SaveHotkeys-en) · [uk](API-UO-SaveHotkeys-uk) · [de](API-UO-SaveHotkeys-de) · [fr](API-UO-SaveHotkeys-fr) · [it](API-UO-SaveHotkeys-it) · [es](API-UO-SaveHotkeys-es) · [zh-tw](API-UO-SaveHotkeys-zh-tw) · [ja](API-UO-SaveHotkeys-ja) · [ko](API-UO-SaveHotkeys-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
