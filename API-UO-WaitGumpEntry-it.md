# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica fino a tre campi textentry dell'attuale gump.

## Sintassi esatta

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## Parametri

- `index` — Integer ID elemento o indice zero, come in SetGump. Gli argomenti vengono forniti in coppia: selector, value.
- `index2` — Integer ID elemento o indice zero, come in SetGump. Gli argomenti vengono forniti in coppia: selector, value.
- `index3` — Integer ID elemento o indice zero, come in SetGump. Gli argomenti vengono forniti in coppia: selector, value.
- `state` — Valore del campo tramite ToString. Checkbox include "checked"/"true"/numero diverso da zero; textentry accetta il testo.
- `text` — Valore del campo tramite ToString. Checkbox include "checked"/"true"/numero diverso da zero; textentry accetta il testo.
- `state2` — Valore del campo tramite ToString. Checkbox include "checked"/"true"/numero diverso da zero; textentry accetta il testo.
- `text2` — Valore del campo tramite ToString. Checkbox include "checked"/"true"/numero diverso da zero; textentry accetta il testo.
- `state3` — Valore del campo tramite ToString. Checkbox include "checked"/"true"/numero diverso da zero; textentry accetta il testo.
- `text3` — Valore del campo tramite ToString. Checkbox include "checked"/"true"/numero diverso da zero; textentry accetta il testo.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "textentry", selector, value) per ciascuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.
- Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Se manca un campo, viene visualizzato un errore. La risposta del pulsante non viene inviata.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Modifica fino a tre campi textentry dell'attuale gump.

ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "textentry", selector, value) per ciascuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "textentry", selector, value) per ciascuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.

Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Se manca un campo, viene visualizzato un errore. La risposta del pulsante non viene inviata.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Se manca un campo, viene visualizzato un errore. La risposta del pulsante non viene inviata.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TrySetGumpValueUnsafe`.

Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Se manca un campo, viene visualizzato un errore. La risposta del pulsante non viene inviata.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Modifica fino a tre campi textentry dell'attuale gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica fino a tre campi textentry dell'attuale gump.

    # Modifica fino a tre campi textentry dell'attuale gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica fino a tre campi textentry dell'attuale gump.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Modifica fino a tre campi textentry dell'attuale gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1,
    # "textentry", selector, value). Tutti i moduli registrati sono argomenti 2, 4 o 6.

    # ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "textentry", selector, value) per ciascuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "textentry", selector, value) per ciascuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Modifica fino a tre campi textentry dell'attuale gump.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Quando
    # In assenza di un campo viene visualizzato un errore. La risposta del pulsante non viene inviata.

    # Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Se manca un campo, viene visualizzato un errore. La risposta del pulsante non viene inviata.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il nome Wait non significa attesa: non c'è nessun blocco e nessuna coda per il futuro gump. Se manca un campo, viene visualizzato un errore. La risposta del pulsante non viene inviata.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
