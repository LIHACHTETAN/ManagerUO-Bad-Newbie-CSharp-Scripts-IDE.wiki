# UO.WaitTargetGround

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

## Sintaxis exacta

```text
UO.WaitTargetGround(type:Any) -> Unit
UO.WaitTargetGround(type:Any, color:Any) -> Unit
```

## Parámetros

- `type` — Cadena Graphic/type Integer, hex o instalada con el nombre type. Este no es un artículo serial.
- `color` — Opcional Integer hue; Por defecto, -1 es de cualquier color.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Región: ground/container selector 1 sin búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.
- Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitTargetGround

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

Región: ground/container selector 1 sin búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetGround`.

#### 2. FindType

Región: ground/container selector 1 sin búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.

Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindType`.

#### 3. WaitTargetObject

Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

    # Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.
    UO.WaitTargetGround("0x0E21")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

### Opción explícita

```vb
# Opción explícita
#
# Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Región: ground/container selector 1 sin búsqueda recursiva. Vuelve Bridge.FindType
    # encontrado serial; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no afectan directamente
    # actualizar runtime TicksTarget.

    # Región: ground/container selector 1 sin búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.
    UO.WaitTargetGround("0x0E21", -1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Región: ground/container selector 1 sin búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general;
    # el equipo no utiliza el elemento encontrado y no espera a cursor.

    # Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.
    UO.WaitTargetGround("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.

---

[ru](API-UO-WaitTargetGround) · [en](API-UO-WaitTargetGround-en) · [uk](API-UO-WaitTargetGround-uk) · [de](API-UO-WaitTargetGround-de) · [fr](API-UO-WaitTargetGround-fr) · [it](API-UO-WaitTargetGround-it) · [es](API-UO-WaitTargetGround-es) · [zh-tw](API-UO-WaitTargetGround-zh-tw) · [ja](API-UO-WaitTargetGround-ja) · [ko](API-UO-WaitTargetGround-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
