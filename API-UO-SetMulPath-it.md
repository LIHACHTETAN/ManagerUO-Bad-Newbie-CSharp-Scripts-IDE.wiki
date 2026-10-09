# UO.SetMulPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Salva la stringa del percorso mulPath in runtime.

## Sintassi esatta

```text
UO.SetMulPath(pathValue:Any) -> Unit
```

## Parametri

- `pathValue` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Assegna mulPath = ToString o una stringa vuota. Il file non si apre, i dati della mappa non vengono ricaricati e la disponibilità del percorso non viene verificata da questa funzione.
- Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetMulPath

Salva la stringa del percorso mulPath in runtime.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetMulPath`.

Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Salva la stringa del percorso mulPath in runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Salva la stringa del percorso mulPath in runtime.

    # Salva la stringa del percorso mulPath in runtime.
    UO.SetMulPath("C:\Ultima Online")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva la stringa del percorso mulPath in runtime.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Salva la stringa del percorso mulPath in runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Assegna mulPath = ToString o una stringa vuota. Il file non si apre, i dati della carta no
    # vengono riavviati e la disponibilità del percorso non viene verificata da questa funzione.

    # Assegna mulPath = ToString o una stringa vuota. Il file non si apre, i dati della mappa non vengono ricaricati e la disponibilità del percorso non viene verificata da questa funzione.
    UO.SetMulPath("")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Assegna mulPath = ToString o una stringa vuota. Il file non si apre, i dati della mappa non vengono ricaricati e la disponibilità del percorso non viene verificata da questa funzione.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Salva la stringa del percorso mulPath in runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private
    # mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.

    # Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.
    ApplyValue("C:\Ultima Online")
End Sub

Sub ApplyValue(value)
    # value viene trasmesso senza ricerca di oggetti nascosti
    UO.SetMulPath(value)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.

---

[ru](API-UO-SetMulPath) · [en](API-UO-SetMulPath-en) · [uk](API-UO-SetMulPath-uk) · [de](API-UO-SetMulPath-de) · [fr](API-UO-SetMulPath-fr) · [it](API-UO-SetMulPath-it) · [es](API-UO-SetMulPath-es) · [zh-tw](API-UO-SetMulPath-zh-tw) · [ja](API-UO-SetMulPath-ja) · [ko](API-UO-SetMulPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
