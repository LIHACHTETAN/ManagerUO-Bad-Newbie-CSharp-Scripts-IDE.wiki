# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.

## Sintassi esatta

```text
UO.ClearShopList() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Cancella BackNewbieAutoBuyRules e BackNewbieAutoSellRules, disabilita AutoBuy/AutoSell generale, aggiorna OptionsGump e salva il profilo. L'elenco del bottino non cambia; l'assenza di un profilo dà un'azione vuota.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo. In questa fase vengono chiamati `ClearAutoShopRules`. Cancella BackNewbieAutoBuyRules e BackNewbieAutoSellRules, disabilita AutoBuy/AutoSell generale, aggiorna OptionsGump e salva il profilo. L'elenco del bottino non cambia; l'assenza di un profilo dà un'azione vuota.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

Il metodo `ClearAutoShopRules` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `ClearAutoShopRules`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Stato chiaro

```vb
# Stato chiaro
#
# Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.

    # Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.
    UO.ClearShopList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.

### Cancella dopo la configurazione

```vb
# Cancella dopo la configurazione
#
# Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Rimuovi la regola per l'acquisto di bende insieme al resto delle regole commerciali.

    # Rimuovi la regola per l'acquisto di bende insieme al resto delle regole commerciali.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rimuovi la regola per l'acquisto di bende insieme al resto delle regole commerciali.

### Ri-pulizia

```vb
# Ri-pulizia
#
# Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

    # La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
