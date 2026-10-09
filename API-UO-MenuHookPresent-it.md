# UO.MenuHookPresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge la presenza della targa menu hooks.

## Sintassi esatta

```text
UO.MenuHookPresent() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks n. Il menu stesso potrebbe ancora mancare.

## Comportamento

- Legge la presenza della targa menu hooks. Non attende un menu, non verifica la presenza del server gump e non consuma hook.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Legge la presenza della targa menu hooks.

Legge la presenza della targa menu hooks. Non attende un menu, non verifica la presenza del server gump e non consuma hook.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. MenuHookPresent

Legge la presenza della targa menu hooks. Non attende un menu, non verifica la presenza del server gump e non consuma hook.

Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks n. Il menu stesso potrebbe ancora mancare.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `MenuHookPresent`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge la presenza della targa menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks n. Il menu stesso potrebbe ancora mancare.

Sub Main()
    # Legge la presenza della targa menu hooks.

    # Legge la presenza della targa menu hooks.
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge la presenza della targa menu hooks.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge la presenza della targa menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks n. Il menu stesso potrebbe ancora mancare.

Sub Main()
    # Legge la presenza della targa menu hooks. Non attende i menu, non verifica la disponibilità del server
    # gump e non consuma hook.

    # Legge la presenza della targa menu hooks. Non attende un menu, non verifica la presenza del server gump e non consuma hook.
    UO.WaitMenu("Craft", "Tools")
    UO.Print(UO.MenuHookPresent())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge la presenza della targa menu hooks. Non attende un menu, non verifica la presenza del server gump e non consuma hook.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge la presenza della targa menu hooks.
#
# Integer Boolean: 1 - _manager.HasMenuHooks, 0 - hooks n. Il menu stesso potrebbe ancora mancare.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.MenuHookPresent()
    UO.Wait(500)
    Dim after = UO.MenuHookPresent()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-MenuHookPresent) · [en](API-UO-MenuHookPresent-en) · [uk](API-UO-MenuHookPresent-uk) · [de](API-UO-MenuHookPresent-de) · [fr](API-UO-MenuHookPresent-fr) · [it](API-UO-MenuHookPresent-it) · [es](API-UO-MenuHookPresent-es) · [zh-tw](API-UO-MenuHookPresent-zh-tw) · [ja](API-UO-MenuHookPresent-ja) · [ko](API-UO-MenuHookPresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
