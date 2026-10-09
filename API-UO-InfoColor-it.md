# UO.InfoColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa l'oggetto conosciuto hue.

## Sintassi esatta

```text
UO.InfoColor() -> Unit
UO.InfoColor(object:Any) -> Unit
```

## Parametri

- `object` — Opzionale serial/alias. Senza discutere: bridge.LastTarget, non self.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias legge bridge.GetColor, formatta 0x da X4 e emette tramite SystemMessage. Per il valore Integer utilizzare GetColor; il risultato di questo comando non restituisce hue.
- Il colore locale è leggibile; un oggetto sconosciuto attribuisce il valore GetColor secondo le regole bridge (normalmente 0). Zero hue di per sé non dimostra l'assenza di un oggetto.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Stampa l'oggetto conosciuto hue.

ExecuteLegacyManualAlias legge bridge.GetColor, formatta 0x da X4 e emette tramite SystemMessage. Per il valore Integer utilizzare GetColor; il risultato di questo comando non restituisce hue.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. GetColor

ExecuteLegacyManualAlias legge bridge.GetColor, formatta 0x da X4 e emette tramite SystemMessage. Per il valore Integer utilizzare GetColor; il risultato di questo comando non restituisce hue.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `GetColor`.

Il colore locale è leggibile; un oggetto sconosciuto attribuisce il valore GetColor secondo le regole bridge (normalmente 0). Zero hue di per sé non dimostra l'assenza di un oggetto.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Stampa l'oggetto conosciuto hue.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Stampa l'oggetto conosciuto hue.

    # Stampa l'oggetto conosciuto hue.
    UO.InfoColor()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Stampa l'oggetto conosciuto hue.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Stampa l'oggetto conosciuto hue.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias legge bridge.GetColor, formatta 0x da X4 ed emette tramite
    # SystemMessage. Per il valore Integer utilizzare GetColor; questo comando non restituisce il risultato
    # hue.

    # ExecuteLegacyManualAlias legge bridge.GetColor, formatta 0x da X4 e emette tramite SystemMessage. Per il valore Integer utilizzare GetColor; il risultato di questo comando non restituisce hue.
    UO.InfoColor("self")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias legge bridge.GetColor, formatta 0x da X4 e emette tramite SystemMessage. Per il valore Integer utilizzare GetColor; il risultato di questo comando non restituisce hue.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Stampa l'oggetto conosciuto hue.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il colore locale è leggibile; un oggetto sconosciuto dà il valore GetColor secondo le regole bridge (solitamente
    # 0). Zero hue di per sé non dimostra l'assenza di un oggetto.

    # Il colore locale è leggibile; un oggetto sconosciuto attribuisce il valore GetColor secondo le regole bridge (normalmente 0). Zero hue di per sé non dimostra l'assenza di un oggetto.
    If UO.Exists("lasttarget") Then
        UO.InfoColor("lasttarget")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il colore locale è leggibile; un oggetto sconosciuto attribuisce il valore GetColor secondo le regole bridge (normalmente 0). Zero hue di per sé non dimostra l'assenza di un oggetto.

---

[ru](API-UO-InfoColor) · [en](API-UO-InfoColor-en) · [uk](API-UO-InfoColor-uk) · [de](API-UO-InfoColor-de) · [fr](API-UO-InfoColor-fr) · [it](API-UO-InfoColor-it) · [es](API-UO-InfoColor-es) · [zh-tw](API-UO-InfoColor-zh-tw) · [ja](API-UO-InfoColor-ja) · [ko](API-UO-InfoColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
