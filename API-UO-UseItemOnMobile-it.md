# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Prepara il bersaglio del personaggio e usa l'oggetto.

## Sintassi esatta

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## Parametri

- `ItemSerial` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `TargetSerial` — Oggetto Serial/ID: Integer, stringa numerica/hex o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteClientApiCompatibility chiama prima bridge.WaitTargetObject(TargetSerial), poi bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate dirette bridge non aggiornano runtime TicksTarget/TicksUse.
- Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparare il bersaglio prima dell'uso impedisce di perdere uno target che arriva rapidamente, ma il server determina comunque la validità dell'azione.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Prepara il bersaglio del personaggio e usa l'oggetto.

ExecuteClientApiCompatibility chiama prima bridge.WaitTargetObject(TargetSerial), poi bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate dirette bridge non aggiornano runtime TicksTarget/TicksUse.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility chiama prima bridge.WaitTargetObject(TargetSerial), poi bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate dirette bridge non aggiornano runtime TicksTarget/TicksUse.

Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparare il bersaglio prima dell'uso impedisce di perdere uno target che arriva rapidamente, ma il server determina comunque la validità dell'azione.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `WaitTargetObject`.

#### 3. UseObject

Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparare il bersaglio prima dell'uso impedisce di perdere uno target che arriva rapidamente, ma il server determina comunque la validità dell'azione.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UseObject`.

Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparare il bersaglio prima dell'uso impedisce di perdere uno target che arriva rapidamente, ma il server determina comunque la validità dell'azione.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Prepara il bersaglio del personaggio e usa l'oggetto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Prepara il bersaglio del personaggio e usa l'oggetto.

    # Prepara il bersaglio del personaggio e usa l'oggetto.
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prepara il bersaglio del personaggio e usa l'oggetto.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Prepara il bersaglio del personaggio e usa l'oggetto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteClientApiCompatibility chiama prima bridge.WaitTargetObject(TargetSerial), poi
    # bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate dirette bridge non lo sono
    # aggiornare runtime TicksTarget/TicksUse.

    # ExecuteClientApiCompatibility chiama prima bridge.WaitTargetObject(TargetSerial), poi bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate dirette bridge non aggiornano runtime TicksTarget/TicksUse.
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteClientApiCompatibility chiama prima bridge.WaitTargetObject(TargetSerial), poi bridge.UseObject(ItemSerial). Gli argomenti non vengono scambiati. Queste chiamate dirette bridge non aggiornano runtime TicksTarget/TicksUse.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Prepara il bersaglio del personaggio e usa l'oggetto.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparazione del bersaglio prima dell'uso
    # impedisce il passaggio di uno target arrivato rapidamente, ma il server ne determina comunque la validità
    # azioni.

    # Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparare il bersaglio prima dell'uso impedisce di perdere uno target che arriva rapidamente, ma il server determina comunque la validità dell'azione.
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non controlla il tipo di destinazione/oggetto e non attende cursor. Preparare il bersaglio prima dell'uso impedisce di perdere uno target che arriva rapidamente, ma il server determina comunque la validità dell'azione.

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
