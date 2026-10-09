# UO.WorldNum

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el número de tarjeta actual del modelo del cliente.

## Sintaxis exacta

```text
UO.WorldNum() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - índice de la tarjeta actual del cliente, generalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0 es una tarjeta completa, no un signo de error.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el número de tarjeta actual del modelo del cliente.

Formularios registrados:
```text
UO.WorldNum() -> Any
```

Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.

Fragmento probado C#:
```csharp
case "worldnum": return new InjectionValue(bridge.WorldNumber);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer - índice de la tarjeta actual del cliente, generalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0 es una tarjeta completa, no un signo de error.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee el número de tarjeta actual del modelo del cliente.
#
# Integer - índice de la tarjeta actual del cliente, generalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0—
# Un mapa completo, no una señal de error.

SUB Main()
    # La llamada sin argumentos se refiere a self. El número de tarjeta actual se almacena en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    VAR value = UO.WorldNum()
    UO.Print('WorldNum: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sin argumentos se refiere a self. El número de tarjeta actual se almacena en value.
- STR convierte el número para la salida y no cambia el significado del resultado.

### Usar valor en la validación de la aplicación.

```vb
# Usar valor en la validación de la aplicación.
#
# Lee el número de tarjeta actual del modelo del cliente.
#
# Integer - índice de la tarjeta actual del cliente, generalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0—
# Un mapa completo, no una señal de error.

SUB Main()
    # El valor se lee una vez sin ningún argumento. El número de tarjeta actual se utiliza en el modo mostrado.
    # cálculo o condición.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo guarda el servidor.
    # unidades y limitaciones descritas anteriormente.

    VAR value = UO.WorldNum()
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value)
    UO.Print('Land record length: ' + STR(GetArrayLength(land)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor se lee una vez sin ningún argumento. El número de tarjeta actual se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

### Ver el cambio en un segundo

```vb
# Ver el cambio en un segundo
#
# Lee el número de tarjeta actual del modelo del cliente.
#
# Integer - índice de la tarjeta actual del cliente, generalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas,
# 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0—
# Un mapa completo, no una señal de error.

SUB Main()
    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) da una pausa en milisegundos
    # entre imágenes.
    # El cambio comparado es el número de la tarjeta actual. Un ejemplo no cambia nada en el mundo y no se hace esperar
    # infinitamente. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

    VAR before = UO.WorldNum()
    WAIT(1000)
    VAR after = UO.WorldNum()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
- El cambio comparado es el número de la tarjeta actual. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

---

[ru](API-UO-WorldNum) · [en](API-UO-WorldNum-en) · [uk](API-UO-WorldNum-uk) · [de](API-UO-WorldNum-de) · [fr](API-UO-WorldNum-fr) · [it](API-UO-WorldNum-it) · [es](API-UO-WorldNum-es) · [zh-tw](API-UO-WorldNum-zh-tw) · [ja](API-UO-WorldNum-ja) · [ko](API-UO-WorldNum-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
