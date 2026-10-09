# UO.moveBetweenTwoCorners

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resolución diagonal con dos cuadrados laterales bloqueados.

## Sintaxis exacta

```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

## Parámetros

- `value` — Nuevo valor opcional. 0 prohíbe, un valor distinto de cero se convierte en 1. El servidor puede rechazar dicho pase independientemente de la configuración del cliente.

## Devuelve

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Resolución diagonal con dos cuadrados laterales bloqueados.

Formularios registrados:
```text
UO.moveBetweenTwoCorners() -> Any
UO.moveBetweenTwoCorners(value:Any) -> Any
```

La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.

Fragmento probado C#:
```csharp
case "movebetweentwocorners":
                    if (arguments.Length > 0) state.MoveBetweenTwoCorners = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.MoveBetweenTwoCorners);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Resolución diagonal con dos cuadrados laterales bloqueados.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # No hay argumentos, el estado no cambia.
    # value es el valor numérico de esta configuración.

    VAR value = UO.moveBetweenTwoCorners()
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
# Resolución diagonal con dos cuadrados laterales bloqueados.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # value=0. 0 prohíbe, un valor distinto de cero se convierte en 1. El servidor puede rechazar dicho pase independientemente
    # desde la configuración del cliente.
    # applied muestra el valor guardado, no el logro exitoso del objetivo.

    VAR applied = UO.moveBetweenTwoCorners(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=0. 0 prohíbe, un valor distinto de cero se convierte en 1. El servidor puede rechazar dicho pase independientemente de la configuración del cliente.
- applied muestra el valor guardado, no el logro exitoso del objetivo.

### Aplicar a una sección del guión.

```vb
# Aplicar a una sección del guión.
#
# Resolución diagonal con dos cuadrados laterales bloqueados.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
    # El último comando restablece la configuración después del retorno del movimiento normal.

    VAR previous = UO.moveBetweenTwoCorners()
    UO.moveBetweenTwoCorners(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveBetweenTwoCorners(previous)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
- El último comando restablece la configuración después del retorno del movimiento normal.

---

[ru](API-UO-moveBetweenTwoCorners) · [en](API-UO-moveBetweenTwoCorners-en) · [uk](API-UO-moveBetweenTwoCorners-uk) · [de](API-UO-moveBetweenTwoCorners-de) · [fr](API-UO-moveBetweenTwoCorners-fr) · [it](API-UO-moveBetweenTwoCorners-it) · [es](API-UO-moveBetweenTwoCorners-es) · [zh-tw](API-UO-moveBetweenTwoCorners-zh-tw) · [ja](API-UO-moveBetweenTwoCorners-ja) · [ko](API-UO-moveBetweenTwoCorners-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
