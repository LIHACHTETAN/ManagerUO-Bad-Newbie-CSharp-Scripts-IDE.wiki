# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Mostra il suggerimento locale su Basic IDE.

## Sintassi esatta

```text
UO.Help() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias stampa una riga su UO.*, il prefisso chat configurato e Options > Basic IDE > Manual tramite SystemMessage. Una richiesta di aiuto non viene inviata al server.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Mostra il suggerimento locale su Basic IDE.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Mostra il suggerimento locale su Basic IDE.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Mostra il suggerimento locale su Basic IDE.

    # Mostra il suggerimento locale su Basic IDE.
    UO.Help()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Mostra il suggerimento locale su Basic IDE.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Mostra il suggerimento locale su Basic IDE.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias stampa una riga su UO.*, il prefisso chat configurato e Options > Basic
    # IDE > Manual tramite SystemMessage. Una richiesta di aiuto non viene inviata al server.

    # ExecuteLegacyManualAlias stampa una riga su UO.*, il prefisso chat configurato e Options > Basic IDE > Manual tramite SystemMessage. Una richiesta di aiuto non viene inviata al server.
    UO.Help()
    UO.OpenIDE()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias stampa una riga su UO.*, il prefisso chat configurato e Options > Basic IDE > Manual tramite SystemMessage. Una richiesta di aiuto non viene inviata al server.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Mostra il suggerimento locale su Basic IDE.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
