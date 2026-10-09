# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Elimina il record dell'utente static tramite ID.

## Sintassi esatta

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Parametri

- `ID` — Integer ID, restituito AddUserStatic; non graphic/type.

## Restituisce

Integer Boolean: 1 - la voce è stata cancellata, 0 - ID mancante.

## Comportamento

- Primo state.UserStatics.Remove; solo se la cancellazione va a buon fine viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.
- La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e altri ID non cambiano.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Elimina il record dell'utente static tramite ID.

Primo state.UserStatics.Remove; solo se la cancellazione va a buon fine viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

Primo state.UserStatics.Remove; solo se la cancellazione va a buon fine viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.

Integer Boolean: 1 - la voce è stata cancellata, 0 - ID mancante.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RemoveUserStatic`.

La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e altri ID non cambiano.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Elimina il record dell'utente static tramite ID.
#
# Integer Boolean: 1 - la voce è stata cancellata, 0 - ID mancante.

Sub Main()
    # Elimina il record dell'utente static tramite ID.

    # Elimina il record dell'utente static tramite ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Elimina il record dell'utente static tramite ID.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Elimina il record dell'utente static tramite ID.
#
# Integer Boolean: 1 - la voce è stata cancellata, 0 - ID mancante.

Sub Main()
    # Primo state.UserStatics.Remove; viene chiamato solo quando l'eliminazione ha esito positivo
    # bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.

    # Primo state.UserStatics.Remove; solo se la cancellazione va a buon fine viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Primo state.UserStatics.Remove; solo se la cancellazione va a buon fine viene chiamato bridge.RemoveUserStatic(id). La cancellazione non si applica ai file di mappa statici standard.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Elimina il record dell'utente static tramite ID.
#
# Integer Boolean: 1 - la voce è stata cancellata, 0 - ID mancante.

Sub Main()
    # La geometria personalizzata locale viene rimossa dallo stato corrente. Elementi del server e
    # gli altri ID non cambiano.

    # La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e altri ID non cambiano.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La geometria personalizzata locale viene rimossa dallo stato corrente. Gli elementi del server e altri ID non cambiano.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
