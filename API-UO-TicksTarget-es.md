# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la última marca de tiempo de aprovisionamiento del objetivo a través de WaitTargetObject/WaitTargetTile y sus shells de llamada.

## Sintaxis exacta

```text
UO.TicksTarget() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el lanzamiento de runtime. Antes de la primera preparación de este tipo: 0. Esta es una marca, no una duración de espera, ni un milisegundo, ni un objetivo ID.

## Comportamiento

- Inmediato TargetToObject/TargetToTile/TargetToXYZ no preparan la cola y no actualizan esta marca.
- Algunos comandos de búsqueda envían la respuesta directamente a través de bridge; TicksTarget no es la hora universal de ningún cambio target.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TicksTarget

Lee la última marca de tiempo de aprovisionamiento del objetivo a través de WaitTargetObject/WaitTargetTile y sus shells de llamada.

Formularios registrados:
```text
UO.TicksTarget() -> Integer
```

Inmediato TargetToObject/TargetToTile/TargetToXYZ no preparan la cola y no actualizan esta marca.

Fragmento probado C#:
```csharp
public int TicksTarget() => ticksTarget;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TicksTarget`.

Integer: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el lanzamiento de runtime. Antes de la primera preparación de este tipo: 0. Esta es una marca, no una duración de espera, ni un milisegundo, ni un objetivo ID.


## Ejemplos

### Recuerda el momento de preparación.

```vb
# Recuerda el momento de preparación.
#
# Lee la marca de tiempo de la última preparación del objetivo a través de WaitTargetObject/WaitTargetTile y su
# llamando conchas.
#
# Integer: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el lanzamiento de runtime.
# Antes de la primera preparación de este tipo: 0. Esto es una marca, no un tiempo de espera, ni milisegundos, ni ID.
# metas.

SUB Main()
    # No hay argumentos; WaitTargetSelf actualiza la elevación.
    # stamp se mide en décimas de segundo.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; WaitTargetSelf actualiza la elevación.
- stamp se mide en décimas de segundo.

### Calcular el tiempo transcurrido

```vb
# Calcular el tiempo transcurrido
#
# Lee la marca de tiempo de la última preparación del objetivo a través de WaitTargetObject/WaitTargetTile y su
# llamando conchas.
#
# Integer: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el lanzamiento de runtime.
# Antes de la primera preparación de este tipo: 0. Esto es una marca, no un tiempo de espera, ni milisegundos, ni ID.
# metas.

SUB Main()
    # WAIT=250 milisegundos.
    # Debido a la discreción de la marca elapsed, normalmente es 2 o 3, y no 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT=250 milisegundos.
- Debido a la discreción de la marca elapsed, normalmente es 2 o 3, y no 250.

### Asegure el mismo tiempo para el serial numérico

```vb
# Asegure el mismo tiempo para el serial numérico
#
# Lee la marca de tiempo de la última preparación del objetivo a través de WaitTargetObject/WaitTargetTile y su
# llamando conchas.
#
# Integer: el valor de UO.Timer en el momento de la preparación, en décimas de segundo desde el lanzamiento de runtime.
# Antes de la primera preparación de este tipo: 0. Esto es una marca, no un tiempo de espera, ni milisegundos, ni ID.
# metas.

SUB Main()
    # selfId - Integer serial de tu personaje.
    # La forma numérica actualiza la marca como la forma de cadena; TicksTarget no tiene parámetros.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- selfId - Integer serial de tu personaje.
- La forma numérica actualiza la marca como la forma de cadena; TicksTarget no tiene parámetros.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
