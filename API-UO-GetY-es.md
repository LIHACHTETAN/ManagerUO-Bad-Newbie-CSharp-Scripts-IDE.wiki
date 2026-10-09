# UO.GetY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el campo Y del objeto cargado o carácter actual.

## Sintaxis exacta

```text
UO.GetY() -> Integer
UO.GetY(ObjID:Any) -> Any
UO.GetY(id:Integer) -> Integer
UO.GetY(id:String) -> Integer
```

## Parámetros

- `id` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.

## Devuelve

Integer — coordenada Y. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. Al artículo dentro del contenedor X/Y se le asigna una posición dentro del gump; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetY

Lee el campo Y del objeto cargado o carácter actual.

Formularios registrados:
```text
UO.GetY() -> Integer
UO.GetY(id:String) -> Integer
UO.GetY(id:Integer) -> Integer
UO.GetY(ObjID:Any) -> Any
```

Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.

Fragmento probado C#:
```csharp
public int GetY() => GetY("self");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetY`.

#### 2. GetY

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

Fragmento probado C#:
```csharp
public int GetY(string id) => GetY(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetY`.

#### 3. GetY

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para un personaje u objeto en tierra, esta es la coordenada mundial. Al artículo dentro del contenedor X/Y se le asigna una posición dentro del gump; el comando no los traduce a las coordenadas mundiales del propietario.

Fragmento probado C#:
```csharp
public int GetY(int id) => bridge.GetY(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetY`.

#### 4. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

Fragmento probado C#:
```csharp
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 5. GetY

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

Fragmento probado C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

Integer — coordenada Y. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.


## Ejemplos

### Lee tu coordenada

```vb
# Lee tu coordenada
#
# Lee el campo Y del objeto cargado o carácter actual.
#
# Integer — coordenada Y. Para un objeto desconocido, se devuelve 0. Cero también es
# coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

SUB Main()
    # El formulario sin argumento selecciona self, el carácter actual.
    # position contiene la coordenada Y, no serial.

    VAR position = UO.GetY()
    UO.Print('Y: ' + STR(position))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- position contiene la coordenada Y, no serial.

### Comparar con el personaje seleccionado

```vb
# Comparar con el personaje seleccionado
#
# Lee el campo Y del objeto cargado o carácter actual.
#
# Integer — coordenada Y. Para un objeto desconocido, se devuelve 0. Cero también es
# coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

SUB Main()
    # lasttarget debería apuntar a un personaje cargado o un elemento en el suelo.
    # delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser
    # negativo.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetY(other) - UO.GetY()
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
# Lee el campo Y del objeto cargado o carácter actual.
#
# Integer — coordenada Y. Para un objeto desconocido, se devuelve 0. Cero también es
# coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

SUB Main()
    # id="self" es una forma explícita de selección de personajes. WAIT=500 milisegundos.
    # La comparación muestra el cambio únicamente en el eje Y. Cambiar otro eje o girar aquí no es
    # son tomados en cuenta.

    VAR before = UO.GetY('self')
    WAIT(500)
    VAR after = UO.GetY('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id="self" es una forma explícita de selección de personajes. WAIT=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Y. Aquí no se tiene en cuenta el cambio de otro eje o la rotación.

---

[ru](API-UO-GetY) · [en](API-UO-GetY-en) · [uk](API-UO-GetY-uk) · [de](API-UO-GetY-de) · [fr](API-UO-GetY-fr) · [it](API-UO-GetY-it) · [es](API-UO-GetY-es) · [zh-tw](API-UO-GetY-zh-tw) · [ja](API-UO-GetY-ja) · [ko](API-UO-GetY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
