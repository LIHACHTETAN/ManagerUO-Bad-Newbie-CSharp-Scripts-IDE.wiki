# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ripete il comando legacy salvato UO.

## Sintassi esatta

```text
UO.UseRec() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti typed. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.
- Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato da finally, anche in caso di errore. La voce non viene cancellata dopo la ripetizione: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.
- La registrazione conserva i tipi Integer, Decimal, String, Array ricorsivo e Unit. Gli altri Object diventano testo ToString; la loro identità di oggetto/handle non viene ripristinata durante la ripetizione.
- RecordedAction è condiviso nel profilo, ma recordNextLegacyAction/replayingLegacyAction sono privati di questa istanza InjectionApiUO. Solo essa registra la propria prossima chiamata legacy. Un altro script può cancellare/ripetere la registrazione condivisa senza consumare il suo flag di attesa.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Ripete il comando legacy salvato UO.

TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti typed. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti typed. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

La registrazione conserva i tipi Integer, Decimal, String, Array ricorsivo e Unit. Gli altri Object diventano testo ToString; la loro identità di oggetto/handle non viene ripristinata durante la ripetizione.

La registrazione conserva i tipi Integer, Decimal, String, Array ricorsivo e Unit. Gli altri Object diventano testo ToString; la loro identità di oggetto/handle non viene ripristinata durante la ripetizione.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SerializeRecordedValue`.

Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato da finally, anche in caso di errore. La voce non viene cancellata dopo la ripetizione: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Ripete il comando legacy salvato UO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Ripete il comando legacy salvato UO.

    # Ripete il comando legacy salvato UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ripete il comando legacy salvato UO.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Ripete il comando legacy salvato UO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti typed. No/errato
    # voce: messaggio locale, nessuna azione. Una voce valida chiama
    # ExecuteLegacyManualAlias con nome e argomenti salvati.

    # TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti typed. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti typed. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Ripete il comando legacy salvato UO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato da finally, anche
    # in caso di errore. Dopo la ripetizione la voce non viene cancellata: UseRec può essere richiamato nuovamente. Nomi/serial
    # vengono risolti in base ai tipi salvati e al mondo attuale.

    # Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato da finally, anche in caso di errore. La voce non viene cancellata dopo la ripetizione: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato da finally, anche in caso di errore. La voce non viene cancellata dopo la ripetizione: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
