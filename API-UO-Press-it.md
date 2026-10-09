# UO.Press

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sintetizza una o più stampe virtual-key.

## Sintassi esatta

```text
UO.Press(key:Integer) -> Unit
UO.Press(key:Integer, count:Integer) -> Unit
UO.Press(key:Integer, count:Integer, delay:Integer) -> Unit
```

## Parametri

- `key` — Integer virtual-key Windows, ridotto a byte. Questa non è una stringa di caratteri, né ID target.
- `count` — Numero opzionale di ripetizioni, predefinito 1. 0/negativo: nessuna pressione o attesa.
- `delay` — Una pausa opzionale di millisecondi dopo ogni pressione, inclusa l'ultima; predefinito 105. Trasmesso da bridge.Wait senza ulteriori restrizioni da parte di questa funzione.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.
- Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Press

Sintetizza una o più stampe virtual-key.

Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Press`.

#### 2. KeyPress

Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.

Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `KeyPress`.

#### 3. KeyPress

Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `KeyPress`.

#### 4. RequireGameInput

Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `RequireGameInput`.

Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Sintetizza una o più stampe virtual-key.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Sintetizza una o più stampe virtual-key.

    # Sintetizza una o più stampe virtual-key.
    UO.Press(0x70)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Sintetizza una o più stampe virtual-key.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Sintetizza una o più stampe virtual-key.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key),
    # bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.

    # Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.
    UO.Press(0x70, 2, 250)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Sintetizza una o più stampe virtual-key.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput lancia
    # errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server no
    # ritorna.

    # Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.
    UO.Press(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

---

[ru](API-UO-Press) · [en](API-UO-Press-en) · [uk](API-UO-Press-uk) · [de](API-UO-Press-de) · [fr](API-UO-Press-fr) · [it](API-UO-Press-it) · [es](API-UO-Press-es) · [zh-tw](API-UO-Press-zh-tw) · [ja](API-UO-Press-ja) · [ko](API-UO-Press-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
