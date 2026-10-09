# UO.GetDir

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la dirección del carácter del modelo del cliente.

## Sintaxis exacta

```text
UO.GetDir() -> Integer
UO.GetDir(id:Integer) -> Integer
UO.GetDir(id:String) -> Integer
```

## Parámetros

- `id` — Objeto opcional solo en los formatos de parámetro único especificados: número serial/cadena hex, "self", "lasttarget" o nombre AddObject. Este no es graphic/type. Sin argumentos, se lee el propio carácter. Verifique UO.Exists antes de leer otro objeto; un nombre desconocido no abre el alcance.

## Devuelve

Integer - Dirección mobile sin bit de carrera: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Para el desconocido mobile el retorno es 0, que también significa norte.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetDir

Lee la dirección del carácter del modelo del cliente. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

```csharp
public int GetDir() => GetDir("self");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDir`.

#### 2. GetDir

El método `GetDir` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetDir(string id) => GetDir(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDir`.

#### 3. GetDir

El método `GetDir` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetDir`.

```csharp
public int GetDir(int id) => bridge.GetDir(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDir`.

#### 4. GetDir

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
    VAR value = UO.GetDir()
    UO.Print('GetDir: ' + STR(value))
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
    VAR value = UO.GetDir()
    IF value = 2 THEN
        UO.Print('Facing east')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor se lee una vez sin ningún argumento. La dirección del personaje se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

### Leer propiedad del objeto seleccionado

```vb
# Leer propiedad del objeto seleccionado
#
# Lee la dirección del carácter del modelo del cliente.
#
# Integer - Dirección mobile sin bit de carrera: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW.
# Para el desconocido mobile el retorno es 0, que también significa norte.

SUB Main()
    # El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el
    # cliente. Graphic/type no se transmite aquí.
    # Los datos de otro objeto pueden ser desconocidos incluso si Exists es positivo. Para las
    # coordenadas de un artículo en una bolsa, se obtiene la posición del contenedor, no el punto
    # mundial.

    # El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el cliente. Graphic/type no se transmite aquí.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetDir('lasttarget')
        UO.Print('Selected value: ' + STR(targetValue))
    ELSE
        UO.Print('Target is not loaded')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el cliente. Graphic/type no se transmite aquí.
- Los datos de otro objeto pueden ser desconocidos incluso si Exists es positivo. Para las coordenadas de un artículo en una bolsa, se obtiene la posición del contenedor, no el punto mundial.

---

[ru](API-UO-GetDir) · [en](API-UO-GetDir-en) · [uk](API-UO-GetDir-uk) · [de](API-UO-GetDir-de) · [fr](API-UO-GetDir-fr) · [it](API-UO-GetDir-it) · [es](API-UO-GetDir-es) · [zh-tw](API-UO-GetDir-zh-tw) · [ja](API-UO-GetDir-ja) · [ko](API-UO-GetDir-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
