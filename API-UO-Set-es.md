# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia una de las tres configuraciones de legacy.

## Sintaxis exacta

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Parámetros

- `name` — Cadena que no distingue entre mayúsculas y minúsculas: "finddistance", "grabdelay" o "equipfordress". El nombre desconocido se ignora silenciosamente.
- `value` — Integer o decimal/0x-texto. Para la cadena del formulario TryStr2Int; El texto no válido se convierte en 0, no en un error.
- `valueStr` — Integer o decimal/0x-texto. Para la cadena del formulario TryStr2Int; El texto no válido se convierte en 0, no en un error.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- finddistance llama a bridge.SetFindDistance, grabdelay llama a bridge.SetGrabDelay, equipfordress asigna state.UseEquipForDress. Estas son tres configuraciones separadas; No existen propiedades arbitrarias universales setter.
- El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Set

Cambia una de las tres configuraciones de legacy.

finddistance llama a bridge.SetFindDistance, grabdelay llama a bridge.SetGrabDelay, equipfordress asigna state.UseEquipForDress. Estas son tres configuraciones separadas; No existen propiedades arbitrarias universales setter.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Set`.

#### 2. SetFindDistance

finddistance llama a bridge.SetFindDistance, grabdelay llama a bridge.SetGrabDelay, equipfordress asigna state.UseEquipForDress. Estas son tres configuraciones separadas; No existen propiedades arbitrarias universales setter.

El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetFindDistance`.

#### 3. SetGrabDelay

El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetGrabDelay`.

El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia una de las tres configuraciones de legacy.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia una de las tres configuraciones de legacy.

    # Cambia una de las tres configuraciones de legacy.
    UO.Set("finddistance", 10)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia una de las tres configuraciones de legacy.

### Opción explícita

```vb
# Opción explícita
#
# Cambia una de las tres configuraciones de legacy.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # finddistance llama a bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress
    # asigna state.UseEquipForDress. Estas son tres configuraciones separadas; universales setter
    # no hay propiedades arbitrarias.

    # finddistance llama a bridge.SetFindDistance, grabdelay llama a bridge.SetGrabDelay, equipfordress asigna state.UseEquipForDress. Estas son tres configuraciones separadas; No existen propiedades arbitrarias universales setter.
    UO.Set("grabdelay", "250")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- finddistance llama a bridge.SetFindDistance, grabdelay llama a bridge.SetGrabDelay, equipfordress asigna state.UseEquipForDress. Estas son tres configuraciones separadas; No existen propiedades arbitrarias universales setter.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia una de las tres configuraciones de legacy.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede
    # escriba 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.

    # El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El valor de la cadena se convierte primero de TryStr2Int a fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. El propio Set no busca objetos y no se cambia de ropa.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
