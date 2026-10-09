# UO.GetRace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la raza del personaje del modelo del cliente.

## Sintaxis exacta

```text
UO.GetRace() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún carácter cargado. Este no es body/graphic ni serial.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. RegisterCharacterGetterAliases

Lee la raza del personaje del modelo del cliente. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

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

AddInteger(() => bridge.Race, "Race", "GetRace");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. Invoke

Lee la raza del personaje del modelo del cliente. Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún carácter cargado. Este no es body/graphic ni serial.

```csharp
public int Race => Invoke(() => (int)(CurrentPlayer?.Race ?? 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Invoke`.

Resultado del comando externo: Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún carácter cargado. Este no es body/graphic ni serial.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee la raza del personaje del modelo del cliente.
#
# Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún
# carácter cargado. Este no es body/graphic ni serial.

SUB Main()
    # La llamada sin argumentos se refiere a self. La carrera del personaje se guarda en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    # La llamada sin argumentos se refiere a self. La carrera del personaje se guarda en value.
    VAR value = UO.GetRace()
    UO.Print('GetRace: ' + STR(value))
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
# Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún
# carácter cargado. Este no es body/graphic ni serial.

SUB Main()
    # El valor se lee una vez sin ningún argumento. La raza del personaje se utiliza en el cálculo o
    # condición que se muestra.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos
    # clientes. El campo almacena las unidades de servidor y las restricciones descritas
    # anteriormente.

    # El valor se lee una vez sin ningún argumento. La raza del personaje se utiliza en el cálculo o condición que se muestra.
    VAR value = UO.GetRace()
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
# Integer - 1=human, 2=elf, 3=gargoyle según el modelo de cliente. 0 significa que no hay ningún
# carácter cargado. Este no es body/graphic ni serial.

SUB Main()
    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de
    # milisegundos entre instantáneas.
    # Cambio comparado: carrera de personajes. Un ejemplo no cambia nada en el mundo y no espera sin
    # cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
    VAR before = UO.GetRace()
    WAIT(1000)
    VAR after = UO.GetRace()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
- Cambio comparado: carrera de personajes. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

---

[ru](API-UO-GetRace) · [en](API-UO-GetRace-en) · [uk](API-UO-GetRace-uk) · [de](API-UO-GetRace-de) · [fr](API-UO-GetRace-fr) · [it](API-UO-GetRace-it) · [es](API-UO-GetRace-es) · [zh-tw](API-UO-GetRace-zh-tw) · [ja](API-UO-GetRace-ja) · [ko](API-UO-GetRace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
