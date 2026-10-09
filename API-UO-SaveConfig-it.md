# UO.SaveConfig

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Salva il profilo corrente ClassicUO.

## Sintassi esatta

```text
UO.SaveConfig() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SaveConfig chiama ProfileManager.SaveCurrentProfile tramite Invoke. Il comando scrive le impostazioni del profilo locale; il percorso è preso da ProfileManager.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SaveConfig

Salva il profilo corrente ClassicUO.

SaveConfig chiama ProfileManager.SaveCurrentProfile tramite Invoke. Il comando scrive le impostazioni del profilo locale; il percorso è preso da ProfileManager.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SaveConfig`.

#### 2. SaveConfig

SaveConfig chiama ProfileManager.SaveCurrentProfile tramite Invoke. Il comando scrive le impostazioni del profilo locale; il percorso è preso da ProfileManager.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SaveConfig`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Salva il profilo corrente ClassicUO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Salva il profilo corrente ClassicUO.

    # Salva il profilo corrente ClassicUO.
    UO.SaveConfig()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva il profilo corrente ClassicUO.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Salva il profilo corrente ClassicUO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # SaveConfig chiama ProfileManager.SaveCurrentProfile tramite Invoke. Il comando scrive
    # impostazioni del profilo locale; il percorso è preso da ProfileManager.

    # SaveConfig chiama ProfileManager.SaveCurrentProfile tramite Invoke. Il comando scrive le impostazioni del profilo locale; il percorso è preso da ProfileManager.
    UO.Print(UO.ProfileName())
    UO.SaveConfig()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- SaveConfig chiama ProfileManager.SaveCurrentProfile tramite Invoke. Il comando scrive le impostazioni del profilo locale; il percorso è preso da ProfileManager.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Salva il profilo corrente ClassicUO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.SaveConfig()
    UO.Print(UO.ShardPath())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-SaveConfig) · [en](API-UO-SaveConfig-en) · [uk](API-UO-SaveConfig-uk) · [de](API-UO-SaveConfig-de) · [fr](API-UO-SaveConfig-fr) · [it](API-UO-SaveConfig-it) · [es](API-UO-SaveConfig-es) · [zh-tw](API-UO-SaveConfig-zh-tw) · [ja](API-UO-SaveConfig-ja) · [ko](API-UO-SaveConfig-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
