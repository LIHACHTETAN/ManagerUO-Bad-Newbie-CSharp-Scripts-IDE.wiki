# UO.BandageSelf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Coloca al personaje como wait-target y utiliza una venda del tipo `0x0E21` seleccionada de la mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el servidor.

## Sintaxis exacta

```text
UO.BandageSelf() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

`Unit`. El método no devuelve el estado del tratamiento y no espera a que se complete el vendaje.

## Comportamiento

- Runtime establece el objetivo en `Self`, luego busca en la mochila el elemento de tipo `0x0E21` que más se parezca a cualquier hue y lo usa. Si no se encuentra el vendaje, la búsqueda lo informa en el registro del sistema; el resultado de la búsqueda no se devuelve al script de llamada. La posibilidad y el resultado del tratamiento dependen del estado servidor del personaje.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BandageSelf

Coloca al personaje como wait-target y utiliza una venda del tipo `0x0E21` seleccionada de la mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el servidor. Runtime establece el objetivo en `Self`, luego busca en la mochila el elemento de tipo `0x0E21` que más se parezca a cualquier hue y lo usa. Si no se encuentra el vendaje, la búsqueda lo informa en el registro del sistema; el resultado de la búsqueda no se devuelve al script de llamada. La posibilidad y el resultado del tratamiento dependen del estado servidor del personaje.

```csharp
public void BandageSelf()
        {
            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));
            if (foundBandages != string.Empty)
            {
                WaitTargetSelf();
                UseObject(foundBandages);
            }
            else
                SystemMessage("No bandages found.");
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BandageSelf`.

Resultado del comando externo: `Unit`. El método no devuelve el estado del tratamiento y no espera a que se complete el vendaje.


## Ejemplos

### Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.

```vb
# Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.
#
# Coloca al personaje como wait-target y utiliza una venda del tipo `0x0E21` seleccionada de la
# mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el
# servidor.
#
# `Unit`. El método no devuelve el estado del tratamiento y no espera a que se complete el
# vendaje.

SUB Main()
    # Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.

    # Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.
    UO.BandageSelf()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Usa el vendaje que se encuentra en la mochila sobre ti mismo una vez.

### Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento.

```vb
# Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del
# tratamiento.
#
# Coloca al personaje como wait-target y utiliza una venda del tipo `0x0E21` seleccionada de la
# mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el
# servidor.
#
# `Unit`. El método no devuelve el estado del tratamiento y no espera a que se complete el
# vendaje.

SUB Main()
    # Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del
    # tratamiento.

    # Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento.
    IF UO.Connected THEN
        UO.BandageSelf()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero verifique la conexión y luego envíe la acción; la llamada no espera al final del tratamiento.

### El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.

```vb
# El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.
#
# Coloca al personaje como wait-target y utiliza una venda del tipo `0x0E21` seleccionada de la
# mochila. La operación es enviada por el cliente y ejecutada de forma asincrónica por el
# servidor.
#
# `Unit`. El método no devuelve el estado del tratamiento y no espera a que se complete el
# vendaje.

SUB ApplyBandage()
    # El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.
    UO.BandageSelf()
END SUB

SUB Main()
    # El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.

    ApplyBandage()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El procedimiento sólo informa del uso del vendaje y no informa del éxito del tratamiento.

---

[ru](API-UO-BandageSelf) · [en](API-UO-BandageSelf-en) · [uk](API-UO-BandageSelf-uk) · [de](API-UO-BandageSelf-de) · [fr](API-UO-BandageSelf-fr) · [it](API-UO-BandageSelf-it) · [es](API-UO-BandageSelf-es) · [zh-tw](API-UO-BandageSelf-zh-tw) · [ja](API-UO-BandageSelf-ja) · [ko](API-UO-BandageSelf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
