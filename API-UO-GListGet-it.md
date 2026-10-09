# UO.GListGet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge una regola o un contatore temporaneo per nome.

## Sintassi esatta

```text
UO.GListGet(nameValue:Any) -> Any
```

## Parametri

- `nameValue` — Any viene convertito in testo. Maiuscole e minuscole sono equivalenti: bandage e BANDAGE sono una chiave. Preferire un nome non vuoto; anche vuoto è consentito.

## Restituisce

Any: valore registrato con il suo tipo. Una chiave assente dà Integer 0, indistinguibile qui da uno zero memorizzato.

## Comportamento

- La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.
- Un nuovo nome va in fondo. Riscriverlo sostituisce valore e grafia nella stessa posizione. Leggere non elimina nulla. Non svuotare o aggiungere durante un ciclo che richiede indici stabili.
- Operazioni locali, senza pacchetti, ricerca di oggetti o attese. Set/Get cercano linearmente; preferire Dictionary per grandi raccolte. Nessuna eliminazione di una sola chiave in questa famiglia; Clear elimina tutto.

### Funzioni interne: dalla chiamata al risultato

Legge una regola o un contatore temporaneo per nome.

#### 1. GListGet

GListGet: ricerca del nome, poi Value oppure InjectionValue.Zero.

Any: valore registrato con il suo tipo. Una chiave assente dà Integer 0, indistinguibile qui da uno zero memorizzato.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GListGet`.

La lista appartiene a una singola istanza runtime. Esecuzioni distinte hanno liste distinte. Non scrive file e non fa parte dello stato salvato del profilo; un nuovo runtime inizia vuoto. GList è separato da VAR/Dim e UO.SetGlobal.


## Esempi

### GListGet — 1

```vb
# GListGet — 1
#
# Legge una regola o un contatore temporaneo per nome.
#
# Any: valore registrato con il suo tipo. Una chiave assente dà Integer 0, indistinguibile qui
# da uno zero memorizzato.

SUB Main()
    # BANDAGE trova bandage. 0x0E21 è il graphic della benda, non il serial.

    UO.GListClear()
    UO.GListSet("bandage", 0x0E21)
    UO.GListSet("gold", 0x0EED)
    VAR graphic = UO.GListGet("BANDAGE")
    IF graphic = 0x0E21 THEN
        UO.Print("Bandage rule selected")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- BANDAGE trova bandage. 0x0E21 è il graphic della benda, non il serial.

### GListGet — 2

```vb
# GListGet — 2
#
# Legge una regola o un contatore temporaneo per nome.
#
# Any: valore registrato con il suo tipo. Una chiave assente dà Integer 0, indistinguibile qui
# da uno zero memorizzato.

SUB Main()
    # La funzione completa HasEntry scorre i nomi ASCII distinguendo zero salvato e assenza.

    UO.GListClear()
    UO.GListSet("processed", 0)
    IF HasEntry("processed") THEN
        VAR count = UO.GListGet("processed")
        UO.Print("Recorded count: " + CStr(count))
    END IF
    IF NOT HasEntry("missing") THEN
        UO.Print("No entry named missing")
    END IF
END SUB

FUNCTION HasEntry(name)
    VAR i = 0
    WHILE i < UO.GListSize()
        IF UCase(UO.GListPosName(i)) = UCase(name) THEN
            RETURN TRUE
        END IF
        i = i + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- La funzione completa HasEntry scorre i nomi ASCII distinguendo zero salvato e assenza.

### GListGet — 3

```vb
# GListGet — 3
#
# Legge una regola o un contatore temporaneo per nome.
#
# Any: valore registrato con il suo tipo. Una chiave assente dà Integer 0, indistinguibile qui
# da uno zero memorizzato.

SUB Main()
    # delay è in millisecondi. Il controllo 50–5000 consente qui WAIT(350).

    UO.GListClear()
    UO.GListSet("delay", 350)
    VAR delayMs = UO.GListGet("delay")
    IF delayMs >= 50 AND delayMs <= 5000 THEN
        WAIT(delayMs)
    ELSE
        UO.Print("Delay outside the accepted range")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- delay è in millisecondi. Il controllo 50–5000 consente qui WAIT(350).

---

[ru](API-UO-GListGet) · [en](API-UO-GListGet-en) · [uk](API-UO-GListGet-uk) · [de](API-UO-GListGet-de) · [fr](API-UO-GListGet-fr) · [it](API-UO-GListGet-it) · [es](API-UO-GListGet-es) · [zh-tw](API-UO-GListGet-zh-tw) · [ja](API-UO-GListGet-ja) · [ko](API-UO-GListGet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
