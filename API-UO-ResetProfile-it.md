# UO.ResetProfile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ripristina il profilo attivo ai valori predefiniti.

## Sintassi esatta

```text
UO.ResetProfile() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ResetProfile chiama ProfileManager.ResetCurrentProfileToDefault; se non c'è nessun profilo attivo, viene visualizzato un errore. Modifica le impostazioni locali, pertanto i valori utente salvati potrebbero andare persi.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Ripristina il profilo attivo ai valori predefiniti.

ResetProfile chiama ProfileManager.ResetCurrentProfileToDefault; se non c'è nessun profilo attivo, viene visualizzato un errore. Modifica le impostazioni locali, pertanto i valori utente salvati potrebbero andare persi.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. ResetProfile

ResetProfile chiama ProfileManager.ResetCurrentProfileToDefault; se non c'è nessun profilo attivo, viene visualizzato un errore. Modifica le impostazioni locali, pertanto i valori utente salvati potrebbero andare persi.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ResetProfile`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Ripristina il profilo attivo ai valori predefiniti.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Ripristina il profilo attivo ai valori predefiniti.

    # Ripristina il profilo attivo ai valori predefiniti.
    UO.ResetProfile()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ripristina il profilo attivo ai valori predefiniti.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Ripristina il profilo attivo ai valori predefiniti.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ResetProfile chiama ProfileManager.ResetCurrentProfileToDefault; se non c'è nessun profilo attivo,
    # viene visualizzato un errore. Modifica le impostazioni locali, quindi salva i valori utente
    # potrebbe essere perso.

    # ResetProfile chiama ProfileManager.ResetCurrentProfileToDefault; se non c'è nessun profilo attivo, viene visualizzato un errore. Modifica le impostazioni locali, pertanto i valori utente salvati potrebbero andare persi.
    UO.Print(UO.ProfileName())
    UO.ResetProfile()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ResetProfile chiama ProfileManager.ResetCurrentProfileToDefault; se non c'è nessun profilo attivo, viene visualizzato un errore. Modifica le impostazioni locali, pertanto i valori utente salvati potrebbero andare persi.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Ripristina il profilo attivo ai valori predefiniti.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.ResetProfile()
    UO.SaveConfig()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-ResetProfile) · [en](API-UO-ResetProfile-en) · [uk](API-UO-ResetProfile-uk) · [de](API-UO-ResetProfile-de) · [fr](API-UO-ResetProfile-fr) · [it](API-UO-ResetProfile-it) · [es](API-UO-ResetProfile-es) · [zh-tw](API-UO-ResetProfile-zh-tw) · [ja](API-UO-ResetProfile-ja) · [ko](API-UO-ResetProfile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
