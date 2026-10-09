# UO.GetInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve el nombre del personaje solo para el selector exacto character.

## Sintaxis exacta

```text
UO.GetInfo(arg:String) -> String
```

## Parámetros

- `arg` — String. El valor exacto que distingue entre mayúsculas y minúsculas character llama a GetName("self"); cualquier otro valor no se reconoce.

## Devuelve

String: el nombre de tu personaje para character; literal de cadena UNKNOWN para todos los demás argumentos. Si no hay ningún carácter, el nombre puede estar vacío.

## Comportamiento

- La comparación StringComparison.Ordinal distingue entre mayúsculas y minúsculas. Solo se admite el selector character. El comando no realiza solicitudes de red: lee el nombre del modelo de carácter local. La ventana FillInfoWindow se controla por separado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetInfo

Devuelve el nombre del personaje solo para el selector exacto character. La comparación StringComparison.Ordinal distingue entre mayúsculas y minúsculas. Solo se admite el selector character. El comando no realiza solicitudes de red: lee el nombre del modelo de carácter local. La ventana FillInfoWindow se controla por separado.

```csharp
private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");

            return "UNKNOWN";
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetInfo`.

Resultado del comando externo: String - el nombre de tu personaje para character; literal de cadena UNKNOWN para todos los demás argumentos. Si no hay ningún carácter, el nombre puede estar vacío.


## Ejemplos

### Nombre del personaje

```vb
# Nombre del personaje
#
# Devuelve el nombre del personaje solo para el selector exacto character.
#
# String: el nombre de tu personaje para character; literal de cadena UNKNOWN para todos los
# demás argumentos. Si no hay ningún carácter, el nombre puede estar vacío.

SUB Main()
    # El literal exacto character dice self.

    # El literal exacto character dice self.
    VAR name = UO.GetInfo('character')
    UO.Print(name)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El literal exacto character dice self.

### Registro diferente

```vb
# Registro diferente
#
# Devuelve el nombre del personaje solo para el selector exacto character.
#
# String: el nombre de tu personaje para character; literal de cadena UNKNOWN para todos los
# demás argumentos. Si no hay ningún carácter, el nombre puede estar vacío.

SUB Main()
    # Character no coincide y devuelve UNKNOWN.

    # Character no coincide y devuelve UNKNOWN.
    VAR value = UO.GetInfo('Character')
    UO.Print(value)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Character no coincide y devuelve UNKNOWN.

### Selector desconocido

```vb
# Selector desconocido
#
# Devuelve el nombre del personaje solo para el selector exacto character.
#
# String: el nombre de tu personaje para character; literal de cadena UNKNOWN para todos los
# demás argumentos. Si no hay ningún carácter, el nombre puede estar vacío.

SUB Main()
    # Esta implementación no admite profile.

    # Esta implementación no admite profile.
    VAR value = UO.GetInfo('profile')
    UO.Print(value)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Esta implementación no admite profile.

---

[ru](API-UO-GetInfo) · [en](API-UO-GetInfo-en) · [uk](API-UO-GetInfo-uk) · [de](API-UO-GetInfo-de) · [fr](API-UO-GetInfo-fr) · [it](API-UO-GetInfo-it) · [es](API-UO-GetInfo-es) · [zh-tw](API-UO-GetInfo-zh-tw) · [ja](API-UO-GetInfo-ja) · [ko](API-UO-GetInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
