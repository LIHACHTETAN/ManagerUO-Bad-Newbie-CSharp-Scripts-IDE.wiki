# UO.AddGumpIgnoreByID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega el valor numérico ID gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.

## Sintaxis exacta

```text
UO.AddGumpIgnoreByID(ID:Any) -> Unit
```

## Parámetros

- `ID` — numérico ID gump, que devuelve `UO.GetGumpInfo`.

## Devuelve

`Unit`. Agregar ID no cierra la ventana ni confirma que el servidor la haya procesado.

## Comportamiento

- La lista se almacena en el estado actual BASIC runtime. Si el ID del gump actual coincide, el `UO.GetGumpInfo(index)` posterior devuelve una matriz vacía. El comando no cierra gump ni cambia la lista de ventanas visibles. `UO.ClearGumpsIgnore()` borra las excepciones tanto para ID como para serial.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Agrega el valor numérico ID gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`. El estado de `IgnoredGumpIds` es leído o cambiado. La lista se almacena en el estado actual BASIC runtime. Si el ID del gump actual coincide, el `UO.GetGumpInfo(index)` posterior devuelve una matriz vacía. El comando no cierra gump y no cambia la lista de ventanas visibles. `UO.ClearGumpsIgnore()` borra las excepciones tanto para ID como para serial.

```csharp
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: `Unit`. Agregar ID no cierra la ventana ni confirma que el servidor la haya procesado.


## Ejemplos

### Excluya gump con ID 123 del resultado de UO.GetGumpInfo.

```vb
# Excluya gump con ID 123 del resultado de UO.GetGumpInfo.
#
# Agrega el valor numérico ID gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.
#
# `Unit`. Agregar ID no cierra la ventana ni confirma que el servidor la haya procesado.

SUB Main()
    # Excluya gump con ID 123 del resultado de UO.GetGumpInfo.

    # Excluya gump con ID 123 del resultado de UO.GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Excluya gump con ID 123 del resultado de UO.GetGumpInfo.

### Guarde ID en una variable antes de agregar una excepción.

```vb
# Guarde ID en una variable antes de agregar una excepción.
#
# Agrega el valor numérico ID gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.
#
# `Unit`. Agregar ID no cierra la ventana ni confirma que el servidor la haya procesado.

SUB Main()
    # Guarde ID en una variable antes de agregar una excepción.

    # Guarde ID en una variable antes de agregar una excepción.
    VAR ignoredId = 123
    UO.AddGumpIgnoreByID(ignoredId)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guarde ID en una variable antes de agregar una excepción.

### Añade algo de ID; cada excepción afecta a GetGumpInfo.

```vb
# Añade algo de ID; cada excepción afecta a GetGumpInfo.
#
# Agrega el valor numérico ID gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.
#
# `Unit`. Agregar ID no cierra la ventana ni confirma que el servidor la haya procesado.

SUB Main()
    # Añade algo de ID; cada excepción afecta a GetGumpInfo.

    # Añade algo de ID; cada excepción afecta a GetGumpInfo.
    UO.AddGumpIgnoreByID(123)
    UO.AddGumpIgnoreByID(456)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Añade algo de ID; cada excepción afecta a GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreByID) · [en](API-UO-AddGumpIgnoreByID-en) · [uk](API-UO-AddGumpIgnoreByID-uk) · [de](API-UO-AddGumpIgnoreByID-de) · [fr](API-UO-AddGumpIgnoreByID-fr) · [it](API-UO-AddGumpIgnoreByID-it) · [es](API-UO-AddGumpIgnoreByID-es) · [zh-tw](API-UO-AddGumpIgnoreByID-zh-tw) · [ja](API-UO-AddGumpIgnoreByID-ja) · [ko](API-UO-AddGumpIgnoreByID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
