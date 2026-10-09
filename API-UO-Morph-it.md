# UO.Morph

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica localmente graphic del carattere corrente.

## Sintassi esatta

```text
UO.Morph(type:Integer) -> Unit
UO.Morph(type:String) -> Unit
```

## Parametri

- `type` — Integer body graphic oppure la stringa type risolta da ResolveType. 0 ripristina graphic salvato durante il primo Morph; un numero diverso da zero viene ridotto a ushort.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge.Morph senza Player non cambia nulla. La prima chiamata memorizza _originalGraphic, quindi assegna Player.Graphic. Runtime aggiorna ticksAnim=Timer anche se manca Player.
- Si tratta di un aspetto locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono convertiti in bit 16.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Morph

Modifica localmente graphic del carattere corrente.

Bridge.Morph senza Player non cambia nulla. La prima chiamata memorizza _originalGraphic, quindi assegna Player.Graphic. Runtime aggiorna ticksAnim=Timer anche se manca Player.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Morph`.

#### 2. Morph

Bridge.Morph senza Player non cambia nulla. La prima chiamata memorizza _originalGraphic, quindi assegna Player.Graphic. Runtime aggiorna ticksAnim=Timer anche se manca Player.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Morph`.

Si tratta di un aspetto locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono convertiti in bit 16.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Modifica localmente graphic del carattere corrente.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica localmente graphic del carattere corrente.

    # Modifica localmente graphic del carattere corrente.
    UO.Morph("0x0190")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica localmente graphic del carattere corrente.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Modifica localmente graphic del carattere corrente.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge.Morph senza Player non cambia nulla. Quando viene chiamato per la prima volta, salva _originalGraphic, quindi
    # assegna Player.Graphic. Runtime aggiorna ticksAnim=Timer anche se manca Player.

    # Bridge.Morph senza Player non cambia nulla. La prima chiamata memorizza _originalGraphic, quindi assegna Player.Graphic. Runtime aggiorna ticksAnim=Timer anche se manca Player.
    UO.Morph(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge.Morph senza Player non cambia nulla. La prima chiamata memorizza _originalGraphic, quindi assegna Player.Graphic. Runtime aggiorna ticksAnim=Timer anche se manca Player.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Modifica localmente graphic del carattere corrente.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Si tratta di un aspetto locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili.
    # I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono convertiti in bit 16.

    # Si tratta di un aspetto locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono convertiti in bit 16.
    UO.Morph("0x0190")
    UO.Wait(500)
    UO.Morph(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Si tratta di un aspetto locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono convertiti in bit 16.

---

[ru](API-UO-Morph) · [en](API-UO-Morph-en) · [uk](API-UO-Morph-uk) · [de](API-UO-Morph-de) · [fr](API-UO-Morph-fr) · [it](API-UO-Morph-it) · [es](API-UO-Morph-es) · [zh-tw](API-UO-Morph-zh-tw) · [ja](API-UO-Morph-ja) · [ko](API-UO-Morph-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
