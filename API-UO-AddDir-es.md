# UO.AddDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega una entrada de cadena a la lista legacy `AddDir` del estado BASIC runtime. En la implementación actual, esto no es un comando de movimiento ni un cambio en la dirección del personaje.

## Sintaxis exacta

```text
UO.AddDir(directions:Any) -> Unit
```

## Parámetros

- `directions` — una cadena almacenada en la lista legacy. El significado y el formato del valor dependen del script compatible que lo utilice.

## Devuelve

`Unit`. El asiento añadido no es confirmación del movimiento.

## Comportamiento

- El valor se agrega a la lista `AddDir` del estado actual runtime. La llamada en sí no transmite un paquete de movimiento, no mueve el carácter y no tiene un getter público documentado para leer esta lista.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Agrega una entrada de cadena a la lista legacy `AddDir` del estado BASIC runtime. En la implementación actual, esto no es un comando de movimiento ni un cambio en la dirección del personaje. El valor se agrega a la lista `AddDir` del estado actual runtime. La llamada en sí no transmite un paquete de movimiento, no mueve el carácter y no tiene un getter público documentado para leer esta lista.

```csharp
case "adddir":
                case "addfindlist":
                case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: `Unit`. El asiento añadido no es confirmación del movimiento.


## Ejemplos

### Guarde la dirección como una entrada legacy compatible sin mover el personaje.

```vb
# Guarde la dirección como una entrada legacy compatible sin mover el personaje.
#
# Agrega una entrada de cadena a la lista legacy `AddDir` del estado BASIC runtime. En la
# implementación actual, esto no es un comando de movimiento ni un cambio en la dirección del
# personaje.
#
# `Unit`. El asiento añadido no es confirmación del movimiento.

SUB Main()
    # Guarde la dirección como una entrada legacy compatible sin mover el personaje.

    # Guarde la dirección como una entrada legacy compatible sin mover el personaje.
    UO.AddDir('E')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guarde la dirección como una entrada legacy compatible sin mover el personaje.

### Pase el valor de la variable a la lista legacy AddDir.

```vb
# Pase el valor de la variable a la lista legacy AddDir.
#
# Agrega una entrada de cadena a la lista legacy `AddDir` del estado BASIC runtime. En la
# implementación actual, esto no es un comando de movimiento ni un cambio en la dirección del
# personaje.
#
# `Unit`. El asiento añadido no es confirmación del movimiento.

SUB Main()
    # Pase el valor de la variable a la lista legacy AddDir.

    # Pase el valor de la variable a la lista legacy AddDir.
    VAR directionEntry = 'north-east'
    UO.AddDir(directionEntry)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Pase el valor de la variable a la lista legacy AddDir.

### Cada llamada agrega otra entrada de cadena al estado runtime.

```vb
# Cada llamada agrega otra entrada de cadena al estado runtime.
#
# Agrega una entrada de cadena a la lista legacy `AddDir` del estado BASIC runtime. En la
# implementación actual, esto no es un comando de movimiento ni un cambio en la dirección del
# personaje.
#
# `Unit`. El asiento añadido no es confirmación del movimiento.

SUB AddLegacyDirection(entry AS String)
    # Cada llamada agrega otra entrada de cadena al estado runtime.
    UO.AddDir(entry)
END SUB

SUB Main()
    # Cada llamada agrega otra entrada de cadena al estado runtime.
    # El procedimiento auxiliar tampoco envía un comando de movimiento.

    # El procedimiento auxiliar tampoco envía un comando de movimiento.
    AddLegacyDirection('W')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada llamada agrega otra entrada de cadena al estado runtime.
- El procedimiento auxiliar tampoco envía un comando de movimiento.

---

[ru](API-UO-AddDir) · [en](API-UO-AddDir-en) · [uk](API-UO-AddDir-uk) · [de](API-UO-AddDir-de) · [fr](API-UO-AddDir-fr) · [it](API-UO-AddDir-it) · [es](API-UO-AddDir-es) · [zh-tw](API-UO-AddDir-zh-tw) · [ja](API-UO-AddDir-ja) · [ko](API-UO-AddDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
