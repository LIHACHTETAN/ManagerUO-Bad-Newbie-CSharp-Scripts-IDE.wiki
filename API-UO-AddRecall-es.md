# UO.AddRecall

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega el valor pasado a la lista legacy `AddRecall` del estado BASIC runtime. En la implementación actual, la llamada no utiliza el libro y no activa la teletransportación.

## Sintaxis exacta

```text
UO.AddRecall(bookSerial:Any) -> Unit
```

## Parámetros

- `bookSerial` — un valor de identificador que un script compatible guarda como una entrada de lista legacy. Runtime serializa el valor pasado en una cadena.

## Devuelve

`Unit`. La llamada no arroja resultado y no confirma la presencia del libro.

## Comportamiento

- El valor se agrega a la lista `AddRecall` del estado actual runtime. En ClassicUO, este compatibility-list no envía comandos de juego y no tiene un getter público documentado para leer.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Agrega el valor pasado a la lista legacy `AddRecall` del estado BASIC runtime. En la implementación actual, la llamada no utiliza el libro y no activa la teletransportación. El valor se agrega a la lista `AddRecall` del estado actual runtime. En ClassicUO, este compatibility-list no envía comandos de juego y no tiene un getter público documentado para leer.

```csharp
case "addrecall":
                case "addstep":
                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: `Unit`. La llamada no arroja resultado y no confirma la presencia del libro.


## Ejemplos

### Guarde el valor como datos compatibility, no ejecute Recall.

```vb
# Guarde el valor como datos compatibility, no ejecute Recall.
#
# Agrega el valor pasado a la lista legacy `AddRecall` del estado BASIC runtime. En la
# implementación actual, la llamada no utiliza el libro y no activa la teletransportación.
#
# `Unit`. La llamada no arroja resultado y no confirma la presencia del libro.

SUB Main()
    # Guarde el valor como datos compatibility, no ejecute Recall.

    # Guarde el valor como datos compatibility, no ejecute Recall.
    UO.AddRecall('0x40012345')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guarde el valor como datos compatibility, no ejecute Recall.

### Pase el identificador a través de una variable de cadena.

```vb
# Pase el identificador a través de una variable de cadena.
#
# Agrega el valor pasado a la lista legacy `AddRecall` del estado BASIC runtime. En la
# implementación actual, la llamada no utiliza el libro y no activa la teletransportación.
#
# `Unit`. La llamada no arroja resultado y no confirma la presencia del libro.

SUB Main()
    # Pase el identificador a través de una variable de cadena.

    # Pase el identificador a través de una variable de cadena.
    VAR bookSerial = '0x40012345'
    UO.AddRecall(bookSerial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Pase el identificador a través de una variable de cadena.

### Cada llamada agrega una entrada separada a AddRecall del runtime actual.

```vb
# Cada llamada agrega una entrada separada a AddRecall del runtime actual.
#
# Agrega el valor pasado a la lista legacy `AddRecall` del estado BASIC runtime. En la
# implementación actual, la llamada no utiliza el libro y no activa la teletransportación.
#
# `Unit`. La llamada no arroja resultado y no confirma la presencia del libro.

SUB Main()
    # Cada llamada agrega una entrada separada a AddRecall del runtime actual.

    # Cada llamada agrega una entrada separada a AddRecall del runtime actual.
    UO.AddRecall('0x40012345')
    UO.AddRecall('0x40012346')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada llamada agrega una entrada separada a AddRecall del runtime actual.

---

[ru](API-UO-AddRecall) · [en](API-UO-AddRecall-en) · [uk](API-UO-AddRecall-uk) · [de](API-UO-AddRecall-de) · [fr](API-UO-AddRecall-fr) · [it](API-UO-AddRecall-it) · [es](API-UO-AddRecall-es) · [zh-tw](API-UO-AddRecall-zh-tw) · [ja](API-UO-AddRecall-ja) · [ko](API-UO-AddRecall-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
