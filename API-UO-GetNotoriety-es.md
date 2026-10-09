# UO.GetNotoriety

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la reputación del personaje desde el modelo del cliente.

## Sintaxis exacta

```text
UO.GetNotoriety() -> Integer
UO.GetNotoriety(ObjID:Any) -> Any
UO.GetNotoriety(id:Integer) -> Integer
UO.GetNotoriety(id:String) -> Integer
```

## Parámetros

- `id` — Objeto opcional solo en los formatos de parámetro único especificados: número serial/cadena hex, "self", "lasttarget" o nombre AddObject. Este no es graphic/type. Sin argumentos, se lee el propio carácter. Verifique UO.Exists antes de leer otro objeto; un nombre desconocido no abre el alcance.
- `ObjID` — Objeto opcional solo en los formatos de parámetro único especificados: número serial/cadena hex, "self", "lasttarget" o nombre AddObject. Este no es graphic/type. Sin argumentos, se lee el propio carácter. Verifique UO.Exists antes de leer otro objeto; un nombre desconocido no abre el alcance.

## Devuelve

Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Este es un código de estado, no hue, karma o fame. Desconocido mobile da 0.

## Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. RegisterCharacterGetterAliases

Lee la reputación del personaje desde el modelo del cliente. Se leen los datos locales ya recibidos. La solicitud no abre status y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas. Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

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

AddInteger(() => bridge.GetNotoriety(bridge.Self), "Notoriety", "GetNotoriety");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. GetNotoriety

El método `GetNotoriety` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetNotoriety`.

#### 3. GetNotoriety

El método `GetNotoriety` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetNotoriety`.

```csharp
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetNotoriety`.

#### 4. ExecuteClientApiCompatibility

El método `ExecuteClientApiCompatibility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetNotoriety`.

```csharp
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 5. GetNotoriety

El método `GetNotoriety` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetNotoriety`.

Resultado del comando externo: Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer, 7=invulnerable. Este es un código de estado, no hue, karma o fame. Desconocido mobile da 0.


## Ejemplos

### Muestra el valor actual de tu personaje.

```vb
# Muestra el valor actual de tu personaje.
#
# Lee la reputación del personaje desde el modelo del cliente.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Este es un código de estado, no hue, karma o fame. Desconocido mobile da 0.

SUB Main()
    # La llamada sin argumentos se refiere a self. La reputación del personaje se guarda en value.
    # STR convierte el número para la salida y no cambia el significado del resultado.

    # La llamada sin argumentos se refiere a self. La reputación del personaje se guarda en value.
    VAR value = UO.GetNotoriety()
    UO.Print('GetNotoriety: ' + STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La llamada sin argumentos se refiere a self. La reputación del personaje se guarda en value.
- STR convierte el número para la salida y no cambia el significado del resultado.

### Usar valor en la validación de la aplicación.

```vb
# Usar valor en la validación de la aplicación.
#
# Lee la reputación del personaje desde el modelo del cliente.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Este es un código de estado, no hue, karma o fame. Desconocido mobile da 0.

SUB Main()
    # El valor se lee una vez sin ningún argumento. La reputación del personaje se utiliza en el
    # cálculo o condición mostrada.
    # Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos
    # clientes. El campo almacena las unidades de servidor y las restricciones descritas
    # anteriormente.

    # El valor se lee una vez sin ningún argumento. La reputación del personaje se utiliza en el cálculo o condición mostrada.
    VAR value = UO.GetNotoriety()
    IF value = 3 OR value = 4 THEN
        UO.Print('Gray or criminal notoriety')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El valor se lee una vez sin ningún argumento. La reputación del personaje se utiliza en el cálculo o condición mostrada.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

### Leer propiedad del objeto seleccionado

```vb
# Leer propiedad del objeto seleccionado
#
# Lee la reputación del personaje desde el modelo del cliente.
#
# Integer - 0=unknown, 1=innocent, 2=ally, 3=gray, 4=criminal, 5=enemy, 6=murderer,
# 7=invulnerable. Este es un código de estado, no hue, karma o fame. Desconocido mobile da 0.

SUB Main()
    # El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el
    # cliente. Graphic/type no se transmite aquí.
    # Los datos de otro objeto pueden ser desconocidos incluso si Exists es positivo. Para las
    # coordenadas de un artículo en una bolsa, se obtiene la posición del contenedor, no el punto
    # mundial.

    # El argumento único selecciona el objeto lasttarget; su serial debe ser conocido por el cliente. Graphic/type no se transmite aquí.
    IF UO.Exists('lasttarget') THEN
        VAR targetValue = UO.GetNotoriety('lasttarget')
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

[ru](API-UO-GetNotoriety) · [en](API-UO-GetNotoriety-en) · [uk](API-UO-GetNotoriety-uk) · [de](API-UO-GetNotoriety-de) · [fr](API-UO-GetNotoriety-fr) · [it](API-UO-GetNotoriety-it) · [es](API-UO-GetNotoriety-es) · [zh-tw](API-UO-GetNotoriety-zh-tw) · [ja](API-UO-GetNotoriety-ja) · [ko](API-UO-GetNotoriety-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
