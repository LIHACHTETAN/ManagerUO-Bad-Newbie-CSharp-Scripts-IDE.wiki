# UO.ApiNameExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba un nombre nativo invocable.

## Sintaxis exacta

```text
UO.ApiNameExists(name:String) -> Integer
```

## Parámetros

- `name` — String obligatoria: nombre registrado exacto, no expresión de llamada. Ignora mayúsculas y espacios exteriores; no añade UO. Vacío/desconocido devuelve 0. Excluye procedimientos del usuario.

## Devuelve

Integer 1 si existe el registro, si no 0; permite comparar con TRUE/FALSE o 1/0. No confirma objetos, acciones ni permisos del servidor.

## Comportamiento

- No se distingue entre mayúsculas y minúsculas. InjectionApi registra Basic sin prefijo, InjectionApiUO el juego con UO. Una llamada corta antigua produce SC005 con sugerencia UO.; no se ejecuta una sustitución implícita. Los valores de atributos también requieren UO. ApiNameExists, ApiSignatureExists y ApiParameterExists quitan espacios exteriores y comprueban el nombre registrado exacto sin añadir prefijo. Consultan metadatos, no el servidor. No se implementa el operador de reflexión VB.NET GetType(TypeName).

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ApiNameExists

Comprueba el registro del nombre de la función nativa que se llama. El caso de los nombres no es importante. InjectionApi registra la biblioteca Basic sin prefijo, InjectionApiUO registra llamadas de juegos con UO. Con la llamada corta anterior, el analizador genera SC005 y sugiere el reemplazo registrado UO.; no hay ejecución oculta de la llamada anterior. Los valores de estadísticas de caracteres también requieren UO. ApiNameExists, ApiSignatureExists y ApiParameterExists eliminan los espacios alrededor de los bordes y verifican el nombre registrado exacto sin agregar un prefijo. Esta es una verificación de metadatos, no del estado del servidor. El operador de reflexión VB.NET GetType(TypeName) no está implementado en el motor.

```csharp
public int ApiNameExists(string name)
        {
            string normalized = NormalizeApiName(name);
            return metadata.NativeSubrutines.Any(definition =>
                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ApiNameExists`.

Resultado del comando externo: Integer 1 si existe registro, en caso contrario 0. Se aceptan comparaciones con TRUE/FALSE o 1/0. El resultado no confirma la existencia del objeto del juego, el éxito de la acción ni la resolución del servidor.


## Ejemplos

### UO.ApiNameExists — 1

```vb
# UO.ApiNameExists — 1
#
# Comprueba un nombre nativo invocable.
#
# Integer 1 si existe el registro, si no 0; permite comparar con TRUE/FALSE o 1/0. No confirma
# objetos, acciones ni permisos del servidor.

SUB Main()
    # El primer ejemplo comprueba un nombre UO. explícito y devuelve 1. El nombre y la cantidad
    # requerida aparecen en la llamada.

    RETURN UO.ApiNameExists('UO.GetType')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer ejemplo comprueba un nombre UO. explícito y devuelve 1. El nombre y la cantidad requerida aparecen en la llamada.

### UO.ApiNameExists — 2

```vb
# UO.ApiNameExists — 2
#
# Comprueba un nombre nativo invocable.
#
# Integer 1 si existe el registro, si no 0; permite comparar con TRUE/FALSE o 1/0. No confirma
# objetos, acciones ni permisos del servidor.

SUB Main()
    # El segundo comprueba Basic o un selector: Int(value) existe, Int() no; backpack es un
    # selector. Resultado 1 o "1:0" según las llamadas.

    VAR name = 'CInt'
    RETURN UO.ApiNameExists(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El segundo comprueba Basic o un selector: Int(value) existe, Int() no; backpack es un selector. Resultado 1 o "1:0" según las llamadas.

### UO.ApiNameExists — 3

```vb
# UO.ApiNameExists — 3
#
# Comprueba un nombre nativo invocable.
#
# Integer 1 si existe el registro, si no 0; permite comparar con TRUE/FALSE o 1/0. No confirma
# objetos, acciones ni permisos del servidor.

SUB Main()
    # El tercero define el auxiliar completo y compara una forma corta eliminada o aridad ausente
    # con una válida. name, first, second, count pasan nombres/cantidad sin cambios. Resultado 0
    # para llamadas y "0:1" para valores.

    RETURN HasBoth('GetType','UO.GetType')
END SUB

FUNCTION HasBoth(first,second)
    RETURN UO.ApiNameExists(first) AndAlso UO.ApiNameExists(second)
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- El tercero define el auxiliar completo y compara una forma corta eliminada o aridad ausente con una válida. name, first, second, count pasan nombres/cantidad sin cambios. Resultado 0 para llamadas y "0:1" para valores.

---

[ru](API-UO-ApiNameExists) · [en](API-UO-ApiNameExists-en) · [uk](API-UO-ApiNameExists-uk) · [de](API-UO-ApiNameExists-de) · [fr](API-UO-ApiNameExists-fr) · [it](API-UO-ApiNameExists-it) · [es](API-UO-ApiNameExists-es) · [zh-tw](API-UO-ApiNameExists-zh-tw) · [ja](API-UO-ApiNameExists-ja) · [ko](API-UO-ApiNameExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
