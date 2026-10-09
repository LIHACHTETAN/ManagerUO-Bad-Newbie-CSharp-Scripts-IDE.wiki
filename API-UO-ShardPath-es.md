# UO.ShardPath

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la ruta del perfil actual.

## Sintaxis exacta

```text
UO.ShardPath() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String — texto del campo bridge.CurrentProfilePath; sin datos disponibles, es posible una cadena vacía. Esto no es una señal de conexión ni un ID numérico.

## Comportamiento

- ExecuteClientApiCompatibility devuelve bridge.CurrentProfilePath sin cambiar el perfil o la selección del servidor.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee la ruta del perfil actual.

String — texto del campo bridge.CurrentProfilePath; sin datos disponibles, es posible una cadena vacía. Esto no es una señal de conexión ni un ID numérico.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee la ruta del perfil actual.
#
# String — texto del campo bridge.CurrentProfilePath; sin datos disponibles, es posible una cadena vacía.
# Esto no es una señal de conexión ni un ID numérico.

Sub Main()
    # Lee la ruta del perfil actual.

    # Lee la ruta del perfil actual.
    Dim value = UO.ShardPath()
    UO.Print(value)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee la ruta del perfil actual.

### Opción explícita

```vb
# Opción explícita
#
# Lee la ruta del perfil actual.
#
# String — texto del campo bridge.CurrentProfilePath; sin datos disponibles, es posible una cadena vacía.
# Esto no es una señal de conexión ni un ID numérico.

Sub Main()
    # ExecuteClientApiCompatibility devuelve bridge.CurrentProfilePath sin cambiar la selección
    # perfil o servidor.

    # ExecuteClientApiCompatibility devuelve bridge.CurrentProfilePath sin cambiar el perfil o la selección del servidor.
    Dim value = UO.ShardPath()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility devuelve bridge.CurrentProfilePath sin cambiar el perfil o la selección del servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee la ruta del perfil actual.
#
# String — texto del campo bridge.CurrentProfilePath; sin datos disponibles, es posible una cadena vacía.
# Esto no es una señal de conexión ni un ID numérico.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.ShardPath()
    UO.Wait(500)
    Dim after = UO.ShardPath()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-ShardPath) · [en](API-UO-ShardPath-en) · [uk](API-UO-ShardPath-uk) · [de](API-UO-ShardPath-de) · [fr](API-UO-ShardPath-fr) · [it](API-UO-ShardPath-it) · [es](API-UO-ShardPath-es) · [zh-tw](API-UO-ShardPath-zh-tw) · [ja](API-UO-ShardPath-ja) · [ko](API-UO-ShardPath-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
