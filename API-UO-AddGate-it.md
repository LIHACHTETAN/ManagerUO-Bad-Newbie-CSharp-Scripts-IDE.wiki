# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Aggiunge il valore passato all'elenco legacy `AddGate` dello stato BASIC runtime. Nell'attuale implementazione, la chiamata non apre il cancello né attiva il teletrasporto.

## Sintassi esatta

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## Parametri

- `bookSerial` — un valore identificativo che uno script compatibile salva come voce dell'elenco legacy. Nell'attuale runtime, il valore viene serializzato in una stringa; Il comando non verifica l'esistenza di un oggetto nel mondo.

## Restituisce

`Unit`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.

## Comportamento

- Il valore viene aggiunto alla lista `AddGate` dello stato attuale runtime. In ClassicUO, questo compatibility-list non attiva un'azione di gioco e non ha uno getter pubblico documentato da leggere.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Aggiunge il valore passato all'elenco legacy `AddGate` dello stato BASIC runtime. Nell'attuale implementazione, la chiamata non apre il cancello né attiva il teletrasporto. Il valore viene aggiunto all'elenco `AddGate` dello stato corrente runtime. In ClassicUO, questo compatibility-list non attiva l'azione di gioco e non ha uno getter pubblico documentato da leggere.

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: `Unit`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.


## Esempi

### Salva l'ID come dati legacy senza aprire il cancello.

```vb
# Salva l'ID come dati legacy senza aprire il cancello.
#
# Aggiunge il valore passato all'elenco legacy `AddGate` dello stato BASIC runtime. Nell'attuale
# implementazione, la chiamata non apre il cancello né attiva il teletrasporto.
#
# `Unit`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.

SUB Main()
    # Salva l'ID come dati legacy senza aprire il cancello.

    # Salva l'ID come dati legacy senza aprire il cancello.
    UO.AddGate('0x40012345')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salva l'ID come dati legacy senza aprire il cancello.

### Utilizza il valore della stringa passata a uno script compatibile.

```vb
# Utilizza il valore della stringa passata a uno script compatibile.
#
# Aggiunge il valore passato all'elenco legacy `AddGate` dello stato BASIC runtime. Nell'attuale
# implementazione, la chiamata non apre il cancello né attiva il teletrasporto.
#
# `Unit`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.

SUB Main()
    # Utilizza il valore della stringa passata a uno script compatibile.

    # Utilizza il valore della stringa passata a uno script compatibile.
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Utilizza il valore della stringa passata a uno script compatibile.

### Scrivere il valore nell'elenco runtime AddGate.

```vb
# Scrivere il valore nell'elenco runtime AddGate.
#
# Aggiunge il valore passato all'elenco legacy `AddGate` dello stato BASIC runtime. Nell'attuale
# implementazione, la chiamata non apre il cancello né attiva il teletrasporto.
#
# `Unit`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.

SUB RememberGateBook(bookSerial AS String)
    # Scrivere il valore nell'elenco runtime AddGate.
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # Scrivere il valore nell'elenco runtime AddGate.
    # La chiamata memorizza i dati compatibility; non usa il libro al mondo.

    # La chiamata memorizza i dati compatibility; non usa il libro al mondo.
    RememberGateBook('0x40012345')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Scrivere il valore nell'elenco runtime AddGate.
- La chiamata memorizza i dati compatibility; non usa il libro al mondo.

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
