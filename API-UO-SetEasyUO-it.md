# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Scrive un valore stringa in Windows registry EasyUO.

## Sintassi esatta

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Parametri

- `number` — Numero del valore Integer, formattato decimal senza prefisso *.
- `value` — SMS tramite ToString; salvato come trasmesso.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Su Windows apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,value,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e non lo registra.
- Questa è una voce permanente esterna per registry dell'utente corrente, non scoped global runtime e non gioco serial. Gli errori di accesso a registry non vengono nascosti da questa funzione.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SetEasyUO

Scrive un valore stringa in Windows registry EasyUO.

Su Windows apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,value,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e non lo registra.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetEasyUO`.

#### 2. SetEasyUO

Su Windows apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,value,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e non lo registra.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetEasyUO`.

Questa è una voce permanente esterna per registry dell'utente corrente, non scoped global runtime e non gioco serial. Gli errori di accesso a registry non vengono nascosti da questa funzione.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Scrive un valore stringa in Windows registry EasyUO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Scrive un valore stringa in Windows registry EasyUO.

    # Scrive un valore stringa in Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Scrive un valore stringa in Windows registry EasyUO.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Scrive un valore stringa in Windows registry EasyUO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Su Windows apre/crea HKCU\Software\EasyUO con permesso di scrittura,
    # SetValue(decimalNumber,value,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e no
    # scrive.

    # Su Windows apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,value,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e non lo registra.
    UO.SetEasyUO(9001, "")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Su Windows apre/crea HKCU\Software\EasyUO con permesso di scrittura, SetValue(decimalNumber,value,RegistryValueKind.String). Su altri sistemi operativi visualizza un messaggio e non lo registra.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Scrive un valore stringa in Windows registry EasyUO.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Questa è una voce permanente esterna in registry dell'utente corrente, non scoped global runtime e non
    # gioco serial. Gli errori di accesso a registry non vengono nascosti da questa funzione.

    # Questa è una voce permanente esterna per registry dell'utente corrente, non scoped global runtime e non gioco serial. Gli errori di accesso a registry non vengono nascosti da questa funzione.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questa è una voce permanente esterna per registry dell'utente corrente, non scoped global runtime e non gioco serial. Gli errori di accesso a registry non vengono nascosti da questa funzione.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
