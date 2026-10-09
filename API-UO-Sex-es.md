# UO.Sex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el código de género y raza del modelo del cliente.

## Sintaxis exacta

```text
UO.Sex() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self). Este no es un simple Boolean female.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee el código de género y raza del modelo del cliente.

Formularios registrados:
```text
UO.Sex() -> Any
```

Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.

Fragmento probado C#:
```csharp
case "sex": return new InjectionValue(bridge.Sex);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self). Este no es un simple Boolean female.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee el código de género y raza del modelo del cliente.
#
# Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self).
# Este no es un simple Boolean female.

SUB Main()
    # La llamada sin argumentos se refiere a self. El código de género y raza se almacena en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    VAR value = UO.Sex()
    UO.Print('Sex: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sin argumentos se refiere a self. El código de género y raza se almacena en value.
- STR convierte el número para la salida y no cambia el significado del resultado.

### Usar valor en la validación de la aplicación.

```vb
# Usar valor en la validación de la aplicación.
#
# Lee el código de género y raza del modelo del cliente.
#
# Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self).
# Este no es un simple Boolean female.

SUB Main()
    # El valor se lee una vez sin ningún argumento. Se muestra el código de género y raza utilizado en el cálculo.
    # o condición.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo guarda el servidor.
    # unidades y limitaciones descritas anteriormente.

    VAR value = UO.Sex()
    IF value = 4 OR value = 5 THEN
        UO.Print('Gargoyle sex/race code')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor se lee una vez sin ningún argumento. El código de género y raza se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

### Ver el cambio en un segundo

```vb
# Ver el cambio en un segundo
#
# Lee el código de género y raza del modelo del cliente.
#
# Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle
# male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self).
# Este no es un simple Boolean female.

SUB Main()
    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) da una pausa en milisegundos
    # entre imágenes.
    # Se compara el cambio: género y código racial. Un ejemplo no cambia nada en el mundo y no se hace esperar
    # infinitamente. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

    VAR before = UO.Sex()
    WAIT(1000)
    VAR after = UO.Sex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
- Se compara el cambio: género y código racial. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

---

[ru](API-UO-Sex) · [en](API-UO-Sex-en) · [uk](API-UO-Sex-uk) · [de](API-UO-Sex-de) · [fr](API-UO-Sex-fr) · [it](API-UO-Sex-it) · [es](API-UO-Sex-es) · [zh-tw](API-UO-Sex-zh-tw) · [ja](API-UO-Sex-ja) · [ko](API-UO-Sex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
