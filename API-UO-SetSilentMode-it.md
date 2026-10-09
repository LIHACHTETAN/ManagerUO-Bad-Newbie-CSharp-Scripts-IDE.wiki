# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Cambia la bandiera locale SilentMode runtime.

## Sintassi esatta

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Parametri

- `Value` — 0 si spegne; qualsiasi numero intero diverso da zero include.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.
- Nel host client normale, questi dati provengono da GetPersistentState del manager e sono condivisi da script/chat/macro dello stesso mondo/profilo, non privati di uno script. Un altro processo o un InjectionRuntimeState esplicitamente indipendente ha un altro stato. Caricare/pulire il profilo può sostituirlo; i serial salvati vanno verificati nel mondo caricato.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Cambia la bandiera locale SilentMode runtime.

Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `GumpLinesResult`.

Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.


## Esempi

### Chiamata diretta

```vb

Sub Main()
    # Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella
    # finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa.
    # L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

    UO.SetSilentMode(1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

### Opzione esplicita

```vb

Sub Main()
    # Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella
    # finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa.
    # L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

    UO.SetSilentMode(0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

### Funzione di aiuto completa

```vb

Sub Main()
    # Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella
    # finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa.
    # L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0, i risultati non vuoti di GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono anche mostrati nella finestra di testo, che si apre; con 1 questa visualizzazione aggiuntiva viene soppressa. L’array restituito non cambia. Gli altri Print, suoni e messaggi del server restano invariati.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
