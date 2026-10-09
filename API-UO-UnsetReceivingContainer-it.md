# UO.UnsetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cancella il contenitore di ricezione salvato.

## Sintassi esatta

```text
UO.UnsetReceivingContainer() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- UnsetReceivingContainer assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino senza uno scopo esplicito. Gli articoli non vengono trasferiti.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. UnsetReceivingContainer

Cancella il contenitore di ricezione salvato.

UnsetReceivingContainer assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino senza uno scopo esplicito. Gli articoli non vengono trasferiti.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

UnsetReceivingContainer assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino senza uno scopo esplicito. Gli articoli non vengono trasferiti.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UnsetReceivingContainer`.

Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Cancella il contenitore di ricezione salvato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Cancella il contenitore di ricezione salvato.

    # Cancella il contenitore di ricezione salvato.
    UO.UnsetReceivingContainer()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cancella il contenitore di ricezione salvato.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Cancella il contenitore di ricezione salvato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # UnsetReceivingContainer assegna ReceivingContainer=0. Grab successivo senza esplicito
    # la destinazione utilizza uno zaino. Gli articoli non vengono trasferiti.

    # UnsetReceivingContainer assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino senza uno scopo esplicito. Gli articoli non vengono trasferiti.
    UO.SetReceivingContainer("backpack")
    UO.UnsetReceivingContainer()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- UnsetReceivingContainer assegna ReceivingContainer=0. Il successivo Grab utilizza uno zaino senza uno scopo esplicito. Gli articoli non vengono trasferiti.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Cancella il contenitore di ricezione salvato.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica o visualizza solo i dati locali specificati. Conferma del server da questo
    # non c'è squadra.

    # Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.
    UO.UnsetReceivingContainer()
    UO.Print(UO.Backpack())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

---

[ru](API-UO-UnsetReceivingContainer) · [en](API-UO-UnsetReceivingContainer-en) · [uk](API-UO-UnsetReceivingContainer-uk) · [de](API-UO-UnsetReceivingContainer-de) · [fr](API-UO-UnsetReceivingContainer-fr) · [it](API-UO-UnsetReceivingContainer-it) · [es](API-UO-UnsetReceivingContainer-es) · [zh-tw](API-UO-UnsetReceivingContainer-zh-tw) · [ja](API-UO-UnsetReceivingContainer-ja) · [ko](API-UO-UnsetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
