# UO.Forget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sin mensaje, elimina el nombre almacenado de runtime Objects.

## Sintaxis exacta

```text
UO.Forget(name:Any) -> Unit
```

## Parámetros

- `name` — El nombre del registro que se convierte a String.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- El hilo llama state.Objects.Remove. A diferencia de DeleteObject, este formulario no imprime una confirmación ni informa que falta un nombre. El objeto del mundo del juego no se elimina.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Sin mensaje, elimina el nombre almacenado de runtime Objects. El estado de `Objects` es leído o cambiado. El hilo llama state.Objects.Remove. A diferencia de DeleteObject, este formulario no imprime una confirmación ni informa que falta un nombre. El objeto del mundo del juego no se elimina.

```csharp
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Eliminar nombre temporal

```vb
# Eliminar nombre temporal
#
# Sin mensaje, elimina el nombre almacenado de runtime Objects.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Sólo se elimina la asociación del nombre con serial.

    # Sólo se elimina la asociación del nombre con serial.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo se elimina la asociación del nombre con serial.

### Nombre faltante

```vb
# Nombre faltante
#
# Sin mensaje, elimina el nombre almacenado de runtime Objects.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Se permite un nombre faltante sin mensaje.

    # Se permite un nombre faltante sin mensaje.
    UO.Forget('missing-example-name')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se permite un nombre faltante sin mensaje.

### Nombre de variable

```vb
# Nombre de variable
#
# Sin mensaje, elimina el nombre almacenado de runtime Objects.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La eliminación se aplica a la línea exacta name.

    # La eliminación se aplica a la línea exacta name.
    VAR name = 'temporary'
    UO.EasyObject(name,UO.Self())
    UO.Forget(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La eliminación se aplica a la línea exacta name.

---

[ru](API-UO-Forget) · [en](API-UO-Forget-en) · [uk](API-UO-Forget-uk) · [de](API-UO-Forget-de) · [fr](API-UO-Forget-fr) · [it](API-UO-Forget-it) · [es](API-UO-Forget-es) · [zh-tw](API-UO-Forget-zh-tw) · [ja](API-UO-Forget-ja) · [ko](API-UO-Forget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
