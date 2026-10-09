# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.

## Sintassi esatta

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## Parametri

- `id` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `type` — Graphic/type del secondo articolo, Integer/hex/denominato type.
- `color` — Secondo soggetto hue opzionale; -1 è qualsiasi per impostazione predefinita.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Consente dal primo serial a GetObject; il secondo cerca FindType(type,color,1,-1,false). Se entrambi sono positivi, chiama bridge.WaitTargetObject(first,second). L'ordine degli obiettivi viene mantenuto.
- Se almeno un obiettivo manca/non è positivo - messaggio e CancelNextTarget, entrambi gli obiettivi non vengono impostati. La filiale non aggiorna TicksTarget e non utilizza l'articolo.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. WaitTargetObjectType

Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.

Consente dal primo serial a GetObject; il secondo cerca FindType(type,color,1,-1,false). Se entrambi sono positivi, chiama bridge.WaitTargetObject(first,second). L'ordine degli obiettivi viene mantenuto.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObjectType`.

#### 2. FindType

Consente dal primo serial a GetObject; il secondo cerca FindType(type,color,1,-1,false). Se entrambi sono positivi, chiama bridge.WaitTargetObject(first,second). L'ordine degli obiettivi viene mantenuto.

Se almeno un obiettivo manca/non è positivo - messaggio e CancelNextTarget, entrambi gli obiettivi non vengono impostati. La filiale non aggiorna TicksTarget e non utilizza l'articolo.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `FindType`.

#### 3. WaitTargetObject

Se almeno un obiettivo manca/non è positivo - messaggio e CancelNextTarget, entrambi gli obiettivi non vengono impostati. La filiale non aggiorna TicksTarget e non utilizza l'articolo.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

Se almeno un obiettivo manca/non è positivo - messaggio e CancelNextTarget, entrambi gli obiettivi non vengono impostati. La filiale non aggiorna TicksTarget e non utilizza l'articolo.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.

    # Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Consente dal primo serial a GetObject; il secondo cerca FindType(type,color,1,-1,false). Se entrambi
    # positivo, causa bridge.WaitTargetObject(first,second). L'ordine degli obiettivi viene mantenuto.

    # Consente dal primo serial a GetObject; il secondo cerca FindType(type,color,1,-1,false). Se entrambi sono positivi, chiama bridge.WaitTargetObject(first,second). L'ordine degli obiettivi viene mantenuto.
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Consente dal primo serial a GetObject; il secondo cerca FindType(type,color,1,-1,false). Se entrambi sono positivi, chiama bridge.WaitTargetObject(first,second). L'ordine degli obiettivi viene mantenuto.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Prepara due bersagli sequenziali: un oggetto dato e un oggetto trovato sul terreno.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Se almeno un target è mancante/non positivo: messaggio e CancelNextTarget, entrambi i target non lo sono
    # sono posizionati. Il ramo non aggiorna TicksTarget e non utilizza l'oggetto.

    # Se almeno un obiettivo manca/non è positivo - messaggio e CancelNextTarget, entrambi gli obiettivi non vengono impostati. La filiale non aggiorna TicksTarget e non utilizza l'articolo.
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Se almeno un obiettivo manca/non è positivo - messaggio e CancelNextTarget, entrambi gli obiettivi non vengono impostati. La filiale non aggiorna TicksTarget e non utilizza l'articolo.

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
