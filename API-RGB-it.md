# RGB

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Racchiude tre componenti di colore in un intero TColor compatibile.

## Sintassi esatta

```text
RGB(red:Integer, green:Integer, blue:Integer) -> Integer
```

## Parametri

- `red` — Componente rosso 0..255; uscire dal raggio d'azione è limitato.
- `green` — Componente verde 0..255; uscire dal raggio d'azione è limitato.
- `blue` — Componente blu 0..255; uscire dal raggio d'azione è limitato.

## Restituisce

Integer — red | green<<8 | blue<<16, ovvero 0x00BBGGRR. Questo non è un indice di tavolozza UO hue; non passarlo al posto di hue ai comandi che sono in attesa di una tavolozza.

## Comportamento

- Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso.
- Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. BasicRgb

Racchiude tre componenti di colore in un intero TColor compatibile. Funziona localmente e non accede al server di gioco. La stringa originale non cambia: il risultato deve essere salvato o trasmesso. Le posizioni e le lunghezze delle linee vengono conteggiate in unità di UTF-16. Un simbolo esterno a BMP, come emoji, occupa due unità. Questo non è il numero di byte UTF-8.

```csharp
private static int BasicRgb(int red, int green, int blue)
            => Math.Max(0, Math.Min(255, red))
                | (Math.Max(0, Math.Min(255, green)) << 8)
                | (Math.Max(0, Math.Min(255, blue)) << 16);
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `BasicRgb`.

Risultato del comando esterno: Integer - red | green<<8 | blue<<16, ovvero 0x00BBGGRR. Questo non è un indice di tavolozza UO hue; non passarlo al posto di hue ai comandi che sono in attesa di una tavolozza.


## Esempi

### Figura del cartellino rosso

```vb
# Figura del cartellino rosso
#
# Racchiude tre componenti di colore in un intero TColor compatibile.
#
# Integer — red | green<<8 | blue<<16, ovvero 0x00BBGGRR. Questo non è un indice di tavolozza UO
# hue; non passarlo al posto di hue ai comandi che sono in attesa di una tavolozza.

SUB Main()
    # red=255, green=0, blue=0. Il rosso è memorizzato nel byte basso.
    # Risultato atteso: 255. result memorizza il risultato dell'espressione; Print lo mostra solo.

    # red=255, green=0, blue=0. Il rosso è memorizzato nel byte basso.
    VAR result = RGB(255,0,0)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- red=255, green=0, blue=0. Il rosso è memorizzato nel byte basso.
- Risultato atteso: 255. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Blu in hex

```vb
# Blu in hex
#
# Racchiude tre componenti di colore in un intero TColor compatibile.
#
# Integer — red | green<<8 | blue<<16, ovvero 0x00BBGGRR. Questo non è un indice di tavolozza UO
# hue; non passarlo al posto di hue ai comandi che sono in attesa di una tavolozza.

SUB Main()
    # Il blu è nel più alto dei tre byte di colore.
    # Risultato previsto: stringa FF0000. result memorizza il risultato dell'espressione; Print lo
    # mostra solo.

    # Il blu è nel più alto dei tre byte di colore.
    VAR result = Hex(RGB(0,0,255))
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il blu è nel più alto dei tre byte di colore.
- Risultato previsto: stringa FF0000. result memorizza il risultato dell'espressione; Print lo mostra solo.

### Limita i componenti non validi

```vb
# Limita i componenti non validi
#
# Racchiude tre componenti di colore in un intero TColor compatibile.
#
# Integer — red | green<<8 | blue<<16, ovvero 0x00BBGGRR. Questo non è un indice di tavolozza UO
# hue; non passarlo al posto di hue ai comandi che sono in attesa di una tavolozza.

SUB Main()
    # Il rosso è limitato a 255, il verde a 0, il blu rimane 0.
    # Risultato atteso: 255. result memorizza il risultato dell'espressione; Print lo mostra solo.

    # Il rosso è limitato a 255, il verde a 0, il blu rimane 0.
    VAR result = RGB(300,-10,0)
    UO.Print(CStr(result))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il rosso è limitato a 255, il verde a 0, il blu rimane 0.
- Risultato atteso: 255. result memorizza il risultato dell'espressione; Print lo mostra solo.

---

[ru](API-RGB) · [en](API-RGB-en) · [uk](API-RGB-uk) · [de](API-RGB-de) · [fr](API-RGB-fr) · [it](API-RGB-it) · [es](API-RGB-es) · [zh-tw](API-RGB-zh-tw) · [ja](API-RGB-ja) · [ko](API-RGB-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
