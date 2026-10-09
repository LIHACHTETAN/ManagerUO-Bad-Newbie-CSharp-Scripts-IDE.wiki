# UO.GetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge una riga dall'utente Windows registry EasyUO.

## Sintassi esatta

```text
UO.GetEasyUO(number:Any) -> String
```

## Parametri

- `number` — Integer/valore convertito da NumberConversions.ToInt. Forma il nome decimale registry value.

## Restituisce

String - valore HKCU\Software\EasyUO\<number>; se non è presente viene controllato il nome *<number>. Se non è presente alcuna chiave/valore o è al di fuori di Windows, viene restituita una stringa vuota.

## Comportamento

- La lettura non crea una chiave né accede al mondo di gioco. L'interfaccia registry legacy è diversa da GetGlobal. L'errore di accesso al sistema registry potrebbe diffondersi; Non esiste catch separato in bridge.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetEasyUO

Legge una riga dall'utente Windows registry EasyUO. In questa fase vengono chiamati `GetEasyUO`. La lettura non crea una chiave né accede al mondo di gioco. L'interfaccia registry legacy è diversa da GetGlobal. L'errore di accesso al sistema registry potrebbe diffondersi; Non esiste catch separato in bridge.

```csharp
public string GetEasyUO(InjectionValue number) => bridge.GetEasyUO(NumberConversions.ToInt(number));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetEasyUO`.

#### 2. GetEasyUO

Il metodo `GetEasyUO` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public string GetEasyUO(int number)
        {
            if (!OperatingSystem.IsWindows())
            {
                return string.Empty;
            }
            using RegistryKey key = Registry.CurrentUser.OpenSubKey(@"Software\EasyUO", false);
            return key?.GetValue(number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? key?.GetValue("*" + number.ToString(CultureInfo.InvariantCulture))?.ToString()
                ?? string.Empty;
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetEasyUO`.

Risultato del comando esterno: String - valore HKCU\Software\EasyUO\<number>; se non è presente viene controllato il nome *<number>. Se non è presente alcuna chiave/valore o è al di fuori di Windows, viene restituita una stringa vuota.


## Esempi

### Leggi la voce 1

```vb
# Leggi la voce 1
#
# Legge una riga dall'utente Windows registry EasyUO.
#
# String - valore HKCU\Software\EasyUO\<number>; se non è presente viene controllato il nome
# *<number>. Se non è presente alcuna chiave/valore o è al di fuori di Windows, viene restituita
# una stringa vuota.

SUB Main()
    # Viene letto prima il nome 1, poi *1.

    # Viene letto prima il nome 1, poi *1.
    VAR value = UO.GetEasyUO(1)
    UO.Print(value)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Viene letto prima il nome 1, poi *1.

### Controlla il risultato vuoto

```vb
# Controlla il risultato vuoto
#
# Legge una riga dall'utente Windows registry EasyUO.
#
# String - valore HKCU\Software\EasyUO\<number>; se non è presente viene controllato il nome
# *<number>. Se non è presente alcuna chiave/valore o è al di fuori di Windows, viene restituita
# una stringa vuota.

SUB Main()
    # Una stringa vuota non può contenere alcun valore o contenere testo vuoto memorizzato.

    # Una stringa vuota non può contenere alcun valore o contenere testo vuoto memorizzato.
    VAR value = UO.GetEasyUO(999)
    IF Len(value) = 0 THEN
        UO.Print('empty')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Una stringa vuota non può contenere alcun valore o contenere testo vuoto memorizzato.

### Numero salvato

```vb
# Numero salvato
#
# Legge una riga dall'utente Windows registry EasyUO.
#
# String - valore HKCU\Software\EasyUO\<number>; se non è presente viene controllato il nome
# *<number>. Se non è presente alcuna chiave/valore o è al di fuori di Windows, viene restituita
# una stringa vuota.

SUB Main()
    # Il numero identifica registry value, non serial dell'oggetto.

    # Il numero identifica registry value, non serial dell'oggetto.
    VAR number = 2
    VAR value = UO.GetEasyUO(number)
    UO.Print(value)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il numero identifica registry value, non serial dell'oggetto.

---

[ru](API-UO-GetEasyUO) · [en](API-UO-GetEasyUO-en) · [uk](API-UO-GetEasyUO-uk) · [de](API-UO-GetEasyUO-de) · [fr](API-UO-GetEasyUO-fr) · [it](API-UO-GetEasyUO-it) · [es](API-UO-GetEasyUO-es) · [zh-tw](API-UO-GetEasyUO-zh-tw) · [ja](API-UO-GetEasyUO-ja) · [ko](API-UO-GetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
