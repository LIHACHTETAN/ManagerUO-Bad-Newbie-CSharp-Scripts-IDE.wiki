# UO.DropCheckCoord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo.

## Sintaxis exacta

```text
UO.DropCheckCoord() -> Any
UO.DropCheckCoord(value:Any) -> Any
```

## Parámetros

- `value` — Valor opcional: 0 deshabilita, Integer distinto de cero lo habilita. Sin argumento, el estado sólo se lee.

## Devuelve

Integer 0/1 - estado actual después de una posible grabación; Ambas formas devuelven un número.

## Comportamiento

- MoveItemChecked, cuando se asigna a un terreno y la bandera está encendida, rechaza la distancia Chebyshev X/Y más que las celdas 2 del personaje. La verificación no cambia las coordenadas y no verifica el permiso del servidor para transferir. Las asignaciones de contenedores no se limitan a esta bandera.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo. El estado de `DropCheckCoord` es leído o cambiado. MoveItemChecked, cuando se asigna a un terreno y la bandera está encendida, rechaza la distancia Chebyshev X/Y más que las celdas 2 del personaje. La verificación no cambia las coordenadas y no verifica el permiso del servidor para transferir. Las asignaciones de contenedores no se limitan a esta bandera.

```csharp
case "dropcheckcoord":
                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;
                    return new InjectionValue(state.DropCheckCoord);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Integer 0/1 - estado actual después de una posible grabación; Ambas formas devuelven un número.


## Ejemplos

### Leer bandera

```vb
# Leer bandera
#
# Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo.
#
# Integer 0/1 - estado actual después de una posible grabación; Ambas formas devuelven un
# número.

SUB Main()
    # Leer devuelve la configuración normalizada actual.

    # Leer devuelve la configuración normalizada actual.
    VAR enabled = UO.DropCheckCoord()
    UO.Print(STR(enabled))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Leer devuelve la configuración normalizada actual.

### Habilitar protección de rango

```vb
# Habilitar protección de rango
#
# Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo.
#
# Integer 0/1 - estado actual después de una posible grabación; Ambas formas devuelven un
# número.

SUB Main()
    # Las transferencias terrestres a través de MoveItemChecked ahora están limitadas a dos
    # casillas.

    # Las transferencias terrestres a través de MoveItemChecked ahora están limitadas a dos casillas.
    VAR enabled = UO.DropCheckCoord(1)
    UO.Print(STR(enabled))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las transferencias terrestres a través de MoveItemChecked ahora están limitadas a dos casillas.

### Restaurar configuración

```vb
# Restaurar configuración
#
# Lee o cambia la verificación del rango de coordenadas al dejar caer objetos al suelo.
#
# Integer 0/1 - estado actual después de una posible grabación; Ambas formas devuelven un
# número.

SUB Main()
    # El valor original se guarda y se restaura explícitamente.

    # El valor original se guarda y se restaura explícitamente.
    VAR old = UO.DropCheckCoord()
    VAR temporary = UO.DropCheckCoord(0)
    VAR restored = UO.DropCheckCoord(old)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor original se guarda y se restaura explícitamente.

---

[ru](API-UO-DropCheckCoord) · [en](API-UO-DropCheckCoord-en) · [uk](API-UO-DropCheckCoord-uk) · [de](API-UO-DropCheckCoord-de) · [fr](API-UO-DropCheckCoord-fr) · [it](API-UO-DropCheckCoord-it) · [es](API-UO-DropCheckCoord-es) · [zh-tw](API-UO-DropCheckCoord-zh-tw) · [ja](API-UO-DropCheckCoord-ja) · [ko](API-UO-DropCheckCoord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
