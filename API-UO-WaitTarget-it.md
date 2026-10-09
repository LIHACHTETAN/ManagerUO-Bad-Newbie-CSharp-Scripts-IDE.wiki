# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.

## Sintassi esatta

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Parametri

- `target` — Viene impostato direttamente uno serial/alias risolto positivamente, gli altri parametri vengono ignorati. 0 o -1 abilita la ricerca; un altro numerico sentinel cancella il target successivo.
- `type` — graphic/type opzionale o maschera tipo; -1 senza limitazioni. I tipi con nome sono consentiti da ResolveType/ParseTypeMask.
- `color` — hue opzionale: -1 o 0xFFFF senza limitazioni.
- `distance` — Distanza massima opzionale nelle celle; predefinito GetFindDistance. L'analisi di ResolveCompactDistance consente valori speciali in base all'impostazione di ricerca.
- `notoriety` — Numero/maschera opzionale notoriety. Una maschera non vuota limita i candidati a Mobile; senza di essa vengono considerati mobiles e world items.
- `nearest` — Boolean opzionale, TRUE predefinito: ordina per distanza, quindi serial.
- `maxZ` — Massimo opzionale abs(Z-selfZ), predefinito GetFindVertical.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Durante la ricerca, esclude self, serial=0, ignore normale list e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.
- La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre target e non attende che il server lo elabori.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. CompactWaitTarget

Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.

Durante la ricerca, esclude self, serial=0, ignore normale list e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

Durante la ricerca, esclude self, serial=0, ignore normale list e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.

La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre target e non attende che il server lo elabori.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre target e non attende che il server lo elabori.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `WaitTargetObject`.

La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre target e non attende che il server lo elabori.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.

    # Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.
    UO.WaitTarget("self")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Durante la ricerca, esclude self, serial=0, ignore normale list e i filtri selezionati con nome type;
    # i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.

    # Durante la ricerca, esclude self, serial=0, ignore normale list e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Durante la ricerca, esclude self, serial=0, ignore normale list e i filtri selezionati con nome type; i duplicati vengono rimossi. Il positivo diretto serial non supera questi filtri.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Posiziona serial nella coda della successiva richiesta target o seleziona un target utilizzando i filtri.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido - messaggio e
    # CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. Se stesso
    # WaitTarget non utilizza l'elemento, non apre target e non attende che il server lo elabori.

    # La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre target e non attende che il server lo elabori.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- La ricerca legge solo gli oggetti caricati. Nessuna corrispondenza/sentinel non valido: messaggio e CancelNextTarget. Una selezione riuscita richiama WaitTargetObject e aggiorna TicksTarget. WaitTarget stesso non utilizza l'elemento, non apre target e non attende che il server lo elabori.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
