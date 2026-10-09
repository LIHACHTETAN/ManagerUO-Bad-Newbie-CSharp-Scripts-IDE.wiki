# UO.KeyPress

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sintetizza una o più stampe virtual-key.

## Sintassi esatta

```text
UO.KeyPress(key:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer) -> Unit
UO.KeyPress(key:Integer, count:Integer, delay:Integer) -> Unit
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

#### 1. KeyPress

Sintetizza una o più stampe virtual-key.

Press inoltra tutti i moduli a KeyPress. KeyPress esegue il ciclo count>0: bridge.KeyPress(key), bridge.Wait(delay), count--. Bridge invia user32 keybd_event giù/su.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `KeyPress`.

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
    UO.KeyPress(0x70)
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
    UO.KeyPress(0x70, 2, 250)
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
    UO.KeyPress(0x70, 0)
    UO.Print("Zero count sends no key")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la grafica aperta ClassicUO con focus sull'input; altrimenti RequireGameInput genera un errore. Il clic elabora l'interfaccia/macro corrente, il risultato del comando del server non viene restituito.

---

[ru](API-UO-KeyPress) · [en](API-UO-KeyPress-en) · [uk](API-UO-KeyPress-uk) · [de](API-UO-KeyPress-de) · [fr](API-UO-KeyPress-fr) · [it](API-UO-KeyPress-it) · [es](API-UO-KeyPress-es) · [zh-tw](API-UO-KeyPress-zh-tw) · [ja](API-UO-KeyPress-ja) · [ko](API-UO-KeyPress-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
