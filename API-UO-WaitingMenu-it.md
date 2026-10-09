# UO.WaitingMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge _world.ServerMenus.Snapshot().Length != 0.

## Sintassi esatta

```text
UO.WaitingMenu() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean: 1 - ServerMenus ha almeno un menu, 0 no. Questo significa avere un menu, non aspettare uno script.

## Comportamento

- Legge _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sono separati dal solito server gumps e dai menu contestuali.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitingMenu

Legge _world.ServerMenus.Snapshot().Length != 0.

Legge _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sono separati dal solito server gumps e dai menu contestuali.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitingMenu`.

#### 2. WaitingMenu

Legge _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sono separati dal solito server gumps e dai menu contestuali.

Integer Boolean: 1 - ServerMenus ha almeno un menu, 0 no. Questo significa avere un menu, non aspettare uno script.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitingMenu`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus ha almeno un menu, 0 no. Questa è la presenza di un menu, no
# in attesa della sceneggiatura.

Sub Main()
    # Legge _world.ServerMenus.Snapshot().Length != 0.

    # Legge _world.ServerMenus.Snapshot().Length != 0.
    UO.Print(UO.WaitingMenu())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge _world.ServerMenus.Snapshot().Length != 0.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus ha almeno un menu, 0 no. Questa è la presenza di un menu, no
# in attesa della sceneggiatura.

Sub Main()
    # Legge _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sono separati dal solito
    # server gumps e menu contestuale.

    # Legge _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sono separati dal solito server gumps e dai menu contestuali.
    If UO.WaitingMenu() Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge _world.ServerMenus.Snapshot().Length != 0. Legacy server menus sono separati dal solito server gumps e dai menu contestuali.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge _world.ServerMenus.Snapshot().Length != 0.
#
# Integer Boolean: 1 - ServerMenus ha almeno un menu, 0 no. Questa è la presenza di un menu, no
# in attesa della sceneggiatura.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.WaitingMenu()
    UO.Wait(500)
    Dim after = UO.WaitingMenu()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-WaitingMenu) · [en](API-UO-WaitingMenu-en) · [uk](API-UO-WaitingMenu-uk) · [de](API-UO-WaitingMenu-de) · [fr](API-UO-WaitingMenu-fr) · [it](API-UO-WaitingMenu-it) · [es](API-UO-WaitingMenu-es) · [zh-tw](API-UO-WaitingMenu-zh-tw) · [ja](API-UO-WaitingMenu-ja) · [ko](API-UO-WaitingMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
