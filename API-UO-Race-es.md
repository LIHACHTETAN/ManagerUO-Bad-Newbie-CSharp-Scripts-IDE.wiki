# UO.Race

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la raza del personaje del modelo del cliente.

## Sintaxis exacta

```text
UO.Race() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún carácter cargado. Este no es body/graphic ni serial.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee la raza del personaje del modelo del cliente.

Formularios registrados:
```text
UO.Race() -> Any
```

Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.

Fragmento probado C#:
```csharp
case "race": return new InjectionValue(bridge.Race);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún carácter cargado. Este no es body/graphic ni serial.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee la raza del personaje del modelo del cliente.
#
# Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa no cargado
# personaje. Esto no es body/graphic ni serial.

SUB Main()
    # La llamada sin argumentos se refiere a self. La carrera del personaje se guarda en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    VAR value = UO.Race()
    UO.Print('Race: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sin argumentos se refiere a self. La carrera del personaje se guarda en value.
- STR convierte el número para la salida y no cambia el significado del resultado.

### Usar valor en la validación de la aplicación.

```vb
# Usar valor en la validación de la aplicación.
#
# Lee la raza del personaje del modelo del cliente.
#
# Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa no cargado
# personaje. Esto no es body/graphic ni serial.

SUB Main()
    # El valor se lee una vez sin ningún argumento. La raza del personaje se utiliza en el cálculo que se muestra.
    # o condición.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo guarda el servidor.
    # unidades y limitaciones descritas anteriormente.

    VAR value = UO.Race()
    IF value = 3 THEN
        UO.Print('Player race is gargoyle')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor se lee una vez sin ningún argumento. La raza del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

### Ver el cambio en un segundo

```vb
# Ver el cambio en un segundo
#
# Lee la raza del personaje del modelo del cliente.
#
# Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa no cargado
# personaje. Esto no es body/graphic ni serial.

SUB Main()
    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) da una pausa en milisegundos
    # entre imágenes.
    # Cambio comparado: carrera de personajes. Un ejemplo no cambia nada en el mundo y no espera sin cesar.
    # Es posible que se pierdan los eventos ocurridos dentro de este segundo.

    VAR before = UO.Race()
    WAIT(1000)
    VAR after = UO.Race()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
- Cambio comparado: carrera de personajes. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

---

[ru](API-UO-Race) · [en](API-UO-Race-en) · [uk](API-UO-Race-uk) · [de](API-UO-Race-de) · [fr](API-UO-Race-fr) · [it](API-UO-Race-it) · [es](API-UO-Race-es) · [zh-tw](API-UO-Race-zh-tw) · [ja](API-UO-Race-ja) · [ko](API-UO-Race-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
