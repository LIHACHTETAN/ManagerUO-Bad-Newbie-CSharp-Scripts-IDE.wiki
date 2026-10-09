# UO.moveThroughNPC

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Permitir intentos de atravesar personajes.

## Sintaxis exacta

```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

## Parámetros

- `value` — Nuevo valor opcional. Entero >=0, negativo se convierte en 0; positivo permite el intento. Un avoidMobiles explícito especifica la restricción inversa para una sola llamada.

## Devuelve

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El valor predeterminado es 1000. El valor 0 guarda los personajes cargados como obstáculos; el valor >0 permite intentar atravesarlos. Este no es un umbral de resistencia: los valores 1 y 1000 incluyen el mismo modo. La prohibición de acceso al servidor sigue vigente.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Permitir intentos de atravesar personajes.

Formularios registrados:
```text
UO.moveThroughNPC() -> Any
UO.moveThroughNPC(value:Any) -> Any
```

La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.

Fragmento probado C#:
```csharp
case "movethroughnpc": if (arguments.Length > 0) state.MoveThroughNpc = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveThroughNpc);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Permitir intentos de atravesar personajes.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # No hay argumentos, el estado no cambia.
    # value es el valor numérico de esta configuración.

    VAR value = UO.moveThroughNPC()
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
# Permitir intentos de atravesar personajes.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # value=0. Entero >=0, negativo se convierte en 0; positivo permite el intento. Explícito
    # avoidMobiles especifica el límite inverso para una llamada individual.
    # applied muestra el valor guardado, no el logro exitoso del objetivo.

    VAR applied = UO.moveThroughNPC(0)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=0. Entero >=0, negativo se convierte en 0; positivo permite el intento. El avoidMobiles explícito especifica la restricción inversa para una sola llamada.
- applied muestra el valor guardado, no el logro exitoso del objetivo.

### Aplicar a una sección del guión.

```vb
# Aplicar a una sección del guión.
#
# Permitir intentos de atravesar personajes.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
    # El último comando restablece la configuración después del retorno del movimiento normal.

    VAR previous = UO.moveThroughNPC()
    UO.moveThroughNPC(0)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveThroughNPC(previous)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
- El último comando restablece la configuración después del retorno del movimiento normal.

---

[ru](API-UO-moveThroughNPC) · [en](API-UO-moveThroughNPC-en) · [uk](API-UO-moveThroughNPC-uk) · [de](API-UO-moveThroughNPC-de) · [fr](API-UO-moveThroughNPC-fr) · [it](API-UO-moveThroughNPC-it) · [es](API-UO-moveThroughNPC-es) · [zh-tw](API-UO-moveThroughNPC-zh-tw) · [ja](API-UO-moveThroughNPC-ja) · [ko](API-UO-moveThroughNPC-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
