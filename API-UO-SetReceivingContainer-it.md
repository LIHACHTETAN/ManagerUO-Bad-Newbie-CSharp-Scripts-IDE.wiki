# UO.SetReceivingContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Specifica il contenitore di ricezione per il futuro Grab.

## Sintassi esatta

```text
UO.SetReceivingContainer() -> Unit
UO.SetReceivingContainer(id:Integer) -> Unit
UO.SetReceivingContainer(id:String) -> Unit
```

## Parametri

- `id` — serial/alias opzionale. "my"/"backpack" - zaino attuale. Uno ID positivo viene memorizzato senza verificarne l'esistenza; 0/negativo/nessun argomento cancella l'impostazione.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- La stringa è consentita GetObject, ad eccezione della speciale my/backpack. Bridge.SetReceivingContainer assegna State.ReceivingContainer. L'elemento non viene trasferito da questa chiamata.
- Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. Uno ID positivo non conferma di per sé che il contenitore sia caricato o accessibile al server.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetReceivingContainer

Specifica il contenitore di ricezione per il futuro Grab.

La stringa è consentita GetObject, ad eccezione della speciale my/backpack. Bridge.SetReceivingContainer assegna State.ReceivingContainer. L'elemento non viene trasferito da questa chiamata.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetReceivingContainer`.

#### 2. SetReceivingContainer

La stringa è consentita GetObject, ad eccezione della speciale my/backpack. Bridge.SetReceivingContainer assegna State.ReceivingContainer. L'elemento non viene trasferito da questa chiamata.

Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. Uno ID positivo non conferma di per sé che il contenitore sia caricato o accessibile al server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetReceivingContainer`.

#### 3. UnsetReceivingContainer

Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. Uno ID positivo non conferma di per sé che il contenitore sia caricato o accessibile al server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UnsetReceivingContainer`.

Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. Uno ID positivo non conferma di per sé che il contenitore sia caricato o accessibile al server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Specifica il contenitore di ricezione per il futuro Grab.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Specifica il contenitore di ricezione per il futuro Grab.

    # Specifica il contenitore di ricezione per il futuro Grab.
    UO.SetReceivingContainer("backpack")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Specifica il contenitore di ricezione per il futuro Grab.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Specifica il contenitore di ricezione per il futuro Grab.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # La stringa è consentita GetObject, ad eccezione della speciale my/backpack. Bridge.SetReceivingContainer
    # assegna State.ReceivingContainer. L'elemento non viene trasferito da questa chiamata.

    # La stringa è consentita GetObject, ad eccezione della speciale my/backpack. Bridge.SetReceivingContainer assegna State.ReceivingContainer. L'elemento non viene trasferito da questa chiamata.
    UO.SetReceivingContainer()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La stringa è consentita GetObject, ad eccezione della speciale my/backpack. Bridge.SetReceivingContainer assegna State.ReceivingContainer. L'elemento non viene trasferito da questa chiamata.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Specifica il contenitore di ricezione per il futuro Grab.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. ID positivo di per sé non lo è
    # conferma che il contenitore è caricato o accessibile al server.

    # Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. Uno ID positivo non conferma di per sé che il contenitore sia caricato o accessibile al server.
    Dim bag = UO.GetSerial("lastcontainer")
    If UO.IsContainer(bag) Then
        UO.SetReceivingContainer(bag)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Dopo aver ripulito, Grab utilizza uno zaino senza uno scopo esplicito. Uno ID positivo non conferma di per sé che il contenitore sia caricato o accessibile al server.

---

[ru](API-UO-SetReceivingContainer) · [en](API-UO-SetReceivingContainer-en) · [uk](API-UO-SetReceivingContainer-uk) · [de](API-UO-SetReceivingContainer-de) · [fr](API-UO-SetReceivingContainer-fr) · [it](API-UO-SetReceivingContainer-it) · [es](API-UO-SetReceivingContainer-es) · [zh-tw](API-UO-SetReceivingContainer-zh-tw) · [ja](API-UO-SetReceivingContainer-ja) · [ko](API-UO-SetReceivingContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
