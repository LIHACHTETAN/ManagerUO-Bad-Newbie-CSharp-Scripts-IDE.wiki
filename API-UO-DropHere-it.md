# UO.DropHere

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.

## Sintassi esatta

```text
UO.DropHere(object:Any) -> Integer
```

## Parametri

- `object` — Serial di un elemento/carattere specifico: numero, hex/stringa decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; Controllare Exists prima di procedere.

## Restituisce

Integer 1 — la richiesta di trasferimento è stata accettata dal cliente; 0 - non completato. Questa non è serial o una conferma del server.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Un modulo è stato registrato esattamente con un argomento. Per parte dello stack, utilizzare Drop(item,count) o MoveItem.
- X/Y/Z vengono presi dal personaggio durante la chiamata. Non è richiesto DragItem precedente.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteLegacyManualAlias

Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio. Un modulo è stato registrato esattamente con un argomento. Per parte dello stack, utilizzare Drop(item,count) o MoveItem. X/Y/Z vengono presi dal personaggio durante la chiamata. Non è richiesto DragItem precedente.

```csharp
case "drophere":
                    if (arguments.Length > 0)
                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));
                    return InjectionValue.False;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

Risultato del comando esterno: Integer 1 - la richiesta di trasferimento è stata accettata dal client; 0 - non completato. Questa non è serial o una conferma del server.


## Esempi

### Lancia un oggetto conosciuto

```vb
# Lancia un oggetto conosciuto
#
# Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.
#
# Integer 1 — la richiesta di trasferimento è stata accettata dal cliente; 0 - non completato.
# Questa non è serial o una conferma del server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # object - serial, sostituire con reale.
    # L'intero stack viene trasferito al personaggio.

    # object - serial, sostituire con reale.
    VAR ok = UO.DropHere(0x40001234)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- object - serial, sostituire con reale.
- L'intero stack viene trasferito al personaggio.

### Usa il nome salvato

```vb
# Usa il nome salvato
#
# Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.
#
# Integer 1 — la richiesta di trasferimento è stata accettata dal cliente; 0 - non completato.
# Questa non è serial o una conferma del server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # loot è specificato tramite AddObject.
    # Exists controlla la disponibilità, non l'autorizzazione del server per la migrazione.

    # loot è specificato tramite AddObject.
    IF UO.Exists('loot') THEN
        VAR ok = UO.DropHere('loot')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- loot è specificato tramite AddObject.
- Exists controlla la disponibilità, non l'autorizzazione del server per la migrazione.

### Gestire il rifiuto del cliente

```vb
# Gestire il rifiuto del cliente
#
# Trasferisce l'intero oggetto/pila specificato a terra nel punto attuale del personaggio.
#
# Integer 1 — la richiesta di trasferimento è stata accettata dal cliente; 0 - non completato.
# Questa non è serial o una conferma del server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # ok — Integer 1/0.
    # Per confermare il risultato del server, controlla separatamente la posizione e il contenitore
    # dell'articolo.

    # ok — Integer 1/0.
    VAR ok = UO.DropHere('loot')
    IF ok = 0 THEN
        UO.Print('Drop request was not accepted')
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- ok — Integer 1/0.
- Per confermare il risultato del server, controlla separatamente la posizione e il contenitore dell'articolo.

---

[ru](API-UO-DropHere) · [en](API-UO-DropHere-en) · [uk](API-UO-DropHere-uk) · [de](API-UO-DropHere-de) · [fr](API-UO-DropHere-fr) · [it](API-UO-DropHere-it) · [es](API-UO-DropHere-es) · [zh-tw](API-UO-DropHere-zh-tw) · [ja](API-UO-DropHere-ja) · [ko](API-UO-DropHere-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
