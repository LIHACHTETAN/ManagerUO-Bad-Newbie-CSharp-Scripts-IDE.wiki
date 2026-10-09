# UO.MakeFakeItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Crea o modifica solo un elemento client locale.

## Sintassi esatta

```text
UO.MakeFakeItem(type:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any) -> Unit
UO.MakeFakeItem(type:Any, serial:Any, count:Any, color:Any, x:Any, y:Any) -> Unit
```

## Parametri

- `type` — Obbligatorio graphic 1..65535; type senza nome tramite ResolveType: questo ramo legacy utilizza Arg/Integer.
- `serial` — Articolo opzionale serial. 0 (predefinito) assegna uno ID libero dall'intervallo locale intorno a 0x7FFEFFFF; uno item serial esplicito può corrispondere a un articolo già caricato e modificarne il modello locale.
- `count` — Quantità opzionale, predefinita 1. Il non positivo diventa 1; massimo 65535.
- `color` — hue opzionale, 0 predefinito; limitato a 0..65535.
- `x` — Coordinate mondiali opzionali, predefinite self; quelli negativi usano self, quindi si limitano a 0..65535. Z è sempre l'attuale Player.Z.
- `y` — Coordinate mondiali opzionali, predefinite self; quelli negativi usano self, quindi si limitano a 0..65535. Z è sempre l'attuale Player.Z.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- CreateFakeItem richiede Player e graphic/item serial validi. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.
- Il comando Legacy scarta lo serial restituito. Quando 0 visualizza un messaggio di errore. Il server non crea l'oggetto: l'azione non fornisce un oggetto reale, un bottino o diritti di trasferimento. Ad esempio, lasciare serial=0.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Crea o modifica solo un elemento client locale.

CreateFakeItem richiede Player e graphic/item serial validi. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. CreateFakeItem

CreateFakeItem richiede Player e graphic/item serial validi. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `CreateFakeItem`.

Il comando Legacy scarta lo serial restituito. Quando 0 visualizza un messaggio di errore. Il server non crea l'oggetto: l'azione non fornisce un oggetto reale, un bottino o diritti di trasferimento. Ad esempio, lasciare serial=0.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Crea o modifica solo un elemento client locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Crea o modifica solo un elemento client locale.

    # Crea o modifica solo un elemento client locale.
    UO.MakeFakeItem(0x0E21)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Crea o modifica solo un elemento client locale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Crea o modifica solo un elemento client locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # CreateFakeItem richiede Player e graphic/item serial validi. GetOrCreateItem ritorna
    # modello locale; se è in un contenitore, elimina la connessione. Assegna ground container 0xFFFFFFFF,
    # graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e
    # IsMulti=false.

    # CreateFakeItem richiede Player e graphic/item serial validi. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.
    UO.MakeFakeItem(0x0E21, 0, 5, 0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- CreateFakeItem richiede Player e graphic/item serial validi. GetOrCreateItem restituisce il modello locale; se è in un contenitore, elimina la connessione. Assegna ground container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true, IsDamageable=false e IsMulti=false.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Crea o modifica solo un elemento client locale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il comando Legacy scarta lo serial restituito. Quando 0 visualizza un messaggio di errore. Server
    # l'oggetto non crea: l'azione non fornisce un oggetto reale, un bottino o diritti di trasporto. Per
    # Ad esempio, lasciare serial=0.

    # Il comando Legacy scarta lo serial restituito. Quando 0 visualizza un messaggio di errore. Il server non crea l'oggetto: l'azione non fornisce un oggetto reale, un bottino o diritti di trasferimento. Ad esempio, lasciare serial=0.
    UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il comando Legacy scarta lo serial restituito. Quando 0 visualizza un messaggio di errore. Il server non crea l'oggetto: l'azione non fornisce un oggetto reale, un bottino o diritti di trasferimento. Ad esempio, lasciare serial=0.

---

[ru](API-UO-MakeFakeItem) · [en](API-UO-MakeFakeItem-en) · [uk](API-UO-MakeFakeItem-uk) · [de](API-UO-MakeFakeItem-de) · [fr](API-UO-MakeFakeItem-fr) · [it](API-UO-MakeFakeItem-it) · [es](API-UO-MakeFakeItem-es) · [zh-tw](API-UO-MakeFakeItem-zh-tw) · [ja](API-UO-MakeFakeItem-ja) · [ko](API-UO-MakeFakeItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
