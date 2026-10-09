# UO.GetSex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el código de género y raza del modelo del cliente.

## Sintaxis exacta

```text
UO.GetSex() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self). Este no es un simple Boolean female.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. RegisterCharacterGetterAliases

Lee el código de género y raza del modelo del cliente. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

```csharp
void AddInteger(Func<int> getter, params string[] names)
            {
                foreach (string shortName in names)
                {
                    string name = "UO." + shortName;
                    if (!metadata.NativeSubrutineExists(name, 0))
                        metadata.Add(new NativeSubrutineDefinition(name, getter));
                    if (!metadata.IntrinsicVariableExists(name))
                        metadata.AddIntrinsicVariable(new NativeSubrutineDefinition(name, getter));
                }
            }

AddInteger(() => bridge.Sex, "Sex", "GetSex");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. Invoke

Lee el código de género y raza del modelo del cliente. Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self). Este no es un simple Boolean female.

```csharp
public int Sex => Invoke(() => CurrentPlayer is { } player
            ? Math.Max(0, ((int)player.Race - 1) * 2) + (player.IsFemale ? 1 : 0) : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Invoke`.

Resumen de comando externo: Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female, 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la disponibilidad de Exists(self). Este no es un simple Boolean female.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee el código de género y raza del modelo del cliente.
#
# Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female,
# 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la
# disponibilidad de Exists(self). Este no es un simple Boolean female.

SUB Main()
    # La llamada sin argumentos se refiere a self. El código de género y raza se almacena en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    # La llamada sin argumentos se refiere a self. El código de género y raza se almacena en value.
    VAR value = UO.GetSex()
    UO.Print('GetSex: ' + STR(value))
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
# Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female,
# 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la
# disponibilidad de Exists(self). Este no es un simple Boolean female.

SUB Main()
    # El valor se lee una vez sin ningún argumento. El código de género y raza se utiliza en el
    # cálculo o condición que se muestra.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos
    # clientes. El campo almacena las unidades de servidor y las restricciones descritas
    # anteriormente.

    # El valor se lee una vez sin ningún argumento. El código de género y raza se utiliza en el cálculo o condición que se muestra.
    VAR value = UO.GetSex()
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
# Integer - código compatible: 0=human male, 1=human female, 2=elf male, 3=elf female,
# 4=gargoyle male, 5=gargoyle female. Sin carácter también 0, así que verifique la
# disponibilidad de Exists(self). Este no es un simple Boolean female.

SUB Main()
    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de
    # milisegundos entre instantáneas.
    # Se compara el cambio: género y código racial. Un ejemplo no cambia nada en el mundo y no
    # espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
    VAR before = UO.GetSex()
    WAIT(1000)
    VAR after = UO.GetSex()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
- Se compara el cambio: género y código racial. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

---

[ru](API-UO-GetSex) · [en](API-UO-GetSex-en) · [uk](API-UO-GetSex-uk) · [de](API-UO-GetSex-de) · [fr](API-UO-GetSex-fr) · [it](API-UO-GetSex-it) · [es](API-UO-GetSex-es) · [zh-tw](API-UO-GetSex-zh-tw) · [ja](API-UO-GetSex-ja) · [ko](API-UO-GetSex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
