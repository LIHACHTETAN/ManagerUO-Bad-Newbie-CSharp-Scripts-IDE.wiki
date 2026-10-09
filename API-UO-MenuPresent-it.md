# UO.MenuPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

MenuPresent chiama direttamente WaitingMenu.

## Sintassi esatta

```text
UO.MenuPresent() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean: 1 - sì server menu, 0 - no.

## Comportamento

- MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hooks registrato.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

MenuPresent chiama direttamente WaitingMenu.

MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hooks registrato.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. MenuPresent

MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hooks registrato.

Integer Boolean: 1 - sì server menu, 0 - no.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MenuPresent`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# MenuPresent chiama direttamente WaitingMenu.
#
# Integer Boolean: 1 - sì server menu, 0 - no.

Sub Main()
    # MenuPresent chiama direttamente WaitingMenu.

    # MenuPresent chiama direttamente WaitingMenu.
    UO.Print(UO.MenuPresent())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- MenuPresent chiama direttamente WaitingMenu.

### Opzione esplicita

```vb
# Opzione esplicita
#
# MenuPresent chiama direttamente WaitingMenu.
#
# Integer Boolean: 1 - sì server menu, 0 - no.

Sub Main()
    # MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o
    # registrato hooks.

    # MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hooks registrato.
    If UO.MenuPresent() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- MenuPresent chiama direttamente WaitingMenu. Non controlla GetGumpsCount, menu contestuali o hooks registrato.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# MenuPresent chiama direttamente WaitingMenu.
#
# Integer Boolean: 1 - sì server menu, 0 - no.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.MenuPresent()
    UO.Wait(500)
    Dim after = UO.MenuPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-MenuPresent) · [en](API-UO-MenuPresent-en) · [uk](API-UO-MenuPresent-uk) · [de](API-UO-MenuPresent-de) · [fr](API-UO-MenuPresent-fr) · [it](API-UO-MenuPresent-it) · [es](API-UO-MenuPresent-es) · [zh-tw](API-UO-MenuPresent-zh-tw) · [ja](API-UO-MenuPresent-ja) · [ko](API-UO-MenuPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
