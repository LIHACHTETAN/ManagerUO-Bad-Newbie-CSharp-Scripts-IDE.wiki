# UO.AddGumpIgnoreBySerial

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega serial gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.

## Sintaxis exacta

```text
UO.AddGumpIgnoreBySerial(Serial:Any) -> Unit
```

## Parámetros

- `Serial` — numérico serial gump, que devuelve `UO.GetGumpInfo`.

## Devuelve

`Unit`. Agregar serial no cierra la ventana ni confirma que el servidor la haya procesado.

## Comportamiento

- La lista se almacena en el estado actual BASIC runtime. Si el serial del gump actual coincide, el `UO.GetGumpInfo(index)` posterior devuelve una matriz vacía. El comando no cierra gump ni cambia la lista de ventanas visibles. `UO.ClearGumpsIgnore()` borra las excepciones tanto para serial como para ID.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Agrega serial gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`. El estado de `IgnoredGumpSerials` es leído o cambiado. La lista se almacena en el estado actual BASIC runtime. Si el serial del gump actual coincide, el `UO.GetGumpInfo(index)` posterior devuelve una matriz vacía. El comando no cierra gump y no cambia la lista de ventanas visibles. `UO.ClearGumpsIgnore()` borra las excepciones tanto para serial como para ID.

```csharp
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: `Unit`. Agregar serial no cierra la ventana ni confirma que el servidor la haya procesado.


## Ejemplos

### Excluya gump con serial 1073741824 del resultado de UO.GetGumpInfo.

```vb
# Excluya gump con serial 1073741824 del resultado de UO.GetGumpInfo.
#
# Agrega serial gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.
#
# `Unit`. Agregar serial no cierra la ventana ni confirma que el servidor la haya procesado.

SUB Main()
    # Excluya gump con serial 1073741824 del resultado de UO.GetGumpInfo.

    # Excluya gump con serial 1073741824 del resultado de UO.GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Excluya gump con serial 1073741824 del resultado de UO.GetGumpInfo.

### Pase serial desde la variable.

```vb
# Pase serial desde la variable.
#
# Agrega serial gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.
#
# `Unit`. Agregar serial no cierra la ventana ni confirma que el servidor la haya procesado.

SUB Main()
    # Pase serial desde la variable.

    # Pase serial desde la variable.
    VAR ignoredSerial = 1073741824
    UO.AddGumpIgnoreBySerial(ignoredSerial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Pase serial desde la variable.

### Excluir dos serial gump de la emisión de GetGumpInfo.

```vb
# Excluir dos serial gump de la emisión de GetGumpInfo.
#
# Agrega serial gump a la lista de exclusión local utilizada por `UO.GetGumpInfo`.
#
# `Unit`. Agregar serial no cierra la ventana ni confirma que el servidor la haya procesado.

SUB Main()
    # Excluir dos serial gump de la emisión de GetGumpInfo.

    # Excluir dos serial gump de la emisión de GetGumpInfo.
    UO.AddGumpIgnoreBySerial(1073741824)
    UO.AddGumpIgnoreBySerial(1073741825)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Excluir dos serial gump de la emisión de GetGumpInfo.

---

[ru](API-UO-AddGumpIgnoreBySerial) · [en](API-UO-AddGumpIgnoreBySerial-en) · [uk](API-UO-AddGumpIgnoreBySerial-uk) · [de](API-UO-AddGumpIgnoreBySerial-de) · [fr](API-UO-AddGumpIgnoreBySerial-fr) · [it](API-UO-AddGumpIgnoreBySerial-it) · [es](API-UO-AddGumpIgnoreBySerial-es) · [zh-tw](API-UO-AddGumpIgnoreBySerial-zh-tw) · [ja](API-UO-AddGumpIgnoreBySerial-ja) · [ko](API-UO-AddGumpIgnoreBySerial-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
