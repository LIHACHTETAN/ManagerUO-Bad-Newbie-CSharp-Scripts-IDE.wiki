# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa l'elenco corrente dei risultati della ricerca.

## Sintassi esatta

```text
UO.MFGI() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias legge GetFoundItems, formatta ogni serial come 0xXXXXXXXX e concatena le righe con il delimitatore " | ". Non viene eseguita alcuna nuova ricerca; una lista vuota restituisce una stringa vuota.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Stampa l'elenco corrente dei risultati della ricerca.

ExecuteLegacyManualAlias legge GetFoundItems, formatta ogni serial come 0xXXXXXXXX e concatena le righe con il delimitatore " | ". Non viene eseguita alcuna nuova ricerca; una lista vuota restituisce una stringa vuota.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias legge GetFoundItems, formatta ogni serial come 0xXXXXXXXX e concatena le righe con il delimitatore " | ". Non viene eseguita alcuna nuova ricerca; una lista vuota restituisce una stringa vuota.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetFoundItems`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Stampa l'elenco corrente dei risultati della ricerca.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Stampa l'elenco corrente dei risultati della ricerca.

    # Stampa l'elenco corrente dei risultati della ricerca.
    UO.MFGI()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stampa l'elenco corrente dei risultati della ricerca.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Stampa l'elenco corrente dei risultati della ricerca.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias legge GetFoundItems, formatta ciascuno serial come 0xXXXXXXXX e
    # unisce le linee con il delimitatore " | ". Non viene eseguita alcuna nuova ricerca; elenco vuoto restituisce vuoto
    # linea.

    # ExecuteLegacyManualAlias legge GetFoundItems, formatta ogni serial come 0xXXXXXXXX e concatena le righe con il delimitatore " | ". Non viene eseguita alcuna nuova ricerca; una lista vuota restituisce una stringa vuota.
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias legge GetFoundItems, formatta ogni serial come 0xXXXXXXXX e concatena le righe con il delimitatore " | ". Non viene eseguita alcuna nuova ricerca; una lista vuota restituisce una stringa vuota.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Stampa l'elenco corrente dei risultati della ricerca.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
