# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Imposta una pausa tra le richieste di cambio d'abito.

## Sintassi esatta

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## Parametri

- `delayms` — Integer, millisecondi. Il valore è limitato a 10..10000 compreso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SetDressSpeed salva state.DressSpeed = max(10, min(10000, delayms)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.
- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetDressSpeed

Imposta una pausa tra le richieste di cambio d'abito.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetDressSpeed`.

Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Imposta una pausa tra le richieste di cambio d'abito.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Imposta una pausa tra le richieste di cambio d'abito.

    # Imposta una pausa tra le richieste di cambio d'abito.
    UO.SetDressSpeed(250)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Imposta una pausa tra le richieste di cambio d'abito.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Imposta una pausa tra le richieste di cambio d'abito.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # SetDressSpeed salva state.DressSpeed = max(10, min(10000, delayms)). Ne approfittano
    # operazioni sui set salvati; la velocità delle azioni consentite dal server non cambia.

    # SetDressSpeed salva state.DressSpeed = max(10, min(10000, delayms)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- SetDressSpeed salva state.DressSpeed = max(10, min(10000, delayms)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Imposta una pausa tra le richieste di cambio d'abito.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non si mette né si toglie
    # elementi.

    # Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
