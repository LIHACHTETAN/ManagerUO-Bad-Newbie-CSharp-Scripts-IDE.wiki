# UO.GetZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el campo Z del objeto cargado o carácter actual.

## Sintaxis exacta

```text
UO.GetZ() -> Integer
UO.GetZ(ObjID:Any) -> Any
UO.GetZ(id:Integer) -> Integer
UO.GetZ(id:String) -> Integer
```

## Parámetros

- `id` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.

## Devuelve

Integer — altura de Z. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. La altura puede ser negativa; Esta no es una capa de equipo ni un índice estático.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. Al artículo dentro del contenedor X/Y se le asigna una posición dentro del gump; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetZ

Lee el campo Z del objeto cargado o carácter actual.

Formularios registrados:
```text
UO.GetZ() -> Integer
UO.GetZ(id:String) -> Integer
UO.GetZ(id:Integer) -> Integer
UO.GetZ(ObjID:Any) -> Any
```

Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.

Fragmento probado C#:
```csharp
public int GetZ() => GetZ("self");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetZ`.

#### 2. GetZ

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

Fragmento probado C#:
```csharp
public int GetZ(string id) => GetZ(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetZ`.

#### 3. GetZ

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para un personaje u objeto en tierra, esta es la coordenada mundial. Al artículo dentro del contenedor X/Y se le asigna una posición dentro del gump; el comando no los traduce a las coordenadas mundiales del propietario.

Fragmento probado C#:
```csharp
public int GetZ(int id) => bridge.GetZ(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetZ`.

#### 4. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

Fragmento probado C#:
```csharp
case "getz": return new InjectionValue(bridge.GetZ(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 5. GetZ

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

Fragmento probado C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

Integer — altura de Z. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. La altura puede ser negativa; Esta no es una capa de equipo ni un índice estático.


## Ejemplos

### Lee tu coordenada

```vb
# Lee tu coordenada
#
# Lee el campo Z del objeto cargado o carácter actual.
#
# Integer — altura de Z. Para un objeto desconocido, se devuelve 0. Cero también es aceptable
# coordinar. La altura puede ser negativa; Esta no es una capa de equipo ni un índice estático.

SUB Main()
    # El formulario sin argumento selecciona self, el carácter actual.
    # position contiene la altura de Z, no serial.

    VAR position = UO.GetZ()
    UO.Print('Z: ' + STR(position))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- position contiene la altura de Z, no serial.

### Comparar con el personaje seleccionado

```vb
# Comparar con el personaje seleccionado
#
# Lee el campo Z del objeto cargado o carácter actual.
#
# Integer — altura de Z. Para un objeto desconocido, se devuelve 0. Cero también es aceptable
# coordinar. La altura puede ser negativa; Esta no es una capa de equipo ni un índice estático.

SUB Main()
    # lasttarget debería apuntar a un personaje cargado o un elemento en el suelo.
    # delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser
    # negativo.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetZ(other) - UO.GetZ()
        UO.Print('Difference: ' + STR(delta))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget debería apuntar a un personaje cargado o un elemento en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

### Recuerda el punto y compara más tarde.

```vb
# Recuerda el punto y compara más tarde.
#
# Lee el campo Z del objeto cargado o carácter actual.
#
# Integer — altura de Z. Para un objeto desconocido, se devuelve 0. Cero también es aceptable
# coordinar. La altura puede ser negativa; Esta no es una capa de equipo ni un índice estático.

SUB Main()
    # id="self" es una forma explícita de selección de personajes. WAIT=500 milisegundos.
    # La comparación muestra el cambio únicamente en el eje Z. Cambiar otro eje o girar aquí no es
    # son tomados en cuenta.

    VAR before = UO.GetZ('self')
    WAIT(500)
    VAR after = UO.GetZ('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id="self" es una forma explícita de selección de personajes. WAIT=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Z. Aquí no se tiene en cuenta el cambio de otro eje o la rotación.

---

[ru](API-UO-GetZ) · [en](API-UO-GetZ-en) · [uk](API-UO-GetZ-uk) · [de](API-UO-GetZ-de) · [fr](API-UO-GetZ-fr) · [it](API-UO-GetZ-it) · [es](API-UO-GetZ-es) · [zh-tw](API-UO-GetZ-zh-tw) · [ja](API-UO-GetZ-ja) · [ko](API-UO-GetZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
