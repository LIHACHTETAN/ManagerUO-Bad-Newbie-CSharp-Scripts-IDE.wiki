# UO.moveCheckStamina

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Resistencia mínima para comandos de movimiento.

## Sintaxis exacta

```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

## Parámetros

- `value` — Nuevo valor opcional. Entero >=0; negativo se convierte en 0. Cero desactiva la comprobación del umbral.

## Devuelve

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.

## Comportamiento

- La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.
- La devolución del valor original se muestra para una finalización normal. Después de un fallo, las siguientes líneas de recuperación no se ejecutan.
- El valor predeterminado es 1. El valor 0 deshabilita esta verificación local; positivo establece la resistencia mínima. Por debajo del umbral, se rechaza el lanzamiento o se detiene el movimiento en lugar de esperar a que se recupere la resistencia.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Resistencia mínima para comandos de movimiento.

Formularios registrados:
```text
UO.moveCheckStamina() -> Any
UO.moveCheckStamina(value:Any) -> Any
```

La configuración se almacena en el estado runtime y es utilizada por los comandos correspondientes al inicio; el cambio no sobrescribe automáticamente la ruta ya creada.

Fragmento probado C#:
```csharp
case "movecheckstamina": if (arguments.Length > 0) state.MoveCheckStamina = Math.Max(0, Arg(0)); return new InjectionValue(state.MoveCheckStamina);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer es el valor guardado actual. Sin argumento sólo lee; con un argumento devuelve el valor después de aplicar las reglas anteriores. Este es un escenario, no el resultado del movimiento.


## Ejemplos

### Leer configuración

```vb
# Leer configuración
#
# Resistencia mínima para comandos de movimiento.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # No hay argumentos, el estado no cambia.
    # value es el valor numérico de esta configuración.

    VAR value = UO.moveCheckStamina()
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
# Resistencia mínima para comandos de movimiento.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # value=15. Entero >=0; negativo se convierte en 0. Cero desactiva la comprobación del umbral.
    # applied muestra el valor guardado, no el logro exitoso del objetivo.

    VAR applied = UO.moveCheckStamina(15)
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=15. Entero >=0; negativo se convierte en 0. Cero desactiva la comprobación del umbral.
- applied muestra el valor guardado, no el logro exitoso del objetivo.

### Aplicar a una sección del guión.

```vb
# Aplicar a una sección del guión.
#
# Resistencia mínima para comandos de movimiento.
#
# Integer es el valor guardado actual. Sin argumento sólo lee; con retornos de argumento
# el valor después de aplicar las reglas es mayor. Este es un escenario, no el resultado del movimiento.

SUB Main()
    # previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
    # El último comando restablece la configuración después del retorno del movimiento normal.

    VAR previous = UO.moveCheckStamina()
    UO.moveCheckStamina(15)
    VAR ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), TRUE, 0, FALSE, 0, 3000)
    UO.moveCheckStamina(previous)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous almacena la configuración original; NewMoveXY está limitado a 3000 ms.
- El último comando restablece la configuración después del retorno del movimiento normal.

---

[ru](API-UO-moveCheckStamina) · [en](API-UO-moveCheckStamina-en) · [uk](API-UO-moveCheckStamina-uk) · [de](API-UO-moveCheckStamina-de) · [fr](API-UO-moveCheckStamina-fr) · [it](API-UO-moveCheckStamina-it) · [es](API-UO-moveCheckStamina-es) · [zh-tw](API-UO-moveCheckStamina-zh-tw) · [ja](API-UO-moveCheckStamina-ja) · [ko](API-UO-moveCheckStamina-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
