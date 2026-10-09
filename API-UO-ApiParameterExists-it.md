# UO.ApiParameterExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla un valore intrinseco o un selettore oggetto.

## Sintassi esatta

```text
UO.ApiParameterExists(name:String) -> Integer
```

## Parametri

- `name` — String obbligatoria: nome registrato esatto, non espressione di chiamata. Maiuscole e spazi esterni ignorati; UO. non viene aggiunto. Vuoto/sconosciuto: 0. Procedure personali escluse.

## Restituisce

Integer 1 se registrato, altrimenti 0; confrontabile con TRUE/FALSE o 1/0. Non conferma oggetti, azioni o permessi del server.

## Comportamento

- Maiuscole e minuscole sono equivalenti. InjectionApi registra Basic senza prefisso, InjectionApiUO il gioco con UO. Una vecchia chiamata breve produce SC005 e suggerisce UO.; nessuna sostituzione viene eseguita implicitamente. Anche i valori degli attributi richiedono UO. ApiNameExists, ApiSignatureExists e ApiParameterExists eliminano gli spazi esterni e controllano il nome registrato esatto senza aggiungere prefissi. Leggono metadati, non lo stato del server. GetType(TypeName), operatore di riflessione VB.NET, non è implementato.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ApiParameterExists

Controlla se è registrato il valore runtime o un oggetto denominato. Il caso dei nomi non è importante. InjectionApi registra la libreria Basic senza prefisso, InjectionApiUO registra le chiamate di gioco con UO. Con la vecchia chiamata breve, l'analizzatore emette SC005 e suggerisce la sostituzione registrata UO.; non esiste alcuna esecuzione nascosta della vecchia chiamata. Anche i valori delle statistiche dei personaggi richiedono UO. ApiNameExists, ApiSignatureExists e ApiParameterExists rimuovono gli spazi attorno ai bordi e controllano l'esatto nome registrato senza aggiungere un prefisso. Questo è un controllo dei metadati, non dello stato del server. L'operatore di riflessione VB.NET GetType(TypeName) non è implementato nel motore.

```csharp
public int ApiParameterExists(string name)
        {
            string value = (name ?? string.Empty).Trim();
            if (value.Length == 0)
                return 0;

            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))
                return 1;

            return metadata.IntrinsicVariableExists(value) ? 1 : 0;
        }
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ApiParameterExists`.

Risultato del comando esterno: Integer 1 se esiste la registrazione, altrimenti 0. Sono accettabili i confronti con TRUE/FALSE o 1/0. Il risultato non conferma l'esistenza dell'oggetto del gioco, il successo dell'azione o la risoluzione del server.


## Esempi

### UO.ApiParameterExists — 1

```vb
# UO.ApiParameterExists — 1
#
# Controlla un valore intrinseco o un selettore oggetto.
#
# Integer 1 se registrato, altrimenti 0; confrontabile con TRUE/FALSE o 1/0. Non conferma
# oggetti, azioni o permessi del server.

SUB Main()
    # Il primo esempio verifica un nome di gioco UO. esplicito e restituisce 1. Nome e numero di
    # argomenti necessario sono nella chiamata.

    RETURN UO.ApiParameterExists('UO.GetHP')
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il primo esempio verifica un nome di gioco UO. esplicito e restituisce 1. Nome e numero di argomenti necessario sono nella chiamata.

### UO.ApiParameterExists — 2

```vb
# UO.ApiParameterExists — 2
#
# Controlla un valore intrinseco o un selettore oggetto.
#
# Integer 1 se registrato, altrimenti 0; confrontabile con TRUE/FALSE o 1/0. Non conferma
# oggetti, azioni o permessi del server.

SUB Main()
    # Il secondo verifica Basic o un selettore: Int(value) esiste, Int() no; backpack è un
    # selettore. Risultato 1 o "1:0" secondo le chiamate.

    VAR name = 'backpack'
    RETURN UO.ApiParameterExists(name)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il secondo verifica Basic o un selettore: Int(value) esiste, Int() no; backpack è un selettore. Risultato 1 o "1:0" secondo le chiamate.

### UO.ApiParameterExists — 3

```vb
# UO.ApiParameterExists — 3
#
# Controlla un valore intrinseco o un selettore oggetto.
#
# Integer 1 se registrato, altrimenti 0; confrontabile con TRUE/FALSE o 1/0. Non conferma
# oggetti, azioni o permessi del server.

SUB Main()
    # Il terzo definisce l’intero helper e confronta una forma breve rimossa o un’arità assente con
    # una forma valida. name, first, second, count passano nomi/numero invariati. Risultato 0 per
    # chiamate, "0:1" per valori.

    RETURN CompareNames('GetHP','UO.GetHP')
END SUB

FUNCTION CompareNames(first,second)
    RETURN CStr(UO.ApiParameterExists(first)) + ":" + CStr(UO.ApiParameterExists(second))
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il terzo definisce l’intero helper e confronta una forma breve rimossa o un’arità assente con una forma valida. name, first, second, count passano nomi/numero invariati. Risultato 0 per chiamate, "0:1" per valori.

---

[ru](API-UO-ApiParameterExists) · [en](API-UO-ApiParameterExists-en) · [uk](API-UO-ApiParameterExists-uk) · [de](API-UO-ApiParameterExists-de) · [fr](API-UO-ApiParameterExists-fr) · [it](API-UO-ApiParameterExists-it) · [es](API-UO-ApiParameterExists-es) · [zh-tw](API-UO-ApiParameterExists-zh-tw) · [ja](API-UO-ApiParameterExists-ja) · [ko](API-UO-ApiParameterExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
