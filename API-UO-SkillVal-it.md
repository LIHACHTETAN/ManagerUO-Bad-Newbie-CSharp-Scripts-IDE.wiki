# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il valore dell'abilità legacy o la sua modalità/incremento.

## Sintassi esatta

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Parametri

- `variant` — Integer opzionale: 0 - valore effettivo (predefinito), 1 - valore base, 2 - aumento del valore base dalla prima lettura di questa abilità in runtime, 3 - modalità di blocco.
- `skillName` — Nome dal dizionario runtime skillNameToSkillId, per esempio "Mining". Ignora maiuscole/minuscole, ma non elimina spazi né sostituisce _. Il testo numerico non è un indice in questa funzione legacy; un nome sconosciuto produce un messaggio e 0.
- `skill` — Nome dal dizionario runtime skillNameToSkillId, per esempio "Mining". Ignora maiuscole/minuscole, ma non elimina spazi né sostituisce _. Il testo numerico non è un indice in questa funzione legacy; un nome sconosciuto produce un messaggio e 0.

## Restituisce

Integer: le varianti 0/1/2 usano decimi di punto (951 = 95.1); la variante 3 restituisce il blocco 0/1/2, oppure -1 senza personaggio/abilità. Nome o variante sconosciuto: 0. La variante 2 può essere negativa se base scende sotto il baseline conservato dal runtime, anche senza personaggio con base=0. Non è Boolean.

## Comportamento

- Prima di scegliere variant, viene preso SkillBaseVal e, se la competenza viene letta per la prima volta, viene salvato baseline. Pertanto, anche la lettura di variant=0/1/3 stabilisce il punto di partenza della crescita futura variant=2.
- Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. I valori GetSkillValue/GetSkillCurrentValue sono misurati con gli occhiali Decimal e hanno una scala diversa.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. SkillVal

Legge il valore dell'abilità legacy o la sua modalità/incremento.

Prima di scegliere variant, viene preso SkillBaseVal e, se la competenza viene letta per la prima volta, viene salvato baseline. Pertanto, anche la lettura di variant=0/1/3 stabilisce il punto di partenza della crescita futura variant=2.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SkillVal`.

#### 2. ConvertSkillName

Prima di scegliere variant, viene preso SkillBaseVal e, se la competenza viene letta per la prima volta, viene salvato baseline. Pertanto, anche la lettura di variant=0/1/3 stabilisce il punto di partenza della crescita futura variant=2.

Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. I valori GetSkillValue/GetSkillCurrentValue sono misurati con gli occhiali Decimal e hanno una scala diversa.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ConvertSkillName`.

#### 3. SkillVal

Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. I valori GetSkillValue/GetSkillCurrentValue sono misurati con gli occhiali Decimal e hanno una scala diversa.

Integer: le varianti 0/1/2 usano decimi di punto (951 = 95.1); la variante 3 restituisce il blocco 0/1/2, oppure -1 senza personaggio/abilità. Nome o variante sconosciuto: 0. La variante 2 può essere negativa se base scende sotto il baseline conservato dal runtime, anche senza personaggio con base=0. Non è Boolean.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SkillVal`.

#### 4. SkillBaseVal

Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. I valori GetSkillValue/GetSkillCurrentValue sono misurati con gli occhiali Decimal e hanno una scala diversa.

Integer: le varianti 0/1/2 usano decimi di punto (951 = 95.1); la variante 3 restituisce il blocco 0/1/2, oppure -1 senza personaggio/abilità. Nome o variante sconosciuto: 0. La variante 2 può essere negativa se base scende sotto il baseline conservato dal runtime, anche senza personaggio con base=0. Non è Boolean.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SkillBaseVal`.

#### 5. SkillLockVal

Nome dal dizionario runtime skillNameToSkillId, per esempio "Mining". Ignora maiuscole/minuscole, ma non elimina spazi né sostituisce _. Il testo numerico non è un indice in questa funzione legacy; un nome sconosciuto produce un messaggio e 0.

Integer: le varianti 0/1/2 usano decimi di punto (951 = 95.1); la variante 3 restituisce il blocco 0/1/2, oppure -1 senza personaggio/abilità. Nome o variante sconosciuto: 0. La variante 2 può essere negativa se base scende sotto il baseline conservato dal runtime, anche senza personaggio con base=0. Non è Boolean.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SkillLockVal`.

Integer: le varianti 0/1/2 usano decimi di punto (951 = 95.1); la variante 3 restituisce il blocco 0/1/2, oppure -1 senza personaggio/abilità. Nome o variante sconosciuto: 0. La variante 2 può essere negativa se base scende sotto il baseline conservato dal runtime, anche senza personaggio con base=0. Non è Boolean.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il valore dell'abilità legacy o la sua modalità/incremento.
#
# Integer: opzioni 0/1/2 - decimi interi di punto abilità (951 significa 95.1); opzione 3 - 0/1/2
# (crescita/diminuzione/blocco). L'abilità/opzione sconosciuta dà 0, quindi non è Boolean.

Sub Main()
    # Legge il valore dell'abilità legacy o la sua modalità/incremento.

    # Legge il valore dell'abilità legacy o la sua modalità/incremento.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il valore dell'abilità legacy o la sua modalità/incremento.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il valore dell'abilità legacy o la sua modalità/incremento.
#
# Integer: opzioni 0/1/2 - decimi interi di punto abilità (951 significa 95.1); opzione 3 - 0/1/2
# (crescita/diminuzione/blocco). L'abilità/opzione sconosciuta dà 0, quindi non è Boolean.

Sub Main()
    # Prima di scegliere variant, prendi SkillBaseVal e, se l'abilità viene letta per la prima volta, salva
    # baseline. Pertanto, anche la lettura di variant=0/1/3 stabilisce il punto di partenza della crescita futura
    # variant=2.

    # Prima di scegliere variant, viene preso SkillBaseVal e, se la competenza viene letta per la prima volta, viene salvato baseline. Pertanto, anche la lettura di variant=0/1/3 stabilisce il punto di partenza della crescita futura variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Prima di scegliere variant, viene preso SkillBaseVal e, se la competenza viene letta per la prima volta, viene salvato baseline. Pertanto, anche la lettura di variant=0/1/3 stabilisce il punto di partenza della crescita futura variant=2.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il valore dell'abilità legacy o la sua modalità/incremento.
#
# Integer: opzioni 0/1/2 - decimi interi di punto abilità (951 significa 95.1); opzione 3 - 0/1/2
# (crescita/diminuzione/blocco). L'abilità/opzione sconosciuta dà 0, quindi non è Boolean.

Sub Main()
    # Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. Valori
    # GetSkillValue/GetSkillCurrentValue vengono misurati con gli occhiali Decimal e hanno una scala diversa.

    # Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. I valori GetSkillValue/GetSkillCurrentValue sono misurati con gli occhiali Decimal e hanno una scala diversa.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Uno variant non valido visualizza un messaggio e restituisce 0, ma baseline potrebbe essere già stato creato. I valori GetSkillValue/GetSkillCurrentValue sono misurati con gli occhiali Decimal e hanno una scala diversa.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
