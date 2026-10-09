# UO.GetColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge l'oggetto hue e lo formatta come stringa esadecimale.

## Sintassi esatta

```text
UO.GetColor() -> String
UO.GetColor(id:Any) -> String
```

## Parametri

- `id` — Oggetto Serial/ID, non graphic/type. Numero, stringa hex, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. Il modulo registrato senza argomenti utilizza self.

## Restituisce

String della forma "0x0481" - hue/codice colore, quattro cifre hex dopo 0x. Per un oggetto mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non verniciato. Il colore non è graphic/type né esclusivo di serial.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. GetColor

Legge l'oggetto hue e lo formatta come stringa esadecimale. Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server. Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di un'azione specifica.

```csharp
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetColor`.

#### 2. GetColor

Il metodo `GetColor` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente. In questa fase vengono chiamati `GetColor`.

```csharp
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GetColor`.

#### 3. GetColor

Il metodo `GetColor` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetColor`.

Risultato del comando esterno: String della forma "0x0481" - hue/codice colore, quattro cifre hex dopo 0x. Per un oggetto mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non verniciato. Il colore non è graphic/type né esclusivo di serial.


## Esempi

### Scopri il colore dell'ultimo articolo

```vb
# Scopri il colore dell'ultimo articolo
#
# Legge l'oggetto hue e lo formatta come stringa esadecimale.
#
# String della forma "0x0481" - hue/codice colore, quattro cifre hex dopo 0x. Per un oggetto
# mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non
# verniciato. Il colore non è graphic/type né esclusivo di serial.

SUB Main()
    # id=lastobject - ultimo oggetto utilizzato.
    # Il risultato è già una stringa hex e non richiede Int2Hex.

    # id=lastobject - ultimo oggetto utilizzato.
    VAR hue = UO.GetColor('lastobject')
    UO.Print(hue)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- id=lastobject - ultimo oggetto utilizzato.
- Il risultato è già una stringa hex e non richiede Int2Hex.

### Cerca un oggetto dello stesso colore

```vb
# Cerca un oggetto dello stesso colore
#
# Legge l'oggetto hue e lo formatta come stringa esadecimale.
#
# String della forma "0x0481" - hue/codice colore, quattro cifre hex dopo 0x. Per un oggetto
# mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non
# verniciato. Il colore non è graphic/type né esclusivo di serial.

SUB Main()
    # type e hue sono caratteristiche diverse del campione; FindType accetta entrambe le
    # rappresentazioni hex.
    # match - trovato serial o una stringa vuota. Il colore non sostituisce type.

    # type e hue sono caratteristiche diverse del campione; FindType accetta entrambe le rappresentazioni hex.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        VAR type = UO.GetGraphic(sample)
        VAR hue = UO.GetColor(sample)
        VAR match = UO.FindType(type, hue, 'backpack')
        UO.Print(match)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- type e hue sono caratteristiche diverse del campione; FindType accetta entrambe le rappresentazioni hex.
- match - trovato serial o una stringa vuota. Il colore non sostituisce type.

### Converti hue in un numero intero per il confronto

```vb
# Converti hue in un numero intero per il confronto
#
# Legge l'oggetto hue e lo formatta come stringa esadecimale.
#
# String della forma "0x0481" - hue/codice colore, quattro cifre hex dopo 0x. Per un oggetto
# mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non
# verniciato. Il colore non è graphic/type né esclusivo di serial.

SUB Main()
    # GetColor legge self; Hex2Int converte il testo hex in Integer.
    # Il null hue non indica di per sé se il personaggio è presente nel mondo.

    # GetColor legge self; Hex2Int converte il testo hex in Integer.
    VAR hue = UO.Hex2Int(UO.GetColor('self'))
    IF hue = 0 THEN
        UO.Print('Hue is zero')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- GetColor legge self; Hex2Int converte il testo hex in Integer.
- Il null hue non indica di per sé se il personaggio è presente nel mondo.

---

[ru](API-UO-GetColor) · [en](API-UO-GetColor-en) · [uk](API-UO-GetColor-uk) · [de](API-UO-GetColor-de) · [fr](API-UO-GetColor-fr) · [it](API-UO-GetColor-it) · [es](API-UO-GetColor-es) · [zh-tw](API-UO-GetColor-zh-tw) · [ja](API-UO-GetColor-ja) · [ko](API-UO-GetColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
