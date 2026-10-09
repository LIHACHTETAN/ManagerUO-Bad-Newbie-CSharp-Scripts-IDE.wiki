# UO.moveHeuristicMult

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Multiplicador heurístico Pathfinder como porcentaje.

## Sintaxis exacta

```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

## Parámetros

- `value` — Nuevo valor opcional. Se conserva el número entero >=0; antes de buscar al menos 1. El valor 100 corresponde a la estimación habitual; >100 puede preferir una búsqueda más rápida sin garantía de coste mínimo. Cuando Optimized=FALSE, se utiliza 1.

## Devuelve

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Multiplicador heurístico Pathfinder como porcentaje.

Formularios registrados:
```text
UO.moveHeuristicMult() -> Any
UO.moveHeuristicMult(value:Any) -> Any
```

La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.

Fragmento probado C#:
```csharp
case "moveheuristicmult": if (arguments.Length > 0) state.MoveHeuristicMultiplier = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveHeuristicMultiplier);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Multiplicador heurístico Pathfinder como porcentaje.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # No hay argumentos, el estado no cambia.
    # value es el valor numérico de esta configuración.

    VAR value = UO.moveHeuristicMult()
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
# Multiplicador heurístico Pathfinder como porcentaje.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # value=100. Se conserva el número entero >=0; antes de buscar al menos 1. El valor 100 corresponde al habitual
    # evaluación; >100 puede preferir una búsqueda más rápida sin garantía de coste mínimo. cuando
    # Optimized=FALSE es utilizado por 1.
    # applied muestra el valor guardado, no el logro exitoso del objetivo.

    VAR applied = UO.moveHeuristicMult(100)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=100. Se conserva el número entero >=0; antes de buscar al menos 1. El valor 100 corresponde a la estimación habitual; >100 puede preferir una búsqueda más rápida sin garantía de coste mínimo. Cuando Optimized=FALSE, se utiliza 1.
- applied muestra el valor guardado, no el logro exitoso del objetivo.

### Aplicar a una sección del guión.

```vb
# Aplicar a una sección del guión.
#
# Multiplicador heurístico Pathfinder como porcentaje.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
    # El último comando restablece la configuración después del retorno del movimiento normal.

    VAR previous = UO.moveHeuristicMult()
    UO.moveHeuristicMult(100)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveHeuristicMult(previous)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
- El último comando restablece la configuración después del retorno del movimiento normal.

---

[ru](API-UO-moveHeuristicMult) · [en](API-UO-moveHeuristicMult-en) · [uk](API-UO-moveHeuristicMult-uk) · [de](API-UO-moveHeuristicMult-de) · [fr](API-UO-moveHeuristicMult-fr) · [it](API-UO-moveHeuristicMult-it) · [es](API-UO-moveHeuristicMult-es) · [zh-tw](API-UO-moveHeuristicMult-zh-tw) · [ja](API-UO-moveHeuristicMult-ja) · [ko](API-UO-moveHeuristicMult-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
