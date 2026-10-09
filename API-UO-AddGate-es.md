# UO.AddGate

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega el valor pasado a la lista legacy `AddGate` del estado BASIC runtime. En la implementación actual, la llamada no abre la puerta ni activa la teletransportación.

## Sintaxis exacta

```text
UO.AddGate(bookSerial:Any) -> Unit
```

## Parámetros

- `bookSerial` — un valor de identificador que un script compatible guarda como una entrada de lista legacy. En el runtime actual, el valor se serializa en una cadena; El comando no verifica la existencia de un objeto en el mundo.

## Devuelve

`Unit`. El equipo no confirma la disponibilidad del libro ni la creación del portal del juego.

## Comportamiento

- El valor se agrega a la lista `AddGate` del estado actual runtime. En ClassicUO, este compatibility-list no desencadena una acción de juego y no tiene un getter público documentado para leer.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Agrega el valor pasado a la lista legacy `AddGate` del estado BASIC runtime. En la implementación actual, la llamada no abre la puerta ni activa la teletransportación. El valor se agrega a la lista `AddGate` del estado actual runtime. En ClassicUO, este compatibility-list no activa la acción del juego y no tiene un getter público documentado para leer.

```csharp
case "addgate":
                case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: `Unit`. El equipo no confirma la disponibilidad del libro ni la creación del portal del juego.


## Ejemplos

### Guarde la identificación como datos legacy sin abrir la puerta.

```vb
# Guarde la identificación como datos legacy sin abrir la puerta.
#
# Agrega el valor pasado a la lista legacy `AddGate` del estado BASIC runtime. En la
# implementación actual, la llamada no abre la puerta ni activa la teletransportación.
#
# `Unit`. El equipo no confirma la disponibilidad del libro ni la creación del portal del juego.

SUB Main()
    # Guarde la identificación como datos legacy sin abrir la puerta.

    # Guarde la identificación como datos legacy sin abrir la puerta.
    UO.AddGate('0x40012345')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guarde la identificación como datos legacy sin abrir la puerta.

### Utilice el valor de la cadena pasada a un script compatible.

```vb
# Utilice el valor de la cadena pasada a un script compatible.
#
# Agrega el valor pasado a la lista legacy `AddGate` del estado BASIC runtime. En la
# implementación actual, la llamada no abre la puerta ni activa la teletransportación.
#
# `Unit`. El equipo no confirma la disponibilidad del libro ni la creación del portal del juego.

SUB Main()
    # Utilice el valor de la cadena pasada a un script compatible.

    # Utilice el valor de la cadena pasada a un script compatible.
    VAR bookSerial = '0x40012345'
    UO.AddGate(bookSerial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Utilice el valor de la cadena pasada a un script compatible.

### Escriba el valor en la lista runtime AddGate.

```vb
# Escriba el valor en la lista runtime AddGate.
#
# Agrega el valor pasado a la lista legacy `AddGate` del estado BASIC runtime. En la
# implementación actual, la llamada no abre la puerta ni activa la teletransportación.
#
# `Unit`. El equipo no confirma la disponibilidad del libro ni la creación del portal del juego.

SUB RememberGateBook(bookSerial AS String)
    # Escriba el valor en la lista runtime AddGate.
    UO.AddGate(bookSerial)
END SUB

SUB Main()
    # Escriba el valor en la lista runtime AddGate.
    # La llamada almacena datos compatibility; No usa el libro en el mundo.

    # La llamada almacena datos compatibility; No usa el libro en el mundo.
    RememberGateBook('0x40012345')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Escriba el valor en la lista runtime AddGate.
- La llamada almacena datos compatibility; No usa el libro en el mundo.

---

[ru](API-UO-AddGate) · [en](API-UO-AddGate-en) · [uk](API-UO-AddGate-uk) · [de](API-UO-AddGate-de) · [fr](API-UO-AddGate-fr) · [it](API-UO-AddGate-it) · [es](API-UO-AddGate-es) · [zh-tw](API-UO-AddGate-zh-tw) · [ja](API-UO-AddGate-ja) · [ko](API-UO-AddGate-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
