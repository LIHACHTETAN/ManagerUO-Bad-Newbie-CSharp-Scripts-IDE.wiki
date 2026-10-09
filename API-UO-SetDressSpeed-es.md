# UO.SetDressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece una pausa entre las solicitudes de cambio de ropa.

## Sintaxis exacta

```text
UO.SetDressSpeed(delayms:Integer) -> Unit
```

## Parámetros

- `delayms` — Integer, milisegundos. El valor está limitado a 10..10000 inclusive.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SetDressSpeed guarda state.DressSpeed = max(10, min(10000, delayms)). Las operaciones de conjuntos guardados aprovechan esto; la velocidad de las acciones permitidas por el servidor no cambia.
- Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita prendas.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetDressSpeed

Establece una pausa entre las solicitudes de cambio de ropa.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetDressSpeed`.

Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita prendas.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Establece una pausa entre las solicitudes de cambio de ropa.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Establece una pausa entre las solicitudes de cambio de ropa.

    # Establece una pausa entre las solicitudes de cambio de ropa.
    UO.SetDressSpeed(250)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Establece una pausa entre las solicitudes de cambio de ropa.

### Opción explícita

```vb
# Opción explícita
#
# Establece una pausa entre las solicitudes de cambio de ropa.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # SetDressSpeed guarda state.DressSpeed = max(10, min(10000, delayms)). se aprovechan de esto
    # operaciones de conjuntos guardados; la velocidad de las acciones permitidas por el servidor no cambia.

    # SetDressSpeed guarda state.DressSpeed = max(10, min(10000, delayms)). Las operaciones de conjuntos guardados aprovechan esto; la velocidad de las acciones permitidas por el servidor no cambia.
    UO.SetDressSpeed(0)
    UO.Print(UO.DressSpeed())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- SetDressSpeed guarda state.DressSpeed = max(10, min(10000, delayms)). Las operaciones de conjuntos guardados aprovechan esto; la velocidad de las acciones permitidas por el servidor no cambia.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Establece una pausa entre las solicitudes de cambio de ropa.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita
    # artículos.

    # Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita prendas.
    UO.SetDressSpeed(20000)
    UO.Print(UO.DressSpeed())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Un valor menor que 10 se convierte en 10, un valor mayor que 10000 se convierte en 10000. El equipo no se pone ni se quita prendas.

---

[ru](API-UO-SetDressSpeed) · [en](API-UO-SetDressSpeed-en) · [uk](API-UO-SetDressSpeed-uk) · [de](API-UO-SetDressSpeed-de) · [fr](API-UO-SetDressSpeed-fr) · [it](API-UO-SetDressSpeed-it) · [es](API-UO-SetDressSpeed-es) · [zh-tw](API-UO-SetDressSpeed-zh-tw) · [ja](API-UO-SetDressSpeed-ja) · [ko](API-UO-SetDressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
