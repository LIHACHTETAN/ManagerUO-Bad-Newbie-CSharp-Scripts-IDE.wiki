# UO.GetX

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el campo X del objeto cargado o carácter actual.

## Sintaxis exacta

```text
UO.GetX() -> Integer
UO.GetX(ObjID:Any) -> Any
UO.GetX(id:Integer) -> Integer
UO.GetX(id:String) -> Integer
```

## Parámetros

- `id` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self.

## Devuelve

Integer — coordenada X. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. Al artículo dentro del contenedor X/Y se le asigna una posición dentro del gump; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetX

Lee el campo X del objeto cargado o carácter actual.

Formularios registrados:
```text
UO.GetX() -> Integer
UO.GetX(id:String) -> Integer
UO.GetX(id:Integer) -> Integer
UO.GetX(ObjID:Any) -> Any
```

Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.

Fragmento probado C#:
```csharp
public int GetX() => GetX("self");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetX`.

#### 2. GetX

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

Fragmento probado C#:
```csharp
public int GetX(string id) => GetX(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetX`.

#### 3. GetX

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para un personaje u objeto en tierra, esta es la coordenada mundial. Al artículo dentro del contenedor X/Y se le asigna una posición dentro del gump; el comando no los traduce a las coordenadas mundiales del propietario.

Fragmento probado C#:
```csharp
public int GetX(int id) => bridge.GetX(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetX`.

#### 4. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

Fragmento probado C#:
```csharp
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 5. GetX

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

Fragmento probado C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

Integer — coordenada X. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.


## Ejemplos

### Lee tu coordenada

```vb
# Lee tu coordenada
#
# Lee el campo X del objeto cargado o carácter actual.
#
# Integer — coordenada X. Para un objeto desconocido, se devuelve 0. Cero también es
# coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

SUB Main()
    # El formulario sin argumento selecciona self, el carácter actual.
    # position contiene la coordenada X, no serial.

    VAR position = UO.GetX()
    UO.Print('X: ' + STR(position))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- position contiene la coordenada X, no serial.

### Comparar con el personaje seleccionado

```vb
# Comparar con el personaje seleccionado
#
# Lee el campo X del objeto cargado o carácter actual.
#
# Integer — coordenada X. Para un objeto desconocido, se devuelve 0. Cero también es
# coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

SUB Main()
    # lasttarget debería apuntar a un personaje cargado o un elemento en el suelo.
    # delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser
    # negativo.

    VAR other = UO.GetSerial('lasttarget')
    IF UO.Exists(other) THEN
        VAR delta = UO.GetX(other) - UO.GetX()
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
# Lee el campo X del objeto cargado o carácter actual.
#
# Integer — coordenada X. Para un objeto desconocido, se devuelve 0. Cero también es
# coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

SUB Main()
    # id="self" es una forma explícita de selección de personajes. WAIT=500 milisegundos.
    # La comparación muestra el cambio únicamente en el eje X. Cambiar otro eje o girar aquí no es
    # son tomados en cuenta.

    VAR before = UO.GetX('self')
    WAIT(500)
    VAR after = UO.GetX('self')
    IF before <> after THEN
        UO.Print('Coordinate changed')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id="self" es una forma explícita de selección de personajes. WAIT=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje X. Aquí no se tiene en cuenta el cambio de otro eje o la rotación.

---

[ru](API-UO-GetX) · [en](API-UO-GetX-en) · [uk](API-UO-GetX-uk) · [de](API-UO-GetX-de) · [fr](API-UO-GetX-fr) · [it](API-UO-GetX-it) · [es](API-UO-GetX-es) · [zh-tw](API-UO-GetX-zh-tw) · [ja](API-UO-GetX-ja) · [ko](API-UO-GetX-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
