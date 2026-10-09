# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Utilizza il carattere corrente, solitamente rivelando paperdoll.

## Sintassi esatta

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non esiste una lettura o pressione separata dell'elemento paperdoll; questa è una normale richiesta UseObject per self.
- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Utilizza il carattere corrente, solitamente rivelando paperdoll.

ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non esiste una lettura o pressione separata dell'elemento paperdoll; questa è una normale richiesta UseObject per self.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non esiste una lettura o pressione separata dell'elemento paperdoll; questa è una normale richiesta UseObject per self.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Utilizza il carattere corrente, solitamente rivelando paperdoll.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Utilizza il carattere corrente, solitamente rivelando paperdoll.

    # Utilizza il carattere corrente, solitamente rivelando paperdoll.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Utilizza il carattere corrente, solitamente rivelando paperdoll.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Utilizza il carattere corrente, solitamente rivelando paperdoll.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Nessuna lettura separata
    # oppure premendo l'elemento paperdoll; questa è una normale richiesta UseObject per self.

    # ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non esiste una lettura o pressione separata dell'elemento paperdoll; questa è una normale richiesta UseObject per self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility chiama bridge.UseObject(bridge.Self). Non esiste una lettura o pressione separata dell'elemento paperdoll; questa è una normale richiesta UseObject per self.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Utilizza il carattere corrente, solitamente rivelando paperdoll.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che la richiesta sia stata completata
    # servitore.

    # Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Negli esempi, WAIT specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
