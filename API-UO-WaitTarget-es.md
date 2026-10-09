# UO.WaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.

## Sintaxis exacta

```text
UO.WaitTarget(target:Any) -> Unit
UO.WaitTarget(target:Any, type:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any) -> Unit
UO.WaitTarget(target:Any, type:Any, color:Any, distance:Any, notoriety:Any, nearest:Any, maxZ:Any) -> Unit
```

## Parámetros

- `target` — Se establece directamente un serial/alias resuelto positivamente, se ignoran otros parámetros. 0 o -1 habilita la búsqueda; otro numérico sentinel cancela el siguiente objetivo.
- `type` — Opcional graphic/type o tipo máscara; -1 sin limitación. Los tipos con nombre están permitidos por ResolveType/ParseTypeMask.
- `color` — Opcional hue: -1 o 0xFFFF sin limitación.
- `distance` — Distancia máxima opcional en celdas; predeterminado GetFindDistance. El análisis de ResolveCompactDistance permite valores especiales según la configuración de búsqueda.
- `notoriety` — Número/máscara opcional notoriety. Una máscara no vacía limita a los candidatos a Mobile; sin él, se consideran mobiles y world items.
- `nearest` — Opcional Boolean, predeterminado TRUE: ordena por distancia, luego serial.
- `maxZ` — Máximo opcional abs(Z-selfZ), predeterminado GetFindVertical.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Al realizar la búsqueda, excluye self, serial=0, ignore normal, list y los filtros seleccionados con nombre type; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.
- La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. El propio WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. CompactWaitTarget

Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.

Al realizar la búsqueda, excluye self, serial=0, ignore normal, list y los filtros seleccionados con nombre type; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CompactWaitTarget`.

#### 2. FindFilteredTargetSerial

Al realizar la búsqueda, excluye self, serial=0, ignore normal, list y los filtros seleccionados con nombre type; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.

La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. El propio WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindFilteredTargetSerial`.

#### 3. WaitTargetObject

La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. El propio WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. El propio WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.

    # Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.
    UO.WaitTarget("self")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.

### Opción explícita

```vb
# Opción explícita
#
# Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Al realizar la búsqueda, excluye self, serial=0, ignore normal, list y los filtros seleccionados con nombre type;
    # se eliminan los duplicados. Positivo directo serial no pasa estos filtros.

    # Al realizar la búsqueda, excluye self, serial=0, ignore normal, list y los filtros seleccionados con nombre type; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.
    UO.WaitTarget(0, -1, -1, 10, 3, True, 20)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Al realizar la búsqueda, excluye self, serial=0, ignore normal, list y los filtros seleccionados con nombre type; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Coloca serial en la cola de la siguiente solicitud target o selecciona un objetivo mediante filtros.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido - mensaje y
    # CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. él mismo
    # WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.

    # La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. El propio WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.
    UO.WaitTarget("lasttarget")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La búsqueda sólo lee objetos cargados. No hay coincidencias/sentinel no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. El propio WaitTarget no utiliza el elemento, no abre target y no espera a que el servidor lo procese.

---

[ru](API-UO-WaitTarget) · [en](API-UO-WaitTarget-en) · [uk](API-UO-WaitTarget-uk) · [de](API-UO-WaitTarget-de) · [fr](API-UO-WaitTarget-fr) · [it](API-UO-WaitTarget-it) · [es](API-UO-WaitTarget-es) · [zh-tw](API-UO-WaitTarget-zh-tw) · [ja](API-UO-WaitTarget-ja) · [ko](API-UO-WaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
