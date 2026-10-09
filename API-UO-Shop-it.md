# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa un elenco locale delle linee commerciali.

## Sintassi esatta

```text
UO.Shop() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le linee attraverso " | " per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Stampa un elenco locale delle linee commerciali.

ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le linee attraverso " | " per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le linee attraverso " | " per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetShopList`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Stampa un elenco locale delle linee commerciali.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Stampa un elenco locale delle linee commerciali.

    # Stampa un elenco locale delle linee commerciali.
    UO.Shop()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stampa un elenco locale delle linee commerciali.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Stampa un elenco locale delle linee commerciali.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le righe attraverso " | " per
    # SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.

    # ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le linee attraverso " | " per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias legge bridge.GetShopList e concatena le linee attraverso " | " per SystemMessage. Il menu venditore non si apre, l'acquisto/vendita non viene effettuato.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Stampa un elenco locale delle linee commerciali.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
