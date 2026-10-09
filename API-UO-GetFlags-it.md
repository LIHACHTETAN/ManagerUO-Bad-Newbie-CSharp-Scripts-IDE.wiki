# UO.GetFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la maschera di bit Entity.Flags da un oggetto noto locale.

## Sintassi esatta

```text
UO.GetFlags(id:Any) -> Integer
```

## Parametri

- `id` — Oggetto Serial o nome supportato self/backpack/lasttarget/oggetto salvato; stringhe numeriche e stringhe 0x sono consentite da runtime.

## Restituisce

Integer - Entity.Flags originale. Entity sconosciuto/mancante restituisce 0; è una maschera, non un risultato logico.

## Comportamento

- GetObject risolve il collegamento, quindi bridge.World.Get legge Entity.Flags nel flusso del gioco. Un valore nullo potrebbe significare un oggetto senza flag o senza modello; Exists separa questi casi. Il comando non richiede un aggiornamento dello stato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetFlags

Legge la maschera di bit Entity.Flags da un oggetto noto locale. In questa fase vengono chiamati `GetFlags`. GetObject risolve il collegamento, quindi bridge.World.Get legge Entity.Flags nel flusso del gioco. Un valore nullo potrebbe significare un oggetto senza flag o senza modello; Exists separa questi casi. Il comando non richiede un aggiornamento dello stato.

```csharp
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetFlags`.

#### 2. GetFlags

Il metodo `GetFlags` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `Get`.

```csharp
public int GetFlags(int id) => Invoke(() => _world.Get((uint)id) is Entity entity ? (int)entity.Flags : 0);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetFlags`.

Risultato del comando esterno: Integer - Entity.Flags originale. Entity sconosciuto/mancante restituisce 0; è una maschera, non un risultato logico.


## Esempi

### Ti segnala

```vb
# Ti segnala
#
# Legge la maschera di bit Entity.Flags da un oggetto noto locale.
#
# Integer - Entity.Flags originale. Entity sconosciuto/mancante restituisce 0; è una maschera,
# non un risultato logico.

SUB Main()
    # Viene visualizzata la maschera del carattere corrente.

    # Viene visualizzata la maschera del carattere corrente.
    VAR flags = UO.GetFlags('self')
    UO.Print(STR(flags))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene visualizzata la maschera del carattere corrente.

### Flag di target conosciuti

```vb
# Flag di target conosciuti
#
# Legge la maschera di bit Entity.Flags da un oggetto noto locale.
#
# Integer - Entity.Flags originale. Entity sconosciuto/mancante restituisce 0; è una maschera,
# non un risultato logico.

SUB Main()
    # Il controllo Exists distingue il modello mancante.

    # Il controllo Exists distingue il modello mancante.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        VAR flags = UO.GetFlags(id)
        UO.Print(STR(flags))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il controllo Exists distingue il modello mancante.

### serial mancante

```vb
# serial mancante
#
# Legge la maschera di bit Entity.Flags da un oggetto noto locale.
#
# Integer - Entity.Flags originale. Entity sconosciuto/mancante restituisce 0; è una maschera,
# non un risultato logico.

SUB Main()
    # Un serial nullo di solito non corrisponde a Entity e restituisce 0.

    # Un serial nullo di solito non corrisponde a Entity e restituisce 0.
    VAR flags = UO.GetFlags(0)
    UO.Print(STR(flags))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un serial nullo di solito non corrisponde a Entity e restituisce 0.

---

[ru](API-UO-GetFlags) · [en](API-UO-GetFlags-en) · [uk](API-UO-GetFlags-uk) · [de](API-UO-GetFlags-de) · [fr](API-UO-GetFlags-fr) · [it](API-UO-GetFlags-it) · [es](API-UO-GetFlags-es) · [zh-tw](API-UO-GetFlags-zh-tw) · [ja](API-UO-GetFlags-ja) · [ko](API-UO-GetFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
