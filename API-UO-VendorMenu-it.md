# UO.VendorMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Utilizza un venditore o registra uno menu hook permanente.

## Sintassi esatta

```text
UO.VendorMenu(menu:Any, choice:Any) -> Unit
UO.VendorMenu(vendor:Any) -> Unit
```

## Parametri

- `vendor` — Modulo con un argomento: serial/alias dell'oggetto venditore.
- `menu` — Un modulo con due argomenti: un titolo e un elemento menu, entrambi come testo. Questa è un'operazione diversa; il primo argomento non è serial.
- `choice` — Un modulo con due argomenti: un titolo e un elemento menu, entrambi come testo. Questa è un'operazione diversa; il primo argomento non è serial.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true significa hook iterabile.
- Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; hook registrato è valido per i seguenti menu applicabili fino all'annullamento.
- Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Utilizza un venditore o registra uno menu hook permanente.

Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true significa hook iterabile.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true significa hook iterabile.

Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; hook registrato è valido per i seguenti menu applicabili fino all'annullamento.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `AddMenuHook`.

#### 3. UseObject

Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; hook registrato è valido per i seguenti menu applicabili fino all'annullamento.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

#### 4. ProcessMenuHooks

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `ProcessMenuHooks`.

#### 5. TrySelectYokoItem

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `TrySelectYokoItem`.

#### 6. Select

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `Select`.

Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; hook registrato è valido per i seguenti menu applicabili fino all'annullamento.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Utilizza un venditore o registra uno menu hook permanente.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Utilizza un venditore o registra uno menu hook permanente.

    # Utilizza un venditore o registra uno menu hook permanente.
    If UO.Exists("lasttarget") Then
        UO.VendorMenu("lasttarget")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Utilizza un venditore o registra uno menu hook permanente.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Utilizza un venditore o registra uno menu hook permanente.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Un argomento chiama bridge.UseObject. Due argomenti chiamano
    # bridge.AddMenuHook(menu,choice,true), dove true significa hook ripetibile.

    # Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true significa hook iterabile.
    UO.VendorMenu("Vendor", "Buy")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un argomento chiama bridge.UseObject. I due argomenti chiamano bridge.AddMenuHook(menu,choice,true), dove true significa hook iterabile.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Utilizza un venditore o registra uno menu hook permanente.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server;
    # hook registrato è valido per i seguenti menu applicabili fino all'annullamento.

    # Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; hook registrato è valido per i seguenti menu applicabili fino all'annullamento.
    UO.VendorMenu("Vendor", "Buy")
    UO.Print(UO.MenuHookPresent())
    UO.CancelMenu()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non acquista né vende automaticamente. L'apertura e la selezione dei menu è determinata dal server; hook registrato è valido per i seguenti menu applicabili fino all'annullamento.

---

[ru](API-UO-VendorMenu) · [en](API-UO-VendorMenu-en) · [uk](API-UO-VendorMenu-uk) · [de](API-UO-VendorMenu-de) · [fr](API-UO-VendorMenu-fr) · [it](API-UO-VendorMenu-it) · [es](API-UO-VendorMenu-es) · [zh-tw](API-UO-VendorMenu-zh-tw) · [ja](API-UO-VendorMenu-ja) · [ko](API-UO-VendorMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
