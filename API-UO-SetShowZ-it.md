# UO.SetShowZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cambia la bandiera locale showZ runtime.

## Sintassi esatta

```text
UO.SetShowZ(stateValue:Any) -> Unit
```

## Parametri

- `stateValue` — 0 si spegne; qualsiasi numero intero diverso da zero include.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Assegna a showZ il valore di 0 o 1 dopo NumberConversions.ToInt. Questa funzione stessa non modifica le coordinate e non invia il pacchetto.
- Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetShowZ

Cambia la bandiera locale showZ runtime.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetShowZ`.

Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cambia la bandiera locale showZ runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cambia la bandiera locale showZ runtime.

    # Cambia la bandiera locale showZ runtime.
    UO.SetShowZ(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cambia la bandiera locale showZ runtime.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cambia la bandiera locale showZ runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Assegna a showZ il valore di 0 o 1 dopo NumberConversions.ToInt. Questa funzione in sé non lo è
    # cambia coordinate e non invia il pacchetto.

    # Assegna a showZ il valore di 0 o 1 dopo NumberConversions.ToInt. Questa funzione stessa non modifica le coordinate e non invia il pacchetto.
    UO.SetShowZ(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Assegna a showZ il valore di 0 o 1 dopo NumberConversions.ToInt. Questa funzione stessa non modifica le coordinate e non invia il pacchetto.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cambia la bandiera locale showZ runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private
    # mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.

    # Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.
    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    # value viene trasmesso senza ricerca di oggetti nascosti
    UO.SetShowZ(value)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questa è la memoria compatibility dell'attuale runtime. Non sono presenti consumatori nel progetto private mulPath/showZ; la modifica non ripristina lo assets né modifica la visualizzazione dell'altitudine.

---

[ru](API-UO-SetShowZ) · [en](API-UO-SetShowZ-en) · [uk](API-UO-SetShowZ-uk) · [de](API-UO-SetShowZ-de) · [fr](API-UO-SetShowZ-fr) · [it](API-UO-SetShowZ-it) · [es](API-UO-SetShowZ-es) · [zh-tw](API-UO-SetShowZ-zh-tw) · [ja](API-UO-SetShowZ-ja) · [ko](API-UO-SetShowZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
