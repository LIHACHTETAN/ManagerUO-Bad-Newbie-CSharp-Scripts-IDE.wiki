# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el valor de la habilidad legacy o su modo/aumento.

## Sintaxis exacta

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Parámetros

- `variant` — Integer opcional: 0 - valor efectivo (predeterminado), 1 - valor base, 2 - aumento en el valor base desde la primera lectura de esta habilidad en runtime, 3 - modo de bloqueo.
- `skillName` — Nombre del diccionario runtime skillNameToSkillId, por ejemplo "Mining". Ignora mayúsculas, pero no recorta espacios ni sustituye _. El texto numérico no es un índice en esta función legacy; un nombre desconocido produce un mensaje y 0.
- `skill` — Nombre del diccionario runtime skillNameToSkillId, por ejemplo "Mining". Ignora mayúsculas, pero no recorta espacios ni sustituye _. El texto numérico no es un índice en esta función legacy; un nombre desconocido produce un mensaje y 0.

## Devuelve

Integer: las variantes 0/1/2 usan décimas de punto (951 = 95.1); la variante 3 devuelve bloqueo 0/1/2, o -1 si falta personaje/habilidad. Nombre o variante desconocido: 0. La variante 2 puede ser negativa si base queda por debajo del baseline guardado en el runtime, también sin personaje con base=0. No es Boolean.

## Comportamiento

- Antes de elegir variant, se toma SkillBaseVal y, si se lee la habilidad por primera vez, se guarda baseline. Por lo tanto, incluso leer variant=0/1/3 establece el punto de partida del crecimiento futuro variant=2.
- Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SkillVal

Lee el valor de la habilidad legacy o su modo/aumento.

Antes de elegir variant, se toma SkillBaseVal y, si se lee la habilidad por primera vez, se guarda baseline. Por lo tanto, incluso leer variant=0/1/3 establece el punto de partida del crecimiento futuro variant=2.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SkillVal`.

#### 2. ConvertSkillName

Antes de elegir variant, se toma SkillBaseVal y, si se lee la habilidad por primera vez, se guarda baseline. Por lo tanto, incluso leer variant=0/1/3 establece el punto de partida del crecimiento futuro variant=2.

Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ConvertSkillName`.

#### 3. SkillVal

Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.

Integer: las variantes 0/1/2 usan décimas de punto (951 = 95.1); la variante 3 devuelve bloqueo 0/1/2, o -1 si falta personaje/habilidad. Nombre o variante desconocido: 0. La variante 2 puede ser negativa si base queda por debajo del baseline guardado en el runtime, también sin personaje con base=0. No es Boolean.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SkillVal`.

#### 4. SkillBaseVal

Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.

Integer: las variantes 0/1/2 usan décimas de punto (951 = 95.1); la variante 3 devuelve bloqueo 0/1/2, o -1 si falta personaje/habilidad. Nombre o variante desconocido: 0. La variante 2 puede ser negativa si base queda por debajo del baseline guardado en el runtime, también sin personaje con base=0. No es Boolean.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SkillBaseVal`.

#### 5. SkillLockVal

Nombre del diccionario runtime skillNameToSkillId, por ejemplo "Mining". Ignora mayúsculas, pero no recorta espacios ni sustituye _. El texto numérico no es un índice en esta función legacy; un nombre desconocido produce un mensaje y 0.

Integer: las variantes 0/1/2 usan décimas de punto (951 = 95.1); la variante 3 devuelve bloqueo 0/1/2, o -1 si falta personaje/habilidad. Nombre o variante desconocido: 0. La variante 2 puede ser negativa si base queda por debajo del baseline guardado en el runtime, también sin personaje con base=0. No es Boolean.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SkillLockVal`.

Integer: las variantes 0/1/2 usan décimas de punto (951 = 95.1); la variante 3 devuelve bloqueo 0/1/2, o -1 si falta personaje/habilidad. Nombre o variante desconocido: 0. La variante 2 puede ser negativa si base queda por debajo del baseline guardado en el runtime, también sin personaje con base=0. No es Boolean.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee el valor de la habilidad legacy o su modo/aumento.
#
# Integer: opciones 0/1/2 - décimas enteras de un punto de habilidad (951 significa 95.1); opción 3 - 0/1/2
# (crecimiento/disminución/bloqueo). La habilidad/opción desconocida da 0, por lo que no es Boolean.

Sub Main()
    # Lee el valor de la habilidad legacy o su modo/aumento.

    # Lee el valor de la habilidad legacy o su modo/aumento.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el valor de la habilidad legacy o su modo/aumento.

### Opción explícita

```vb
# Opción explícita
#
# Lee el valor de la habilidad legacy o su modo/aumento.
#
# Integer: opciones 0/1/2 - décimas enteras de un punto de habilidad (951 significa 95.1); opción 3 - 0/1/2
# (crecimiento/disminución/bloqueo). La habilidad/opción desconocida da 0, por lo que no es Boolean.

Sub Main()
    # Antes de elegir variant, tome SkillBaseVal y, si la habilidad se lee por primera vez, guarde
    # baseline. Por lo tanto, incluso leer variant=0/1/3 establece el punto de partida del crecimiento futuro.
    # variant=2.

    # Antes de elegir variant, se toma SkillBaseVal y, si se lee la habilidad por primera vez, se guarda baseline. Por lo tanto, incluso leer variant=0/1/3 establece el punto de partida del crecimiento futuro variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Antes de elegir variant, se toma SkillBaseVal y, si se lee la habilidad por primera vez, se guarda baseline. Por lo tanto, incluso leer variant=0/1/3 establece el punto de partida del crecimiento futuro variant=2.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee el valor de la habilidad legacy o su modo/aumento.
#
# Integer: opciones 0/1/2 - décimas enteras de un punto de habilidad (951 significa 95.1); opción 3 - 0/1/2
# (crecimiento/disminución/bloqueo). La habilidad/opción desconocida da 0, por lo que no es Boolean.

Sub Main()
    # Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Valores
    # GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.

    # Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Un variant no válido muestra un mensaje y muestra 0, pero es posible que baseline ya se haya creado. Los valores GetSkillValue/GetSkillCurrentValue se miden con gafas Decimal y tienen una escala diferente.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
