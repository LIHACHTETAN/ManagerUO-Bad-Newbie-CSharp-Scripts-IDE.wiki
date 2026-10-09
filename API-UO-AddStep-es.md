# UO.AddStep

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega el valor pasado a la lista legacy `AddStep` del estado BASIC runtime. En la implementación actual, la llamada no mueve al personaje ni cambia de dirección.

## Sintaxis exacta

```text
UO.AddStep(directions:Any) -> Unit
```

## Parámetros

- `directions` — un valor que runtime convierte a texto y agrega a la lista compatibility `AddStep`. La dirección en sí no es interpretable.

## Devuelve

`Unit`. La llamada no devuelve un valor y no confirma el movimiento.

## Comportamiento

- Cada llamada agrega una representación de cadena del argumento a la lista `AddStep` del estado actual runtime. Esta entrada legacy no envía un comando de movimiento y no tiene un getter público en la implementación actual.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Agrega el valor pasado a la lista legacy `AddStep` del estado BASIC runtime. En la implementación actual, la llamada no mueve al personaje ni cambia de dirección. Cada llamada agrega una representación de cadena del argumento a la lista `AddStep` del estado actual runtime. Esta entrada legacy no envía un comando de movimiento y no tiene un getter público en la implementación actual.

```csharp
case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: `Unit`. La llamada no devuelve un valor y no confirma el movimiento.


## Ejemplos

### Escriba el valor en la lista legacy; el personaje no se mueve.

```vb
# Escriba el valor en la lista legacy; el personaje no se mueve.
#
# Agrega el valor pasado a la lista legacy `AddStep` del estado BASIC runtime. En la
# implementación actual, la llamada no mueve al personaje ni cambia de dirección.
#
# `Unit`. La llamada no devuelve un valor y no confirma el movimiento.

SUB Main()
    # Escriba el valor en la lista legacy; el personaje no se mueve.

    # Escriba el valor en la lista legacy; el personaje no se mueve.
    UO.AddStep(2)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Escriba el valor en la lista legacy; el personaje no se mueve.

### Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.

```vb
# Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.
#
# Agrega el valor pasado a la lista legacy `AddStep` del estado BASIC runtime. En la
# implementación actual, la llamada no mueve al personaje ni cambia de dirección.
#
# `Unit`. La llamada no devuelve un valor y no confirma el movimiento.

SUB Main()
    # Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.

    # Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.
    VAR legacyValue = 'east'
    UO.AddStep(legacyValue)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Pasar valor de texto: se almacena como un registro en lugar de ejecutarse como una dirección.

### Cada llamada agrega una entrada separada a AddStep del runtime actual.

```vb
# Cada llamada agrega una entrada separada a AddStep del runtime actual.
#
# Agrega el valor pasado a la lista legacy `AddStep` del estado BASIC runtime. En la
# implementación actual, la llamada no mueve al personaje ni cambia de dirección.
#
# `Unit`. La llamada no devuelve un valor y no confirma el movimiento.

SUB Main()
    # Cada llamada agrega una entrada separada a AddStep del runtime actual.

    # Cada llamada agrega una entrada separada a AddStep del runtime actual.
    UO.AddStep(1)
    UO.AddStep(2)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada llamada agrega una entrada separada a AddStep del runtime actual.

---

[ru](API-UO-AddStep) · [en](API-UO-AddStep-en) · [uk](API-UO-AddStep-uk) · [de](API-UO-AddStep-de) · [fr](API-UO-AddStep-fr) · [it](API-UO-AddStep-it) · [es](API-UO-AddStep-es) · [zh-tw](API-UO-AddStep-zh-tw) · [ja](API-UO-AddStep-ja) · [ko](API-UO-AddStep-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
