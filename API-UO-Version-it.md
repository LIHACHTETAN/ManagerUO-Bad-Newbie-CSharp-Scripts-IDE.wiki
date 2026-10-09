# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa il nome del prodotto e la versione runtime.

## Sintassi esatta

```text
UO.Version() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias emette bridge.RuntimeProductName e bridge.RuntimeProductVersion tramite SystemMessage. Questa è una stringa di registro, non il numero di versione restituito.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Stampa il nome del prodotto e la versione runtime.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Stampa il nome del prodotto e la versione runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Stampa il nome del prodotto e la versione runtime.

    # Stampa il nome del prodotto e la versione runtime.
    UO.Version()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stampa il nome del prodotto e la versione runtime.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Stampa il nome del prodotto e la versione runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias uscite bridge.RuntimeProductName e bridge.RuntimeProductVersion
    # tramite SystemMessage. Questa è una stringa di registro, non il numero di versione restituito.

    # ExecuteLegacyManualAlias emette bridge.RuntimeProductName e bridge.RuntimeProductVersion tramite SystemMessage. Questa è una stringa di registro, non il numero di versione restituito.
    UO.Version()
    UO.Help()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias emette bridge.RuntimeProductName e bridge.RuntimeProductVersion tramite SystemMessage. Questa è una stringa di registro, non il numero di versione restituito.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Stampa il nome del prodotto e la versione runtime.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
