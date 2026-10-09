# remain

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Controlla un'azione memorizzata dal logger SetRec per UseRec.

## Sintassi esatta

```text
remain() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean: 1 - la stringa dell'azione salvata non è vuota, 0 - non è presente alcun record. Non si tratta del contatore della coda, del numero di riproduzioni rimanenti o del tempo. La chiamata a UseRec non consuma un record: dopo aver chiamato remain, rimane 1.

## Comportamento

- SetRec cancella la voce precedente e abilita l'acquisizione del successivo comando legacy supportato. Dopo una cattura, la registrazione viene disabilitata; Il nome e gli argomenti digitati dell'azione vengono conservati.
- remain legge solo la presenza di un record. Non c'è un nome separato UO.Remain nella directory: chiama remain().

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. Remain

Controlla un'azione memorizzata dal logger SetRec per UseRec. SetRec cancella la voce precedente e abilita l'acquisizione del successivo comando legacy supportato. Dopo una cattura, la registrazione viene disabilitata; Il nome e gli argomenti digitati dell'azione vengono conservati. remain legge solo la presenza di un record. Non c'è un nome separato UO.Remain nella directory: chiama remain().

```csharp
public int Remain() => UO.RecordedActionRemain();
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; funzione `Remain`.

Risultato del comando esterno: Integer Boolean: 1 - la riga dell'azione salvata non è vuota, 0 - non è presente alcun record. Non si tratta del contatore della coda, del numero di riproduzioni rimanenti o del tempo. La chiamata a UseRec non consuma un record: dopo aver chiamato remain, rimane 1.


## Esempi

### Visualizza la disponibilità

```vb
# Visualizza la disponibilità
#
# Controlla un'azione memorizzata dal logger SetRec per UseRec.
#
# Integer Boolean: 1 - la stringa dell'azione salvata non è vuota, 0 - non è presente alcun
# record. Non si tratta del contatore della coda, del numero di riproduzioni rimanenti o del
# tempo. La chiamata a UseRec non consuma un record: dopo aver chiamato remain, rimane 1.

SUB Main()
    # Non ci sono argomenti; viene controllata l'azione salvata di questo runtime.
    # 1 indica un record non vuoto, 0 indica la sua assenza.

    # Non ci sono argomenti; viene controllata l'azione salvata di questo runtime.
    VAR available = remain()
    UO.Print('Recording available 1/0: ' + STR(available))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; viene controllata l'azione salvata di questo runtime.
- 1 indica un record non vuoto, 0 indica la sua assenza.

### Registra e ripeti l'impostazione del nome dell'oggetto locale

```vb
# Registra e ripeti l'impostazione del nome dell'oggetto locale
#
# Controlla un'azione memorizzata dal logger SetRec per UseRec.
#
# Integer Boolean: 1 - la stringa dell'azione salvata non è vuota, 0 - non è presente alcun
# record. Non si tratta del contatore della coda, del numero di riproduzioni rimanenti o del
# tempo. La chiamata a UseRec non consuma un record: dopo aver chiamato remain, rimane 1.

SUB Main()
    # SetRec cancella prima la vecchia azione. Il successivo SetDefault viene salvato con il nome
    # saved_bag e l'argomento backpack.
    # UseRec ripete lo SetDefault salvato. La registrazione rimane disponibile; Non si tratta di un
    # trasferimento di oggetti.

    # SetRec cancella prima la vecchia azione. Il successivo SetDefault viene salvato con il nome saved_bag e l'argomento backpack.
    UO.SetRec()
    UO.SetDefault('saved_bag', 'backpack')
    IF remain() = 1 THEN
        UO.UseRec()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- SetRec cancella prima la vecchia azione. Il successivo SetDefault viene salvato con il nome saved_bag e l'argomento backpack.
- UseRec ripete lo SetDefault salvato. La registrazione rimane disponibile; Non si tratta di un trasferimento di oggetti.

### Reimposta il record e controlla lo stato prima dell'acquisizione

```vb
# Reimposta il record e controlla lo stato prima dell'acquisizione
#
# Controlla un'azione memorizzata dal logger SetRec per UseRec.
#
# Integer Boolean: 1 - la stringa dell'azione salvata non è vuota, 0 - non è presente alcun
# record. Non si tratta del contatore della coda, del numero di riproduzioni rimanenti o del
# tempo. La chiamata a UseRec non consuma un record: dopo aver chiamato remain, rimane 1.

SUB Main()
    # Immediatamente dopo SetRec la riga di introduzione è vuota.
    # available riceve 0. Il registratore rimane acceso fino al successivo comando legacy
    # compatibile; La lettura stessa di remain non scrive nulla.

    # Immediatamente dopo SetRec la riga di introduzione è vuota.
    UO.SetRec()
    VAR available = remain()
    UO.Print(STR(available))
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Immediatamente dopo SetRec la riga di introduzione è vuota.
- available riceve 0. Il registratore rimane acceso fino al successivo comando legacy compatibile; La lettura stessa di remain non scrive nulla.

---

[ru](API-remain) · [en](API-remain-en) · [uk](API-remain-uk) · [de](API-remain-de) · [fr](API-remain-fr) · [it](API-remain-it) · [es](API-remain-es) · [zh-tw](API-remain-zh-tw) · [ja](API-remain-ja) · [ko](API-remain-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
