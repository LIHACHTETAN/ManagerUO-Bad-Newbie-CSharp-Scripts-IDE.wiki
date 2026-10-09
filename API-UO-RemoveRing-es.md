# UO.RemoveRing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita la eliminación de un elemento de la capa Ring.

## Sintaxis exacta

```text
UO.RemoveRing() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a Unequip("Ring"). ConvertLayer selecciona la capa numérica, bridge.Unequip solicita la transferencia a la mochila.
- Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada lee solo el estado local.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Solicita la eliminación de un elemento de la capa Ring.

ExecuteLegacyManualAlias llama a Unequip("Ring"). ConvertLayer selecciona la capa numérica, bridge.Unequip solicita la transferencia a la mochila.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias llama a Unequip("Ring"). ConvertLayer selecciona la capa numérica, bridge.Unequip solicita la transferencia a la mochila.

Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada lee solo el estado local.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Unequip`.

#### 3. Unequip

Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada lee solo el estado local.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Unequip`.

Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada lee solo el estado local.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita la eliminación de un elemento de la capa Ring.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita la eliminación de un elemento de la capa Ring.

    # Solicita la eliminación de un elemento de la capa Ring.
    UO.RemoveRing()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita la eliminación de un elemento de la capa Ring.

### Opción explícita

```vb
# Opción explícita
#
# Solicita la eliminación de un elemento de la capa Ring.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a Unequip("Ring"). ConvertLayer selecciona la capa numérica,
    # bridge.Unequip solicita traslado a mochila.

    # ExecuteLegacyManualAlias llama a Unequip("Ring"). ConvertLayer selecciona la capa numérica, bridge.Unequip solicita la transferencia a la mochila.
    UO.Print(UO.ObjAtLayer("Ring"))
    UO.RemoveRing()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a Unequip("Ring"). ConvertLayer selecciona la capa numérica, bridge.Unequip solicita la transferencia a la mochila.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita la eliminación de un elemento de la capa Ring.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar por separado
    # línea. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. Comprobando ObjAtLayer después
    # La llamada solo lee el estado local.

    # Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada lee solo el estado local.
    UO.RemoveRing()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Ring"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Se descarta el resultado del Unequip interno (1/0) del comando legacy; llamar en una línea separada. Si no hay ningún artículo/mochila, es posible que la solicitud no se ejecute. La verificación ObjAtLayer después de la llamada lee solo el estado local.

---

[ru](API-UO-RemoveRing) · [en](API-UO-RemoveRing-en) · [uk](API-UO-RemoveRing-uk) · [de](API-UO-RemoveRing-de) · [fr](API-UO-RemoveRing-fr) · [it](API-UO-RemoveRing-it) · [es](API-UO-RemoveRing-es) · [zh-tw](API-UO-RemoveRing-zh-tw) · [ja](API-UO-RemoveRing-ja) · [ko](API-UO-RemoveRing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
