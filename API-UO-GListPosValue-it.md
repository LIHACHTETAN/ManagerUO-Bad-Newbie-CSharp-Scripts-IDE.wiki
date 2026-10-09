# UO.GListPosValue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge un valore dalla posizione, ad esempio un graphic registrato.

## Sintassi esatta

```text
UO.GListPosValue(index:Integer) -> Any
```

## Parametri

- `index` — Integer da 0 a GListSize()-1; non serial, graphic o quantità della pila.

## Restituisce

Any: valore tipizzato; indice non valido dà Integer 0. Anche zero può essere valido.

## Comportamento

- La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.
- Un nuovo nome va in fondo. Riscriverlo sostituisce valore e grafia nella stessa posizione. Leggere non elimina nulla. Non svuotare o aggiungere durante un ciclo che richiede indici stabili.
- Operazioni locali, senza pacchetti, ricerca di oggetti o attese. Set/Get cercano linearmente; preferire Dictionary per grandi raccolte. Nessuna eliminazione di una sola chiave in questa famiglia; Clear elimina tutto.

### Funzioni interne: dalla chiamata al risultato

Legge un valore dalla posizione, ad esempio un graphic registrato.

#### 1. GListPosValue

GListPosValue controlla gli stessi limiti: Value, altrimenti InjectionValue.Zero.

Any: valore tipizzato; indice non valido dà Integer 0. Anche zero può essere valido.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GListPosValue`.

La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.


## Esempi

### GListPosValue — 1

```vb
# GListPosValue — 1
#
# Legge un valore dalla posizione, ad esempio un graphic registrato.
#
# Any: valore tipizzato; indice non valido dà Integer 0. Anche zero può essere valido.

SUB Main()
    # L’indice 1 sceglie gold, la seconda regola; controllare prima i limiti.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR index = 1
    IF index >= 0 AND index < UO.GListSize() THEN
        VAR graphic = UO.GListPosValue(index)
        UO.Print("Second rule graphic: " + CStr(graphic))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L’indice 1 sceglie gold, la seconda regola; controllare prima i limiti.

### GListPosValue — 2

```vb
# GListPosValue — 2
#
# Legge un valore dalla posizione, ad esempio un graphic registrato.
#
# Any: valore tipizzato; indice non valido dà Integer 0. Anche zero può essere valido.

SUB Main()
    # Il ciclo cerca nelle regole, non nel mondo; non invia richieste di gioco.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR total = UO.GListSize()
    VAR i = 0
    WHILE i < total
        VAR graphic = UO.GListPosValue(i)
        IF graphic = 0x0E21 THEN
            UO.Print("Bandage rule at index " + CStr(i))
        END IF
        i = i + 1
    WEND
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il ciclo cerca nelle regole, non nel mondo; non invia richieste di gioco.

### GListPosValue — 3

```vb
# GListPosValue — 3
#
# Legge un valore dalla posizione, ad esempio un graphic registrato.
#
# Any: valore tipizzato; indice non valido dà Integer 0. Anche zero può essere valido.

SUB Main()
    # L’indice 0 esiste: zero è un contatore valido, non prova di assenza.

    UO.GListClear()
    UO.GListSet("processed", 0)
    VAR index = 0
    IF index < UO.GListSize() THEN
        VAR count = UO.GListPosValue(index)
        UO.Print("Valid zero count: " + CStr(count))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- L’indice 0 esiste: zero è un contatore valido, non prova di assenza.

---

[ru](API-UO-GListPosValue) · [en](API-UO-GListPosValue-en) · [uk](API-UO-GListPosValue-uk) · [de](API-UO-GListPosValue-de) · [fr](API-UO-GListPosValue-fr) · [it](API-UO-GListPosValue-it) · [es](API-UO-GListPosValue-es) · [zh-tw](API-UO-GListPosValue-zh-tw) · [ja](API-UO-GListPosValue-ja) · [ko](API-UO-GListPosValue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
