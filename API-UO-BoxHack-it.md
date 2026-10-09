# UO.BoxHack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa un avviso che informa che la patch client nativa legacy BoxHack non è più necessaria ClassicUO.

## Sintassi esatta

```text
UO.BoxHack() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- La filiale ExecuteLegacyManualAlias chiama solo SystemMessage. Non corregge il movimento, la voce, i contenitori o il protocollo di rete.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Stampa un avviso che informa che la patch client nativa legacy BoxHack non è più necessaria ClassicUO. La filiale ExecuteLegacyManualAlias chiama solo SystemMessage. Non corregge il movimento, la voce, i contenitori o il protocollo di rete.

```csharp
case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Avviso di compatibilità

```vb
# Avviso di compatibilità
#
# Stampa un avviso che informa che la patch client nativa legacy BoxHack non è più necessaria
# ClassicUO.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il messaggio descrive la mancata necessità della vecchia patch.

    # Il messaggio descrive la mancata necessità della vecchia patch.
    UO.BoxHack()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il messaggio descrive la mancata necessità della vecchia patch.

### Procedura di chiamata

```vb
# Procedura di chiamata
#
# Stampa un avviso che informa che la patch client nativa legacy BoxHack non è più necessaria
# ClassicUO.
#
# Unit - Non esiste alcun valore restituito.

SUB CompatibilityNotice()
    # Una chiamata compatibile stampa solo un messaggio.
    UO.BoxHack()
END SUB

SUB Main()
    # La procedura di compatibilità non modifica il mondo di gioco.

    CompatibilityNotice()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- La procedura di compatibilità non modifica il mondo di gioco.

### Continuazione della sceneggiatura

```vb
# Continuazione della sceneggiatura
#
# Stampa un avviso che informa che la patch client nativa legacy BoxHack non è più necessaria
# ClassicUO.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Dopo il messaggio diagnostico, l'esecuzione continua.

    # Dopo il messaggio diagnostico, l'esecuzione continua.
    UO.BoxHack()
    UO.Print('continued')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo il messaggio diagnostico, l'esecuzione continua.

---

[ru](API-UO-BoxHack) · [en](API-UO-BoxHack-en) · [uk](API-UO-BoxHack-uk) · [de](API-UO-BoxHack-de) · [fr](API-UO-BoxHack-fr) · [it](API-UO-BoxHack-it) · [es](API-UO-BoxHack-es) · [zh-tw](API-UO-BoxHack-zh-tw) · [ja](API-UO-BoxHack-ja) · [ko](API-UO-BoxHack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
