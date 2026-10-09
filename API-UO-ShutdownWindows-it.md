# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Rifiuta sempre un tentativo di arresto di Windows dallo script.

## Sintassi esatta

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Parametri

- `state` — L'argomento Legacy è memorizzato nella firma, ma non viene utilizzato: qualsiasi chiamata viene bloccata.

## Restituisce

Nessun risultato normale: NativeSubrutineException con messaggio "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Comportamento

- ExecuteLegacyManualAlias lancia immediatamente un'eccezione. Non viene eseguito alcun arresto, riavvio o avvio di un processo esterno.
- Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Non possono essere utilizzati come condizione per un arresto corretto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Rifiuta sempre un tentativo di arresto di Windows dallo script.

Nessun risultato normale: NativeSubrutineException con messaggio "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Non possono essere utilizzati come condizione per un arresto corretto.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Rifiuta sempre un tentativo di arresto di Windows dallo script.
#
# Non esiste un risultato normale: NativeSubrutineException con il messaggio "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Rifiuta sempre un tentativo di arresto di Windows dallo script.

    # Rifiuta sempre un tentativo di arresto di Windows dallo script.
    UO.ShutdownWindows(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Rifiuta sempre un tentativo di arresto di Windows dallo script.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Rifiuta sempre un tentativo di arresto di Windows dallo script.
#
# Non esiste un risultato normale: NativeSubrutineException con il messaggio "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias lancia immediatamente un'eccezione. Nessun arresto, nessun riavvio, nessun avvio
    # nessun processo esterno è in esecuzione.

    # ExecuteLegacyManualAlias lancia immediatamente un'eccezione. Non viene eseguito alcun arresto, riavvio o avvio di un processo esterno.
    UO.ShutdownWindows(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias lancia immediatamente un'eccezione. Non viene eseguito alcun arresto, riavvio o avvio di un processo esterno.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Rifiuta sempre un tentativo di arresto di Windows dallo script.
#
# Non esiste un risultato normale: NativeSubrutineException con il messaggio "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Loro
    # non può essere utilizzato come condizione per un arresto corretto.

    # Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Non possono essere utilizzati come condizione per un arresto corretto.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Tutti e tre gli esempi mostrano deliberatamente chiamate proibite e falliscono quando vengono eseguiti. Non possono essere utilizzati come condizione per un arresto corretto.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
