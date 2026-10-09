# UO.moveThroughCorner

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resolución de la diagonal entre celdas con una celda lateral bloqueada.

## Sintaxis exacta

```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

## Parámetros

- `value` — Nuevo valor opcional. 0 prohíbe, un valor distinto de cero se convierte en 1. Si ambos cuadrados laterales están bloqueados, se aplica moveBetweenTwoCorners.

## Devuelve

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Resolución de la diagonal entre celdas con una celda lateral bloqueada.

Formularios registrados:
```text
UO.moveThroughCorner() -> Any
UO.moveThroughCorner(value:Any) -> Any
```

La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.

Fragmento probado C#:
```csharp
case "movethroughcorner": if (arguments.Length > 0) state.MoveThroughCorner = Arg(0) != 0 ? 1 : 0; return new InjectionValue(state.MoveThroughCorner);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Resolución de la diagonal entre celdas con una celda lateral bloqueada.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # No hay argumentos, el estado no cambia.
    # value es el valor numérico de esta configuración.

    VAR value = UO.moveThroughCorner()
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos, el estado no cambia.
- value es el valor numérico de esta configuración.

### Establecer valor explícito

```vb
# Establecer valor explícito
#
# Resolución de la diagonal entre celdas con una celda lateral bloqueada.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # value=0. 0 prohíbe, un valor distinto de cero se convierte en 1. Si ambas celdas laterales están bloqueadas,
    # Se aplica moveBetweenTwoCorners.
    # applied muestra el valor guardado, no el logro exitoso del objetivo.

    VAR applied = UO.moveThroughCorner(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=0. 0 prohíbe, un valor distinto de cero se convierte en 1. Si ambos cuadrados laterales están bloqueados, se aplica moveBetweenTwoCorners.
- applied muestra el valor guardado, no el logro exitoso del objetivo.

### Aplicar a una sección del guión.

```vb
# Aplicar a una sección del guión.
#
# Resolución de la diagonal entre celdas con una celda lateral bloqueada.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
    # El último comando restablece la configuración después del retorno del movimiento normal.

    VAR previous = UO.moveThroughCorner()
    UO.moveThroughCorner(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughCorner(previous)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
- El último comando restablece la configuración después del retorno del movimiento normal.

---

[ru](API-UO-moveThroughCorner) · [en](API-UO-moveThroughCorner-en) · [uk](API-UO-moveThroughCorner-uk) · [de](API-UO-moveThroughCorner-de) · [fr](API-UO-moveThroughCorner-fr) · [it](API-UO-moveThroughCorner-it) · [es](API-UO-moveThroughCorner-es) · [zh-tw](API-UO-moveThroughCorner-zh-tw) · [ja](API-UO-moveThroughCorner-ja) · [ko](API-UO-moveThroughCorner-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
