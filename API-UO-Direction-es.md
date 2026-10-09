# UO.Direction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la dirección del carácter del modelo del cliente.

## Sintaxis exacta

```text
UO.Direction() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - Dirección mobile sin bit de carrera: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para el desconocido mobile el retorno es 0, que también significa norte.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. RegisterCharacterGetterAliases

Lee la dirección del carácter del modelo del cliente. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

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

AddInteger(() => bridge.GetDir(bridge.Self), "Dir", "Direction", "GetDir", "GetDirection");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. GetDir

El método `GetDir` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetDir`.

Resultado del comando externo: Integer - dirección mobile sin bit de ejecución: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para el desconocido mobile el retorno es 0, que también significa norte.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee la dirección del carácter del modelo del cliente.
#
# Integer - Dirección mobile sin bit de carrera: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Para el desconocido mobile el retorno es 0, que también significa norte.

SUB Main()
    # La llamada sin argumentos se refiere a self. La dirección del personaje se guarda en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    # La llamada sin argumentos se refiere a self. La dirección del personaje se guarda en value.
    VAR value = UO.Direction()
    UO.Print('Direction: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sin argumentos se refiere a self. La dirección del personaje se guarda en value.
- STR convierte el número para la salida y no cambia el significado del resultado.

### Usar valor en la validación de la aplicación.

```vb
# Usar valor en la validación de la aplicación.
#
# Lee la dirección del carácter del modelo del cliente.
#
# Integer - Dirección mobile sin bit de carrera: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Para el desconocido mobile el retorno es 0, que también significa norte.

SUB Main()
    # El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el
    # cálculo o condición que se muestra.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos
    # clientes. El campo almacena las unidades de servidor y las restricciones descritas
    # anteriormente.

    # El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
    VAR value = UO.Direction()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

### Ver el cambio en un segundo

```vb
# Ver el cambio en un segundo
#
# Lee la dirección del carácter del modelo del cliente.
#
# Integer - Dirección mobile sin bit de carrera: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Para el desconocido mobile el retorno es 0, que también significa norte.

SUB Main()
    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de
    # milisegundos entre instantáneas.
    # Cambio comparado: dirección del personaje. Un ejemplo no cambia nada en el mundo y no espera
    # sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

    # Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
    VAR before = UO.Direction()
    WAIT(1000)
    VAR after = UO.Direction()
    IF before <> after THEN
        UO.Print('Before: ' + STR(before) + '; after: ' + STR(after))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambas llamadas sin argumento leen su valor actual. WAIT(1000) proporciona una pausa de milisegundos entre instantáneas.
- Cambio comparado: dirección del personaje. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

---

[ru](API-UO-Direction) · [en](API-UO-Direction-en) · [uk](API-UO-Direction-uk) · [de](API-UO-Direction-de) · [fr](API-UO-Direction-fr) · [it](API-UO-Direction-it) · [es](API-UO-Direction-es) · [zh-tw](API-UO-Direction-zh-tw) · [ja](API-UO-Direction-ja) · [ko](API-UO-Direction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
