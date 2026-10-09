# UO.Poison

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.

## Sintassi esatta

```text
UO.Poison() -> Unit
UO.Poison(target:Any) -> Unit
```

## Parametri

- `target` — Alias serial/destinazione opzionale. Nessun argomento: solo UseSkill("Poisoning"). Con argomento: UseSkillAtTarget("Poisoning", target).

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Il comando legacy registrato non è la resistenza all'avvelenamento getter o lo stato dell'avvelenamento. Il ramo chiama l'abilità e la scarta 1/0.
- In una forma con un goal, UseSkillAtTarget controlla un serial positivo, prepara il goal prima di richiedere l'abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.

Il comando legacy registrato non è la resistenza all'avvelenamento getter o lo stato dell'avvelenamento. Il ramo chiama l'abilità e la scarta 1/0.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. UseSkillAtTarget

Il comando legacy registrato non è la resistenza all'avvelenamento getter o lo stato dell'avvelenamento. Il ramo chiama l'abilità e la scarta 1/0.

In una forma con un goal, UseSkillAtTarget controlla un serial positivo, prepara il goal prima di richiedere l'abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UseSkillAtTarget`.

#### 3. UseSkillCore

In una forma con un goal, UseSkillAtTarget controlla un serial positivo, prepara il goal prima di richiedere l'abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `UseSkillCore`.

In una forma con un goal, UseSkillAtTarget controlla un serial positivo, prepara il goal prima di richiedere l'abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.

    # Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.
    UO.Poison()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il comando legacy registrato non è la resistenza o lo stato dell'avvelenamento getter
    # avvelenamento Il ramo richiama l'abilità e la scarta 1/0.

    # Il comando legacy registrato non è la resistenza all'avvelenamento getter o lo stato dell'avvelenamento. Il ramo chiama l'abilità e la scarta 1/0.
    If UO.Exists("lasttarget") Then
        UO.Poison("lasttarget")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il comando legacy registrato non è la resistenza all'avvelenamento getter o lo stato dell'avvelenamento. Il ramo chiama l'abilità e la scarta 1/0.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Usa l'abilità Poisoning, se necessario, su un determinato bersaglio.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Nel modulo con il goal UseSkillAtTarget controlla il positivo serial, prepara il goal prima della richiesta
    # abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.

    # In una forma con un goal, UseSkillAtTarget controlla un serial positivo, prepara il goal prima di richiedere l'abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Poison(id)
        UO.Print(UO.Waiting())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- In una forma con un goal, UseSkillAtTarget controlla un serial positivo, prepara il goal prima di richiedere l'abilità; se l'abilità non viene accettata, annulla target. L'avvelenamento del bersaglio da parte del server non è garantito.

---

[ru](API-UO-Poison) · [en](API-UO-Poison-en) · [uk](API-UO-Poison-uk) · [de](API-UO-Poison-de) · [fr](API-UO-Poison-fr) · [it](API-UO-Poison-it) · [es](API-UO-Poison-es) · [zh-tw](API-UO-Poison-zh-tw) · [ja](API-UO-Poison-ja) · [ko](API-UO-Poison-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
