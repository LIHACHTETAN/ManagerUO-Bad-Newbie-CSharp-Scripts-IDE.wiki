# UO.Version

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime el nombre del producto y la versión runtime.

## Sintaxis exacta

```text
UO.Version() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias genera bridge.RuntimeProductName y bridge.RuntimeProductVersion a través de SystemMessage. Esta es una cadena de registro, no el número de versión devuelto.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Imprime el nombre del producto y la versión runtime.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Imprime el nombre del producto y la versión runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Imprime el nombre del producto y la versión runtime.

    # Imprime el nombre del producto y la versión runtime.
    UO.Version()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Imprime el nombre del producto y la versión runtime.

### Opción explícita

```vb
# Opción explícita
#
# Imprime el nombre del producto y la versión runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Salidas ExecuteLegacyManualAlias bridge.RuntimeProductName y bridge.RuntimeProductVersion
    # vía SystemMessage. Esta es una cadena de registro, no el número de versión devuelto.

    # ExecuteLegacyManualAlias genera bridge.RuntimeProductName y bridge.RuntimeProductVersion a través de SystemMessage. Esta es una cadena de registro, no el número de versión devuelto.
    UO.Version()
    UO.Help()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias genera bridge.RuntimeProductName y bridge.RuntimeProductVersion a través de SystemMessage. Esta es una cadena de registro, no el número de versión devuelto.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Imprime el nombre del producto y la versión runtime.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.Version()
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-Version) · [en](API-UO-Version-en) · [uk](API-UO-Version-uk) · [de](API-UO-Version-de) · [fr](API-UO-Version-fr) · [it](API-UO-Version-it) · [es](API-UO-Version-es) · [zh-tw](API-UO-Version-zh-tw) · [ja](API-UO-Version-ja) · [ko](API-UO-Version-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
