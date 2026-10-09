# UO.Help

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Muestra una pista local sobre Basic IDE.

## Sintaxis exacta

```text
UO.Help() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias imprime una línea sobre UO.*, el prefijo de chat configurado y Options > Basic IDE > Manual vía SystemMessage. No se envía una solicitud de ayuda al servidor.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Muestra una pista local sobre Basic IDE.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Muestra una pista local sobre Basic IDE.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Muestra una pista local sobre Basic IDE.

    # Muestra una pista local sobre Basic IDE.
    UO.Help()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Muestra una pista local sobre Basic IDE.

### Opción explícita

```vb
# Opción explícita
#
# Muestra una pista local sobre Basic IDE.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias imprime una línea sobre UO.*, el prefijo de chat configurado y Options > Basic
    # IDE > Manual vía SystemMessage. No se envía una solicitud de ayuda al servidor.

    # ExecuteLegacyManualAlias imprime una línea sobre UO.*, el prefijo de chat configurado y Options > Basic IDE > Manual vía SystemMessage. No se envía una solicitud de ayuda al servidor.
    UO.Help()
    UO.OpenIDE()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias imprime una línea sobre UO.*, el prefijo de chat configurado y Options > Basic IDE > Manual vía SystemMessage. No se envía una solicitud de ayuda al servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Muestra una pista local sobre Basic IDE.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.Help()
    UO.Print("Options > Basic IDE > Manual")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-Help) · [en](API-UO-Help-en) · [uk](API-UO-Help-uk) · [de](API-UO-Help-de) · [fr](API-UO-Help-fr) · [it](API-UO-Help-it) · [es](API-UO-Help-es) · [zh-tw](API-UO-Help-zh-tw) · [ja](API-UO-Help-ja) · [ko](API-UO-Help-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
