# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara la registrazione del successivo comando legacy UO.

## Sintassi esatta

```text
UO.SetRec() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias cancella state.RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso legacy-dispatcher, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.
- Questo non registra tutte le azioni del mouse, eventuali UO getters o eventi del server. Ripete solo un comando di uno legacy-dispatcher supportato. Il vecchio salvataggio viene cancellato immediatamente.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.
- La registrazione conserva i tipi Integer, Decimal, String, Array ricorsivo e Unit. Gli altri Object diventano testo ToString; la loro identità di oggetto/handle non viene ripristinata durante la ripetizione.
- RecordedAction è condiviso nel profilo, ma recordNextLegacyAction/replayingLegacyAction sono privati di questa istanza InjectionApiUO. Solo essa registra la propria prossima chiamata legacy. Un altro script può cancellare/ripetere la registrazione condivisa senza consumare il suo flag di attesa.
- È registrato solo SetRec() senza argomenti. Cancella subito RecordedAction: remain() restituisce 0 finché questa istanza non registra un’azione legacy successiva. Preparare la registrazione non crea un’azione salvata. remain() legge senza consumare il flag.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Prepara la registrazione del successivo comando legacy UO.

ExecuteLegacyManualAlias cancella state.RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso legacy-dispatcher, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias cancella state.RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso legacy-dispatcher, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

La registrazione conserva i tipi Integer, Decimal, String, Array ricorsivo e Unit. Gli altri Object diventano testo ToString; la loro identità di oggetto/handle non viene ripristinata durante la ripetizione.

La registrazione conserva i tipi Integer, Decimal, String, Array ricorsivo e Unit. Gli altri Object diventano testo ToString; la loro identità di oggetto/handle non viene ripristinata durante la ripetizione.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SerializeRecordedValue`.

#### 4. RecordedActionRemain

È registrato solo SetRec() senza argomenti. Cancella subito RecordedAction: remain() restituisce 0 finché questa istanza non registra un’azione legacy successiva. Preparare la registrazione non crea un’azione salvata. remain() legge senza consumare il flag.

È registrato solo SetRec() senza argomenti. Cancella subito RecordedAction: remain() restituisce 0 finché questa istanza non registra un’azione legacy successiva. Preparare la registrazione non crea un’azione salvata. remain() legge senza consumare il flag.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `RecordedActionRemain`.

Questo non registra tutte le azioni del mouse, eventuali UO getters o eventi del server. Ripete solo un comando di uno legacy-dispatcher supportato. Il vecchio salvataggio viene cancellato immediatamente.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Prepara la registrazione del successivo comando legacy UO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Prepara la registrazione del successivo comando legacy UO.

    # Prepara la registrazione del successivo comando legacy UO.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prepara la registrazione del successivo comando legacy UO.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Prepara la registrazione del successivo comando legacy UO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias cancella state.RecordedAction e imposta recordNextLegacyAction=true.
    # La chiamata successiva allo stesso legacy-dispatcher, eccetto SetRec/UseRec, serializza il nome e gli argomenti a
    # esegue il comando, quindi cancella il flag.

    # ExecuteLegacyManualAlias cancella state.RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso legacy-dispatcher, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias cancella state.RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso legacy-dispatcher, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Prepara la registrazione del successivo comando legacy UO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Questo non registra tutte le azioni del mouse, eventuali UO getters o eventi del server. Solo ripetizioni
    # un comando supportato da legacy-dispatcher. Il vecchio salvataggio viene cancellato immediatamente.

    # Questo non registra tutte le azioni del mouse, eventuali UO getters o eventi del server. Ripete solo un comando di uno legacy-dispatcher supportato. Il vecchio salvataggio viene cancellato immediatamente.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questo non registra tutte le azioni del mouse, eventuali UO getters o eventi del server. Ripete solo un comando di uno legacy-dispatcher supportato. Il vecchio salvataggio viene cancellato immediatamente.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
