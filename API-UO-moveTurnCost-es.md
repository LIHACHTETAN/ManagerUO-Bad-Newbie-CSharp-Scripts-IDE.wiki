# UO.moveTurnCost

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Costo adicional de cambiar de dirección al encontrar un camino.

## Sintaxis exacta

```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```

## Parámetros

- `value` — Nuevo valor opcional. Entero >=0, el negativo se convierte en 0. Este es el peso de la ruta, no milisegundos: un paso recto cuesta 10, un paso diagonal cuesta 14, y esto es una suma por turno.

## Devuelve

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Costo adicional de cambiar de dirección al encontrar un camino.

Formularios registrados:
```text
UO.moveTurnCost() -> Any
UO.moveTurnCost(value:Any) -> Any
```

La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.

Fragmento probado C#:
```csharp
case "moveturncost": if (arguments.Length > 0) state.MoveTurnCost = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveTurnCost);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Costo adicional de cambiar de dirección al encontrar un camino.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # No hay argumentos, el estado no cambia.
    # value es el valor numérico de esta configuración.

    VAR value = UO.moveTurnCost()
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
# Costo adicional de cambiar de dirección al encontrar un camino.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # value=14. Entero >=0, el negativo se convierte en 0. Este es el peso de la ruta, no milisegundos: paso recto
    # cuesta 10, diagonal 14, y esto es una suma por turno.
    # applied muestra el valor guardado, no el logro exitoso del objetivo.

    VAR applied = UO.moveTurnCost(14)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=14. Entero >=0, el negativo se convierte en 0. Este es el peso de la ruta, no milisegundos: un paso recto cuesta 10, un paso diagonal cuesta 14, y esto es una suma por turno.
- applied muestra el valor guardado, no el logro exitoso del objetivo.

### Aplicar a una sección del guión.

```vb
# Aplicar a una sección del guión.
#
# Costo adicional de cambiar de dirección al encontrar un camino.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
    # El último comando restablece la configuración después del retorno del movimiento normal.

    VAR previous = UO.moveTurnCost()
    UO.moveTurnCost(14)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveTurnCost(previous)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
- El último comando restablece la configuración después del retorno del movimiento normal.

---

[ru](API-UO-moveTurnCost) · [en](API-UO-moveTurnCost-en) · [uk](API-UO-moveTurnCost-uk) · [de](API-UO-moveTurnCost-de) · [fr](API-UO-moveTurnCost-fr) · [it](API-UO-moveTurnCost-it) · [es](API-UO-moveTurnCost-es) · [zh-tw](API-UO-moveTurnCost-zh-tw) · [ja](API-UO-moveTurnCost-ja) · [ko](API-UO-moveTurnCost-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
