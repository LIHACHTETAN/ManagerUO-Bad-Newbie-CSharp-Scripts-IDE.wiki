# UO.TicksAnim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la marca guardada TicksAnim.

## Sintaxis exacta

```text
UO.TicksAnim() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0: la marca aún no se ha fijado o el evento ocurrió en la primera décima de segundo; No son milisegundos ni tiempo calendario.

## Comportamiento

- Devuelve el campo ticksAnim. Se actualiza mediante Morph o el resultado distinto de cero de Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.
- UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TicksAnim

Lee la marca guardada TicksAnim.

Devuelve el campo ticksAnim. Se actualiza mediante Morph o el resultado distinto de cero de Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TicksAnim`.

#### 2. Timer

Devuelve el campo ticksAnim. Se actualiza mediante Morph o el resultado distinto de cero de Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0: la marca aún no se ha fijado o el evento ocurrió en la primera décima de segundo; No son milisegundos ni tiempo calendario.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Timer`.

UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee la marca guardada TicksAnim.
#
# Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0 - aún no marcado
# establecido o el evento ocurrió en la primera décima de segundo; Esto no es milisegundos ni calendario.
# tiempo.

Sub Main()
    # Lee la marca guardada TicksAnim.

    # Lee la marca guardada TicksAnim.
    Dim stamp = UO.TicksAnim()
    UO.Print(stamp)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee la marca guardada TicksAnim.

### Opción explícita

```vb
# Opción explícita
#
# Lee la marca guardada TicksAnim.
#
# Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0 - aún no marcado
# establecido o el evento ocurrió en la primera décima de segundo; Esto no es milisegundos ni calendario.
# tiempo.

Sub Main()
    # Devuelve el campo ticksAnim. Se actualiza mediante Morph o el resultado distinto de cero de Move; no lo es
    # Monitoreo automático de todas las acciones manuales/servidor. El comando en sí no cambia la marca.

    # Devuelve el campo ticksAnim. Se actualiza mediante Morph o el resultado distinto de cero de Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.
    Dim stamp = UO.TicksAnim()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Devuelve el campo ticksAnim. Se actualiza mediante Morph o el resultado distinto de cero de Move; no es una observación automática de todas las actividades manuales/del servidor. El comando en sí no cambia la marca.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee la marca guardada TicksAnim.
#
# Integer: marca UO.Timer en décimas de segundo desde el inicio de runtime. 0 - aún no marcado
# establecido o el evento ocurrió en la primera décima de segundo; Esto no es milisegundos ni calendario.
# tiempo.

Sub Main()
    # UO.Timer() - la marca calcula la edad en décimas de segundo. No hay marcas entre diferentes runtime
    # se comparan.

    # UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.
    Dim before = UO.TicksAnim()
    UO.Wait(250)
    Dim after = UO.TicksAnim()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- UO.Timer() - la marca calcula la edad en décimas de segundo. Las calificaciones no se comparan entre diferentes runtime.

---

[ru](API-UO-TicksAnim) · [en](API-UO-TicksAnim-en) · [uk](API-UO-TicksAnim-uk) · [de](API-UO-TicksAnim-de) · [fr](API-UO-TicksAnim-fr) · [it](API-UO-TicksAnim-it) · [es](API-UO-TicksAnim-es) · [zh-tw](API-UO-TicksAnim-zh-tw) · [ja](API-UO-TicksAnim-ja) · [ko](API-UO-TicksAnim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
