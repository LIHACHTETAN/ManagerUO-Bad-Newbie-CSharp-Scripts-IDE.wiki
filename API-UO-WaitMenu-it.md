# UO.WaitMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Registra fino a tre menu hooks singoli.

## Sintassi esatta

```text
UO.WaitMenu(MenuCaption:Any, ElementCaption:Any) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String) -> Unit
UO.WaitMenu(prompt1:String, choice1:String, prompt2:String, choice2:String, prompt3:String, choice3:String) -> Unit
UO.WaitMenu(prompt:String, choice:String) -> Unit
```

## Parametri

- `prompt` — Riga del modello di intestazione server menu. Le coppie vengono passate nell'ordine intestazione, elemento.
- `MenuCaption` — Riga del modello di intestazione server menu. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt1` — Riga del modello di intestazione server menu. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt2` — Riga del modello di intestazione server menu. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt3` — Riga del modello di intestazione server menu. Le coppie vengono passate nell'ordine intestazione, elemento.
- `choice` — La riga di selezione dell'elemento per l'intestazione corrispondente. Non i pulsanti ID del normale gump.
- `ElementCaption` — La riga di selezione dell'elemento per l'intestazione corrispondente. Non i pulsanti ID del normale gump.
- `choice1` — La riga di selezione dell'elemento per l'intestazione corrispondente. Non i pulsanti ID del normale gump.
- `choice2` — La riga di selezione dell'elemento per l'intestazione corrispondente. Non i pulsanti ID del normale gump.
- `choice3` — La riga di selezione dell'elemento per l'intestazione corrispondente. Non i pulsanti ID del normale gump.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Ogni coppia viene trasmessa _manager.AddMenuHook(prompt, choice, false). I moduli registrati sono argomenti 2/4/6. false indica hook usa e getta; AutoMenu/VendorMenu a due argomenti utilizza la costante hook.
- Non blocca lo script finché non viene visualizzato il menu. Hook viene speso dal gestore con un menu adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per avere un menu, utilizzare WaitingMenu, per hooks - MenuHookPresent.
- Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitMenu

Registra fino a tre menu hooks singoli.

Ogni coppia viene trasmessa _manager.AddMenuHook(prompt, choice, false). I moduli registrati sono argomenti 2/4/6. false indica hook usa e getta; AutoMenu/VendorMenu a due argomenti utilizza la costante hook.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitMenu`.

#### 2. WaitMenu

Ogni coppia viene trasmessa _manager.AddMenuHook(prompt, choice, false). I moduli registrati sono argomenti 2/4/6. false indica hook usa e getta; AutoMenu/VendorMenu a due argomenti utilizza la costante hook.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitMenu`.

#### 3. ProcessMenuHooks

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `ProcessMenuHooks`.

#### 4. TrySelectYokoItem

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `TrySelectYokoItem`.

#### 5. Select

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Nelle forme menu/choice, il manager sceglie il primo menu il cui titolo contiene prompt senza distinzione di maiuscole; SessionMenu sceglie il primo elemento il cui nome contiene choice allo stesso modo. Testo vuoto corrisponde a tutto; testo numerico è una parte del nome, non un indice. La selezione riuscita invia la risposta e chiude il menu locale. Il hook singolo si rimuove solo dopo il successo; quello persistente resta.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; funzione `Select`.

Non blocca lo script finché non viene visualizzato il menu. Hook viene speso dal gestore con un menu adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per avere un menu, utilizzare WaitingMenu, per hooks - MenuHookPresent.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Registra fino a tre menu hooks singoli.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Registra fino a tre menu hooks singoli.

    # Registra fino a tre menu hooks singoli.
    UO.WaitMenu("Craft", "Tools")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Registra fino a tre menu hooks singoli.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Registra fino a tre menu hooks singoli.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Ogni coppia viene trasmessa _manager.AddMenuHook(prompt, choice, false). Moduli registrati -
    # Argomenti 2/4/6. false denota hook una tantum; AutoMenu/VendorMenu a due argomenti
    # utilizzare la costante hook.

    # Ogni coppia viene trasmessa _manager.AddMenuHook(prompt, choice, false). I moduli registrati sono argomenti 2/4/6. false indica hook usa e getta; AutoMenu/VendorMenu a due argomenti utilizza la costante hook.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ogni coppia viene trasmessa _manager.AddMenuHook(prompt, choice, false). I moduli registrati sono argomenti 2/4/6. false indica hook usa e getta; AutoMenu/VendorMenu a due argomenti utilizza la costante hook.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Registra fino a tre menu hooks singoli.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non blocca lo script finché non viene visualizzato il menu. Hook viene speso dal gestore con un menu adatto;
    # il risultato dell'esecuzione da parte del server non viene restituito. Per avere un menu, utilizzare WaitingMenu, for
    # hooks — MenuHookPresent.

    # Non blocca lo script finché non viene visualizzato il menu. Hook viene speso dal gestore con un menu adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per avere un menu, utilizzare WaitingMenu, per hooks - MenuHookPresent.
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non blocca lo script finché non viene visualizzato il menu. Hook viene speso dal gestore con un menu adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per avere un menu, utilizzare WaitingMenu, per hooks - MenuHookPresent.

---

[ru](API-UO-WaitMenu) · [en](API-UO-WaitMenu-en) · [uk](API-UO-WaitMenu-uk) · [de](API-UO-WaitMenu-de) · [fr](API-UO-WaitMenu-fr) · [it](API-UO-WaitMenu-it) · [es](API-UO-WaitMenu-es) · [zh-tw](API-UO-WaitMenu-zh-tw) · [ja](API-UO-WaitMenu-ja) · [ko](API-UO-WaitMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
