# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove il nome dell'oggetto memorizzato dalla tabella runtime.

## Sintassi esatta

```text
UO.DeleteObject(name:String) -> Unit
```

## Parametri

- `name` — Nome String nella tabella Objects; Viene eliminata solo questa voce.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Quando viene trovato un nome, cancella la voce e stampa una conferma; se manca il nome stampa il messaggio not found. L'oggetto server e il relativo contenuto non vengono eliminati.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. DeleteObject

Rimuove il nome dell'oggetto memorizzato dalla tabella runtime. In questa fase vengono chiamati `TryGet`, `Remove`. Quando viene trovato un nome, cancella la voce e stampa una conferma; se manca il nome stampa il messaggio not found. L'oggetto server e il relativo contenuto non vengono eliminati.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `DeleteObject`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Elimina il nome creato

```vb
# Elimina il nome creato
#
# Rimuove il nome dell'oggetto memorizzato dalla tabella runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Viene rimossa solo la connessione tra temporary e serial del carattere.

    # Viene rimossa solo la connessione tra temporary e serial del carattere.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene rimossa solo la connessione tra temporary e serial del carattere.

### Nome mancante

```vb
# Nome mancante
#
# Rimuove il nome dell'oggetto memorizzato dalla tabella runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Un nome mancante provoca un messaggio diagnostico.

    # Un nome mancante provoca un messaggio diagnostico.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un nome mancante provoca un messaggio diagnostico.

### Memorizza il nome nella variabile

```vb
# Memorizza il nome nella variabile
#
# Rimuove il nome dell'oggetto memorizzato dalla tabella runtime.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La variabile String specifica la voce esatta da eliminare.

    # La variabile String specifica la voce esatta da eliminare.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La variabile String specifica la voce esatta da eliminare.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
