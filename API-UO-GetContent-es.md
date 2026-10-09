# UO.GetContent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el contenido directo de un contenedor o artículos cargados en el suelo.

## Sintaxis exacta

```text
UO.GetContent(ID:Any) -> Any
```

## Parámetros

- `ID` — Serial/ID de un objeto específico: Integer, cadena decimal/hex o alias establecido self, backpack, lasttarget, lastobject o nombre AddObject. Este no es graphic/type. Las líneas my/backpack seleccionan la mochila. Sólo se selecciona terreno explícito 0, "0" o "ground". Un alias desconocido, una mochila perdida, un ID negativo o un tipo de valor inadecuado dan como resultado una matriz vacía.

## Devuelve

Array<Integer> - serial de cada elemento secundario directo. Para ground/0: artículos fuera de contenedores; Se tienen en cuenta las marcas de suelo habituales 0 y 0xFFFFFFFF. Sin entradas, se devuelve un Array vacío. La lista contiene ID, no type, y no contiene capas.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- No hay recorrido recursivo de bolsas anidadas, clasificación por distancia, ni filtro Ignore o FindDistance/FindVertical. La instantánea del FindType normal no cambia.
- Un cofre sin abrir puede parecer vacío: la ausencia de datos recibidos no prueba que el servidor esté vacío. Primero use un recipiente abierto y espere su contenido.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el contenido directo de un contenedor o artículos cargados en el suelo. En esta etapa, se llama a `GetEquipment`, `GetContent`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. No hay recorrido recursivo de bolsas anidadas, clasificación por distancia, ni filtro Ignore o FindDistance/FindVertical. La foto del FindType normal no cambia. Un cofre sin abrir puede parecer vacío: la ausencia de datos recibidos no prueba que el servidor esté vacío. Primero use un recipiente abierto y espere su contenido.

```csharp
case "getcontent":
                case "getequipment":
                {
                    InjectionValue selection = arguments[0];
                    bool ground = false, explicitZero;
                    int container;
                    if (selection.Kind == InjectionValueKind.String)
                    {
                        string text = Text(0).Trim();
                        ground = text.Equals("ground", StringComparison.OrdinalIgnoreCase);
                        explicitZero = NumberConversions.TryStr2Int(text, out int literal) && literal == 0;
                        container = ground ? 0 : text.Equals("my", StringComparison.OrdinalIgnoreCase)
                            ? bridge.Backpack : GetObject(text);
                    }
                    else
                    {
                        if (selection.Kind != InjectionValueKind.Integer && selection.Kind != InjectionValueKind.Decimal)
                            return new InjectionValue(Array.Empty<InjectionValue>());
                        container = Arg(0);
                        explicitZero = selection.Kind == InjectionValueKind.Integer ? selection.Integer == 0 : selection.Decimal == 0d;
                    }
                    // Only an explicit ground/zero selector may query world items.
                    if (container < 0 || container == 0 && !ground && !explicitZero)
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    bool equipment = name.Equals("GetEquipment", StringComparison.OrdinalIgnoreCase);
                    int[] items = equipment
                        ? container == 0 ? Array.Empty<int>() : bridge.GetEquipment(container)
                        : bridge.GetContent(container);
                    return new InjectionValue(items.Select(serial => new InjectionValue(serial)).ToArray());
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetObject

El método `GetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetObject`.

#### 3. GetObject

El método `GetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetObject`.

#### 4. GetObject

El método `GetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetObject`.

#### 5. GetObject

El método `GetObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; función `GetObject`.

#### 6. GetEquipment

El método `GetEquipment` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetEquipment(int mobileId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.Container == (uint)mobileId && item.Layer != Layer.Invalid)
            .Select(item => (int)item.Serial).ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetEquipment`.

#### 7. GetContent

El método `GetContent` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetContent(int containerId) => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && (containerId == 0 ? item.OnGround : item.Container == (uint)containerId))
            .Select(item => (int)item.Serial).ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetContent`.

El resultado del comando externo es: Array<Integer> - serial de cada hijo directo. Para ground/0: artículos fuera de contenedores; Se tienen en cuenta las marcas de suelo habituales 0 y 0xFFFFFFFF. Sin entradas, se devuelve un Array vacío. La lista contiene ID, no type, y no contiene capas.


