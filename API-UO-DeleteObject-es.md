# UO.DeleteObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina el nombre del objeto almacenado de la tabla runtime.

## Sintaxis exacta

```text
UO.DeleteObject(name:String) -> Unit
```

## Parámetros

- `name` — Nombre String en la tabla Objects; Sólo se elimina esta entrada.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Cuando se encuentra un nombre, elimina la entrada e imprime una confirmación; si falta el nombre, imprime el mensaje not found. El objeto del servidor y su contenido no se eliminan.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. DeleteObject

Elimina el nombre del objeto almacenado de la tabla runtime. En esta etapa, se llama a `TryGet`, `Remove`. Cuando se encuentra un nombre, elimina la entrada e imprime una confirmación; si falta el nombre, imprime el mensaje not found. El objeto del servidor y su contenido no se eliminan.

```csharp
public void DeleteObject(string name)
        {
            if (objects.TryGet(name, out int value))
            {
                objects.Remove(name);
                SystemMessage($"Object {name} has been deleted");
            }
            else
                SystemMessage($"Object {name} not found");
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DeleteObject`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Eliminar nombre creado

```vb
# Eliminar nombre creado
#
# Elimina el nombre del objeto almacenado de la tabla runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Solo se elimina la conexión entre temporary y serial del personaje.

    # Solo se elimina la conexión entre temporary y serial del personaje.
    UO.AddObject('temporary',UO.Self())
    UO.DeleteObject('temporary')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Solo se elimina la conexión entre temporary y serial del personaje.

### Nombre faltante

```vb
# Nombre faltante
#
# Elimina el nombre del objeto almacenado de la tabla runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Un nombre faltante provoca un mensaje de diagnóstico.

    # Un nombre faltante provoca un mensaje de diagnóstico.
    UO.DeleteObject('missing-example-name')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un nombre faltante provoca un mensaje de diagnóstico.

### Nombre de la tienda en variable

```vb
# Nombre de la tienda en variable
#
# Elimina el nombre del objeto almacenado de la tabla runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La variable String especifica la entrada exacta que se eliminará.

    # La variable String especifica la entrada exacta que se eliminará.
    VAR name = 'temporary'
    UO.AddObject(name,UO.Self())
    UO.DeleteObject(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La variable String especifica la entrada exacta que se eliminará.

---

[ru](API-UO-DeleteObject) · [en](API-UO-DeleteObject-en) · [uk](API-UO-DeleteObject-uk) · [de](API-UO-DeleteObject-de) · [fr](API-UO-DeleteObject-fr) · [it](API-UO-DeleteObject-it) · [es](API-UO-DeleteObject-es) · [zh-tw](API-UO-DeleteObject-zh-tw) · [ja](API-UO-DeleteObject-ja) · [ko](API-UO-DeleteObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
