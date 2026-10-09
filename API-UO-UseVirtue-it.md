# UO.UseVirtue

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede l'applicazione della virtù.

## Sintassi esatta

```text
UO.UseVirtue(VirtueName:Any) -> Any
```

## Parametri

- `VirtueName` — Il nome honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality non fa distinzione tra maiuscole e minuscole, con gli spazi esterni rimossi o il testo decimal ID 1..8.

## Restituisce

Integer Boolean: 1 - ID valido 1..8 inviato tramite Send_InvokeVirtueRequest; 0 - nome sconosciuto/ID non valido. Questa non è una conferma dell'effetto server.

## Comportamento

- I nomi corrispondono a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Questa funzione utilizza int.TryParse, non la conversione 0x.
- La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Richiede l'applicazione della virtù.

I nomi corrispondono a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Questa funzione utilizza int.TryParse, non la conversione 0x.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. UseVirtue

I nomi corrispondono a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Questa funzione utilizza int.TryParse, non la conversione 0x.

Integer Boolean: 1 - ID valido 1..8 inviato tramite Send_InvokeVirtueRequest; 0 - nome sconosciuto/ID non valido. Questa non è una conferma dell'effetto server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseVirtue`.

La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede l'applicazione della virtù.
#
# Integer Boolean: 1 - ID valido 1..8 inviato tramite Send_InvokeVirtueRequest; 0 —
# nome sconosciuto/ID non valido. Questa non è una conferma dell'effetto server.

Sub Main()
    # Richiede l'applicazione della virtù.

    # Richiede l'applicazione della virtù.
    UO.Print(UO.UseVirtue("Honor"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede l'applicazione della virtù.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede l'applicazione della virtù.
#
# Integer Boolean: 1 - ID valido 1..8 inviato tramite Send_InvokeVirtueRequest; 0 —
# nome sconosciuto/ID non valido. Questa non è una conferma dell'effetto server.

Sub Main()
    # I nomi corrispondono a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6,
    # Justice=7, Spirituality=8. Numeric parsing questa funzione utilizza int.TryParse, no
    # conversione 0x.

    # I nomi corrispondono a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Questa funzione utilizza int.TryParse, non la conversione 0x.
    UO.Print(UO.UseVirtue("1"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- I nomi corrispondono a ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing Questa funzione utilizza int.TryParse, non la conversione 0x.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede l'applicazione della virtù.
#
# Integer Boolean: 1 - ID valido 1..8 inviato tramite Send_InvokeVirtueRequest; 0 —
# nome sconosciuto/ID non valido. Questa non è una conferma dell'effetto server.

Sub Main()
    # La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è
    # definisce il server.

    # La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.
    Dim accepted = UO.UseVirtue("Honor")
    If accepted Then
        UO.Print("Virtue request sent")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.

---

[ru](API-UO-UseVirtue) · [en](API-UO-UseVirtue-en) · [uk](API-UO-UseVirtue-uk) · [de](API-UO-UseVirtue-de) · [fr](API-UO-UseVirtue-fr) · [it](API-UO-UseVirtue-it) · [es](API-UO-UseVirtue-es) · [zh-tw](API-UO-UseVirtue-zh-tw) · [ja](API-UO-UseVirtue-ja) · [ko](API-UO-UseVirtue-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
