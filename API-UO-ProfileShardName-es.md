# UO.ProfileShardName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el nombre del fragmento.

## Sintaxis exacta

```text
UO.ProfileShardName() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

String — texto del campo bridge.ShardName; sin datos disponibles, es posible una cadena vacía. Esto no es una señal de conexión ni un ID numérico.

## Comportamiento

- ExecuteClientApiCompatibility devuelve bridge.ShardName sin cambiar el perfil o la selección del servidor.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el nombre del fragmento.

String — texto del campo bridge.ShardName; sin datos disponibles, es posible una cadena vacía. Esto no es una señal de conexión ni un ID numérico.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee el nombre del fragmento.
#
# String — texto del campo bridge.ShardName; sin datos disponibles, es posible una cadena vacía. esto no es
# signo de conexión y no numérico ID.

Sub Main()
    # Lee el nombre del fragmento.

    # Lee el nombre del fragmento.
    Dim value = UO.ProfileShardName()
    UO.Print(value)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el nombre del fragmento.

### Opción explícita

```vb
# Opción explícita
#
# Lee el nombre del fragmento.
#
# String — texto del campo bridge.ShardName; sin datos disponibles, es posible una cadena vacía. esto no es
# signo de conexión y no numérico ID.

Sub Main()
    # ExecuteClientApiCompatibility devuelve bridge.ShardName sin cambiar la selección de perfil o
    # servidor.

    # ExecuteClientApiCompatibility devuelve bridge.ShardName sin cambiar el perfil o la selección del servidor.
    Dim value = UO.ProfileShardName()
    If Len(value) > 0 Then
        UO.TextPrint(value)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility devuelve bridge.ShardName sin cambiar el perfil o la selección del servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee el nombre del fragmento.
#
# String — texto del campo bridge.ShardName; sin datos disponibles, es posible una cadena vacía. esto no es
# signo de conexión y no numérico ID.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.ProfileShardName()
    UO.Wait(500)
    Dim after = UO.ProfileShardName()
    UO.Print(before = after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-ProfileShardName) · [en](API-UO-ProfileShardName-en) · [uk](API-UO-ProfileShardName-uk) · [de](API-UO-ProfileShardName-de) · [fr](API-UO-ProfileShardName-fr) · [it](API-UO-ProfileShardName-it) · [es](API-UO-ProfileShardName-es) · [zh-tw](API-UO-ProfileShardName-zh-tw) · [ja](API-UO-ProfileShardName-ja) · [ko](API-UO-ProfileShardName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
