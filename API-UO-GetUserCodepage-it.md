# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.

## Sintassi esatta

```text
UO.GetUserCodepage() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer - Encoding.Default.CodePage del processo corrente. Questa è la codifica .NET, non la codifica vocale UO selezionata.

## Comportamento

- Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo. Il valore dipende dall'ambiente .NET; non può ritenersi garantito Windows ANSI.
- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. GetUserCodepage

Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.

Integer - Encoding.Default.CodePage del processo corrente. Questa è la codifica .NET, non la codifica vocale UO selezionata.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetUserCodepage`.

Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.
#
# Integer - Encoding.Default.CodePage del processo corrente. Questa è la codifica .NET, non quella scelta
# codifica vocale UO.

Sub Main()
    # Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.

    # Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.
#
# Integer - Encoding.Default.CodePage del processo corrente. Questa è la codifica .NET, non quella scelta
# codifica vocale UO.

Sub Main()
    # Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo. Il valore dipende dall'ambiente
    # .NET; non può ritenersi garantito Windows ANSI.

    # Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo. Il valore dipende dall'ambiente .NET; non può ritenersi garantito Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo. Il valore dipende dall'ambiente .NET; non può ritenersi garantito Windows ANSI.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Restituisce Encoding.Default.CodePage senza leggere le impostazioni del profilo.
#
# Integer - Encoding.Default.CodePage del processo corrente. Questa è la codifica .NET, non quella scelta
# codifica vocale UO.

Sub Main()
    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; separato
    # le letture possono vedere diversi stati.

    # Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge lo stato locale corrente. Non esiste alcun pacchetto, target e aggiornamento automatico; le singole letture possono vedere stati diversi.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
