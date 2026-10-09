# UO.TicksSpell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la marca guardada TicksSpell.

## Sintaxis exacta

```text
UO.TicksSpell() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0: la marca aún no se ha fijado o el evento ocurrió en la primera décima de segundo; No son milisegundos ni tiempo calendario.

## Comportamiento

- Devuelve el campo ticksSpell. Se actualiza mediante el Cast/CastAtTarget aceptado exitosamente; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.
- UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TicksSpell

Lee la marca guardada TicksSpell.

Devuelve el campo ticksSpell. Se actualiza mediante el Cast/CastAtTarget aceptado exitosamente; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TicksSpell`.

#### 2. Timer

Devuelve el campo ticksSpell. Se actualiza mediante el Cast/CastAtTarget aceptado exitosamente; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0: la marca aún no se ha fijado o el evento ocurrió en la primera décima de segundo; No son milisegundos ni tiempo calendario.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Timer`.

UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee la marca guardada TicksSpell.
#
# Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0 - aún no marcado
# establecido o el evento ocurrió en la primera décima de segundo; Esto no es milisegundos ni calendario.
# tiempo.

Sub Main()
    # Lee la marca guardada TicksSpell.

    # Lee la marca guardada TicksSpell.
    Dim stamp = UO.TicksSpell()
    UO.Print(stamp)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee la marca guardada TicksSpell.

### Opción explícita

```vb
# Opción explícita
#
# Lee la marca guardada TicksSpell.
#
# Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0 - aún no marcado
# establecido o el evento ocurrió en la primera décima de segundo; Esto no es milisegundos ni calendario.
# tiempo.

Sub Main()
    # Devuelve el campo ticksSpell. Se actualiza mediante el Cast/CastAtTarget aceptado exitosamente; que no es
    # Monitoreo automático de todas las acciones manuales/servidor. El comando en sí no cambia la marca.

    # Devuelve el campo ticksSpell. Se actualiza mediante el Cast/CastAtTarget aceptado exitosamente; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.
    Dim stamp = UO.TicksSpell()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Devuelve el campo ticksSpell. Se actualiza mediante el Cast/CastAtTarget aceptado exitosamente; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee la marca guardada TicksSpell.
#
# Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0 - aún no marcado
# establecido o el evento ocurrió en la primera décima de segundo; Esto no es milisegundos ni calendario.
# tiempo.

Sub Main()
    # UO.Timer() - la marca calcula la edad en décimas de segundo. No hay marcas entre diferentes runtime
    # se comparan.

    # UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.
    Dim before = UO.TicksSpell()
    UO.Wait(250)
    Dim after = UO.TicksSpell()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-TicksSpell) · [en](API-UO-TicksSpell-en) · [uk](API-UO-TicksSpell-uk) · [de](API-UO-TicksSpell-de) · [fr](API-UO-TicksSpell-fr) · [it](API-UO-TicksSpell-it) · [es](API-UO-TicksSpell-es) · [zh-tw](API-UO-TicksSpell-zh-tw) · [ja](API-UO-TicksSpell-ja) · [ko](API-UO-TicksSpell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
