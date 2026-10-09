# UO.UnsetCatchBag

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella il contenitore di ricezione per Grab.

## Sintassi esatta

```text
UO.UnsetCatchBag() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama UnsetReceivingContainer; bridge assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Cancella il contenitore di ricezione per Grab.

ExecuteLegacyManualAlias chiama UnsetReceivingContainer; bridge assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. UnsetReceivingContainer

ExecuteLegacyManualAlias chiama UnsetReceivingContainer; bridge assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UnsetReceivingContainer`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cancella il contenitore di ricezione per Grab.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cancella il contenitore di ricezione per Grab.

    # Cancella il contenitore di ricezione per Grab.
    UO.UnsetCatchBag()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella il contenitore di ricezione per Grab.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cancella il contenitore di ricezione per Grab.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama UnsetReceivingContainer; bridge assegna
    # ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.

    # ExecuteLegacyManualAlias chiama UnsetReceivingContainer; bridge assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.
    UO.SetCatchBag("backpack")
    UO.UnsetCatchBag()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama UnsetReceivingContainer; bridge assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino. Questa non è la rimozione della borsa.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cancella il contenitore di ricezione per Grab.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.UnsetCatchBag()
    UO.Print(UO.Backpack())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-UnsetCatchBag) · [en](API-UO-UnsetCatchBag-en) · [uk](API-UO-UnsetCatchBag-uk) · [de](API-UO-UnsetCatchBag-de) · [fr](API-UO-UnsetCatchBag-fr) · [it](API-UO-UnsetCatchBag-it) · [es](API-UO-UnsetCatchBag-es) · [zh-tw](API-UO-UnsetCatchBag-zh-tw) · [ja](API-UO-UnsetCatchBag-ja) · [ko](API-UO-UnsetCatchBag-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
