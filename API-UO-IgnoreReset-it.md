# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella l'elenco normale degli serial ignorati.

## Sintassi esatta

```text
UO.IgnoreReset() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti gli serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione generale bridge.
- Non cancella gli AddIgnoreList con nome, elimina gli oggetti o reimposta i risultati FindType.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. IgnoreReset

Cancella l'elenco normale degli serial ignorati.

Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti gli serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione generale bridge.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti gli serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione generale bridge.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `IgnoreReset`.

Non cancella gli AddIgnoreList con nome, elimina gli oggetti o reimposta i risultati FindType.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cancella l'elenco normale degli serial ignorati.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cancella l'elenco normale degli serial ignorati.

    # Cancella l'elenco normale degli serial ignorati.
    UO.IgnoreReset()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella l'elenco normale degli serial ignorati.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cancella l'elenco normale degli serial ignorati.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti gli serial da questo filtro,
    # compresi quelli aggiunti da un'altra ricerca nella sessione generale bridge.

    # Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti gli serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione generale bridge.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.IgnoreReset chiama State.IgnoredSerials.Clear. Rimuove tutti gli serial da questo filtro, compresi quelli aggiunti da un'altra ricerca nella sessione generale bridge.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cancella l'elenco normale degli serial ignorati.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non cancella gli AddIgnoreList con nome, elimina gli oggetti o reimposta i risultati FindType.

    # Non cancella gli AddIgnoreList con nome, elimina gli oggetti o reimposta i risultati FindType.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non cancella gli AddIgnoreList con nome, elimina gli oggetti o reimposta i risultati FindType.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
