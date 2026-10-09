# UO.Shop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime una lista local de líneas comerciales.

## Sintaxis exacta

```text
UO.Shop() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas hasta " | " para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Imprime una lista local de líneas comerciales.

ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas hasta " | " para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. GetShopList

ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas hasta " | " para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetShopList`.

Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Imprime una lista local de líneas comerciales.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Imprime una lista local de líneas comerciales.

    # Imprime una lista local de líneas comerciales.
    UO.Shop()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Imprime una lista local de líneas comerciales.

### Opción explícita

```vb
# Opción explícita
#
# Imprime una lista local de líneas comerciales.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas a través de " | " para
    # SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.

    # ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas hasta " | " para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.
    UO.Shop()
    UO.Print(UO.GetArrayLength(UO.GetShopList()))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias lee bridge.GetShopList y concatena las líneas hasta " | " para SystemMessage. El menú del vendedor no se abre, no se realiza compra/venta.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Imprime una lista local de líneas comerciales.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Modifica o muestra solo los datos locales especificados. Confirmación del servidor de este
    # no hay equipo.

    # Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
    UO.Shop()
    UO.TextOpen()
    UO.TextPrint("Shop list was printed in the journal")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

---

[ru](API-UO-Shop) · [en](API-UO-Shop-en) · [uk](API-UO-Shop-uk) · [de](API-UO-Shop-de) · [fr](API-UO-Shop-fr) · [it](API-UO-Shop-it) · [es](API-UO-Shop-es) · [zh-tw](API-UO-Shop-zh-tw) · [ja](API-UO-Shop-ja) · [ko](API-UO-Shop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
