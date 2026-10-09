# UO.MFGI

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime la lista actual de resultados de búsqueda.

## Sintaxis exacta

```text
UO.MFGI() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con el delimitador " | ". No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Imprime la lista actual de resultados de búsqueda.

ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con el delimitador " | ". No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. GetFoundItems

ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con el delimitador " | ". No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetFoundItems`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Imprime la lista actual de resultados de búsqueda.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Imprime la lista actual de resultados de búsqueda.

    # Imprime la lista actual de resultados de búsqueda.
    UO.MFGI()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Imprime la lista actual de resultados de búsqueda.

### Opción explícita

```vb
# Opción explícita
#
# Imprime la lista actual de resultados de búsqueda.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y
    # une líneas con el delimitador " | ". No se realiza ninguna nueva búsqueda; lista vacía da vacío
    # línea.

    # ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con el delimitador " | ". No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.
    UO.FindType("0x0E21")
    UO.MFGI()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias lee GetFoundItems, formatea cada serial como 0xXXXXXXXX y concatena las líneas con el delimitador " | ". No se realiza ninguna nueva búsqueda; una lista vacía da una cadena vacía.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Imprime la lista actual de resultados de búsqueda.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.MFGI()
    UO.Print(UO.GetArrayLength(UO.GetFoundItems()))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-MFGI) · [en](API-UO-MFGI-en) · [uk](API-UO-MFGI-uk) · [de](API-UO-MFGI-de) · [fr](API-UO-MFGI-fr) · [it](API-UO-MFGI-it) · [es](API-UO-MFGI-es) · [zh-tw](API-UO-MFGI-zh-tw) · [ja](API-UO-MFGI-ja) · [ko](API-UO-MFGI-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