## Ejemplos

### Obtener tamaño de lista

```vb
# Obtener tamaño de lista
#
# Lee el contenido directo de un contenedor o artículos cargados en el suelo.
#
# Array<Integer> - serial de cada elemento secundario directo. Para ground/0: artículos fuera de
# contenedores; Se tienen en cuenta las marcas de suelo habituales 0 y 0xFFFFFFFF. Sin entradas,
# se devuelve un Array vacío. La lista contiene ID, no type, y no contiene capas.

SUB Main()
    # ID="backpack": mochila del personaje actual, solo elementos anidados directos.
    # Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

    # ID="backpack": mochila del personaje actual, solo elementos anidados directos.
    VAR items = UO.GetContent('backpack')
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID="backpack": mochila del personaje actual, solo elementos anidados directos.
- Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

### Omitir todos los encontrados ID

```vb
# Omitir todos los encontrados ID
#
# Lee el contenido directo de un contenedor o artículos cargados en el suelo.
#
# Array<Integer> - serial de cada elemento secundario directo. Para ground/0: artículos fuera de
# contenedores; Se tienen en cuenta las marcas de suelo habituales 0 y 0xFFFFFFFF. Sin entradas,
# se devuelve un Array vacío. La lista contiene ID, no type, y no contiene capas.

SUB Main()
    # ID="backpack": mochila del personaje actual, solo elementos anidados directos.
    # items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al
    # último índice.

    # ID="backpack": mochila del personaje actual, solo elementos anidados directos.
    VAR items = UO.GetContent('backpack')
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID="backpack": mochila del personaje actual, solo elementos anidados directos.
- items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al último índice.

### Verifique la primera entrada antes de leer.

```vb
# Verifique la primera entrada antes de leer.
#
# Lee el contenido directo de un contenedor o artículos cargados en el suelo.
#
# Array<Integer> - serial de cada elemento secundario directo. Para ground/0: artículos fuera de
# contenedores; Se tienen en cuenta las marcas de suelo habituales 0 y 0xFFFFFFFF. Sin entradas,
# se devuelve un Array vacío. La lista contiene ID, no type, y no contiene capas.

SUB Main()
    # ID="backpack": mochila del personaje actual, solo elementos anidados directos.
    # Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto
    # ahora. Orden sin clasificación explícita no significa cercanía.

    # ID="backpack": mochila del personaje actual, solo elementos anidados directos.
    VAR items = UO.GetContent('backpack')
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID="backpack": mochila del personaje actual, solo elementos anidados directos.
- Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto ahora. Orden sin clasificación explícita no significa cercanía.

### Obtenga todos los elementos terrestres descargados

```vb
# Obtenga todos los elementos terrestres descargados
#
# Lee el contenido directo de un contenedor o artículos cargados en el suelo.
#
# Array<Integer> - serial de cada elemento secundario directo. Para ground/0: artículos fuera de
# contenedores; Se tienen en cuenta las marcas de suelo habituales 0 y 0xFFFFFFFF. Sin entradas,
# se devuelve un Array vacío. La lista contiene ID, no type, y no contiene capas.

SUB Main()
    # ID="ground" selecciona claramente el terreno. Los reproductores NPC/no están incluidos en esta
    # lista.
    # El radio de búsqueda aquí no se limita a FindDistance. Para el filtro type y la distancia hay
    # GetWorldItems(type,color,distance).

    # ID="ground" selecciona claramente el terreno. Los reproductores NPC/no están incluidos en esta lista.
    VAR groundItems = UO.GetContent('ground')
    UO.Print(STR(GetArrayLength(groundItems)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID="ground" selecciona claramente el terreno. Los reproductores NPC/no están incluidos en esta lista.
- El radio de búsqueda aquí no se limita a FindDistance. Para el filtro type y la distancia hay GetWorldItems(type,color,distance).

---

[ru](API-UO-GetContent) · [en](API-UO-GetContent-en) · [uk](API-UO-GetContent-uk) · [de](API-UO-GetContent-de) · [fr](API-UO-GetContent-fr) · [it](API-UO-GetContent-it) · [es](API-UO-GetContent-es) · [zh-tw](API-UO-GetContent-zh-tw) · [ja](API-UO-GetContent-ja) · [ko](API-UO-GetContent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
