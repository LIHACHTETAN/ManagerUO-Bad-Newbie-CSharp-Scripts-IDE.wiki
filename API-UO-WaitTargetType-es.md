# UO.WaitTargetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

## Sintaxis exacta

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```

## Parámetros

- `type` — Cadena Graphic/type Integer, hex o instalada con el nombre type. Este no es un artículo serial.
- `color` — Opcional Integer hue; Por defecto, -1 es de cualquier color.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.
- Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitTargetType

Busca un elemento en graphic/hue y lo coloca en la cola del siguiente objetivo.

Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetType`.

#### 2. FindType

Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.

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
    UO.WaitTargetType("0x0E21")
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
    # Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; en
    # serial>0 es llamado por bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime
    # TicksTarget.

    # Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.
    UO.WaitTargetType("0x0E21", -1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Alcance: Mochila con búsqueda recursiva. Bridge.FindType devuelve el serial encontrado; cuando serial>0 se llama bridge.WaitTargetObject. Estos métodos no actualizan directamente runtime TicksTarget.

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
    UO.WaitTargetType("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sin artículo: mensaje y CancelNextTarget. La búsqueda puede cambiar el FindItem/FoundItems general; el equipo no utiliza el elemento encontrado y no espera a cursor.

---

[ru](API-UO-WaitTargetType) · [en](API-UO-WaitTargetType-en) · [uk](API-UO-WaitTargetType-uk) · [de](API-UO-WaitTargetType-de) · [fr](API-UO-WaitTargetType-fr) · [it](API-UO-WaitTargetType-it) · [es](API-UO-WaitTargetType-es) · [zh-tw](API-UO-WaitTargetType-zh-tw) · [ja](API-UO-WaitTargetType-ja) · [ko](API-UO-WaitTargetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
