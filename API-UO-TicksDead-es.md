# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o marca una muerte notada por primera vez.

## Sintaxis exacta

```text
UO.TicksDead() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - UO.Timer en décimas de segundo desde el inicio de runtime, originalmente 0. Ni el número de muertes ni la duración de la muerte.

## Comportamiento

- En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.
- Esta es la marca de tiempo de la primera llamada TicksDead en el momento de la muerte observada, no la hora exacta del evento del servidor. En la primera décima de segundo se puede restablecer el valor de 0.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TicksDead

Lee o marca una muerte notada por primera vez.

En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TicksDead`.

#### 2. Timer

En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.

Integer - UO.Timer en décimas de segundo desde el inicio de runtime, originalmente 0. Ni el número de muertes ni la duración de la muerte.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Timer`.

Esta es la marca de tiempo de la primera llamada TicksDead en el momento de la muerte observada, no la hora exacta del evento del servidor. En la primera décima de segundo se puede restablecer el valor de 0.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee o marca una muerte notada por primera vez.
#
# Integer - UO.Timer en décimas de segundo desde el inicio de runtime, originalmente 0. Ni el número de muertes ni
# duración de la muerte.

Sub Main()
    # Lee o marca una muerte notada por primera vez.

    # Lee o marca una muerte notada por primera vez.
    UO.Print(UO.TicksDead())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee o marca una muerte notada por primera vez.

### Opción explícita

```vb
# Opción explícita
#
# Lee o marca una muerte notada por primera vez.
#
# Integer - UO.Timer en décimas de segundo desde el inicio de runtime, originalmente 0. Ni el número de muertes ni
# duración de la muerte.

Sub Main()
    # En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). De lo contrario regresa
    # ex ticksDead. Después de la reactivación, el campo no se restablece mediante este método.

    # En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En cada llamada, si bridge.Dead()!=0 y ticksDead==0, guarda Timer(). En caso contrario devuelve el ticksDead anterior. Después de la reactivación, el campo no se restablece mediante este método.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee o marca una muerte notada por primera vez.
#
# Integer - UO.Timer en décimas de segundo desde el inicio de runtime, originalmente 0. Ni el número de muertes ni
# duración de la muerte.

Sub Main()
    # Esta es la marca de la primera llamada de TicksDead en el momento de la muerte observada, no la hora exacta del servidor.
    # eventos. En la primera décima de segundo se puede restablecer el valor de 0.

    # Esta es la marca de tiempo de la primera llamada TicksDead en el momento de la muerte observada, no la hora exacta del evento del servidor. En la primera décima de segundo se puede restablecer el valor de 0.
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Esta es la marca de tiempo de la primera llamada TicksDead en el momento de la muerte observada, no la hora exacta del evento del servidor. En la primera décima de segundo se puede restablecer el valor de 0.

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
