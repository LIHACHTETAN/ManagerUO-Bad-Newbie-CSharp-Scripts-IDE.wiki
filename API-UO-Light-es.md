# UO.Light

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece localmente la iluminación general del cliente.

## Sintaxis exacta

```text
UO.Light() -> Unit
UO.Light(value:Any) -> Unit
```

## Parámetros

- `value` — Entero opcional: 0..30, limitado a este rango. La forma sin argumentos utiliza 0; Esto es una escritura, no una lectura.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna a Light.Overall y Light.RealOverall el valor limitado de byte.
- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Establece localmente la iluminación general del cliente.

ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna a Light.Overall y Light.RealOverall el valor limitado de byte.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SetLight

ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna a Light.Overall y Light.RealOverall el valor limitado de byte.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetLight`.

No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Establece localmente la iluminación general del cliente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Establece localmente la iluminación general del cliente.

    # Establece localmente la iluminación general del cliente.
    UO.Light()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Establece localmente la iluminación general del cliente.

### Opción explícita

```vb
# Opción explícita
#
# Establece localmente la iluminación general del cliente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight
    # asigna a Light.Overall y Light.RealOverall el valor limitado byte.

    # ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna a Light.Overall y Light.RealOverall el valor limitado de byte.
    UO.Light(15)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna a Light.Overall y Light.RealOverall el valor limitado de byte.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Establece localmente la iluminación general del cliente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No cambia la iluminación de otros jugadores y no la solicita al servidor. Siguiente servidor
    # El paquete de iluminación puede reemplazar el valor.

    # No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.
    UO.Light(99)
    UO.Print("Light clamped to 30")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

---

[ru](API-UO-Light) · [en](API-UO-Light-en) · [uk](API-UO-Light-uk) · [de](API-UO-Light-de) · [fr](API-UO-Light-fr) · [it](API-UO-Light-it) · [es](API-UO-Light-es) · [zh-tw](API-UO-Light-zh-tw) · [ja](API-UO-Light-ja) · [ko](API-UO-Light-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
