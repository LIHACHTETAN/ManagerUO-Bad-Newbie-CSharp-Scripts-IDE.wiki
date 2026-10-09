# UO.GetMultis

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lista de objetos cargados reconocidos por el cliente como casas/multi.

## Sintaxis exacta

```text
UO.GetMultis() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array<Integer>: elementos del mundo serial para los cuales IsHouse devuelve 1. Vacíe Array si no existen tales objetos. Estas son casas ID, no una lista de componentes gráficos, ni coordenadas, ni una lista de todas las casas en el servidor.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- Los datos se leen de los elementos del mundo cargados. Para componentes de una casa, utilice GetMultiAllParts(serial).

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lista de objetos cargados reconocidos por el cliente como home/multi. En esta etapa, se llama a `GetWorldItems`, `IsHouse`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. Los datos se leen de los elementos del mundo cargados. Para componentes de una casa, utilice GetMultiAllParts(serial).

```csharp
case "getmultis":
                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetWorldItems

El método `GetWorldItems` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWorldItems`.

#### 3. IsHouse

El método `IsHouse` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int IsHouse(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.IsMulti == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsHouse`.

Resultado del comando externo: Array<Integer> - Objetos del mundo serial, para los cuales IsHouse devuelve 1. Vacíe Array si no existen tales objetos. Estas son casas ID, no una lista de componentes gráficos, ni coordenadas, ni una lista de todas las casas en el servidor.


## Ejemplos

### Obtener tamaño de lista

```vb
# Obtener tamaño de lista
#
# Lista de objetos cargados reconocidos por el cliente como casas/multi.
#
# Array<Integer>: elementos del mundo serial para los cuales IsHouse devuelve 1. Vacíe Array si
# no existen tales objetos. Estas son casas ID, no una lista de componentes gráficos, ni
# coordenadas, ni una lista de todas las casas en el servidor.

SUB Main()
    # No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
    # Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

    # No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
    VAR items = UO.GetMultis()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
- Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

### Omitir todos los encontrados ID

```vb
# Omitir todos los encontrados ID
#
# Lista de objetos cargados reconocidos por el cliente como casas/multi.
#
# Array<Integer>: elementos del mundo serial para los cuales IsHouse devuelve 1. Vacíe Array si
# no existen tales objetos. Estas son casas ID, no una lista de componentes gráficos, ni
# coordenadas, ni una lista de todas las casas en el servidor.

SUB Main()
    # No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
    # items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al
    # último índice.

    # No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
    VAR items = UO.GetMultis()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
- items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al último índice.

### Verifique la primera entrada antes de leer.

```vb
# Verifique la primera entrada antes de leer.
#
# Lista de objetos cargados reconocidos por el cliente como casas/multi.
#
# Array<Integer>: elementos del mundo serial para los cuales IsHouse devuelve 1. Vacíe Array si
# no existen tales objetos. Estas son casas ID, no una lista de componentes gráficos, ni
# coordenadas, ni una lista de todas las casas en el servidor.

SUB Main()
    # No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
    # Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto
    # ahora. Orden sin clasificación explícita no significa cercanía.

    # No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
    VAR items = UO.GetMultis()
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

- No hay parámetros; Se seleccionan los elementos cargados de casas/multi.
- Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto ahora. Orden sin clasificación explícita no significa cercanía.

---

[ru](API-UO-GetMultis) · [en](API-UO-GetMultis-en) · [uk](API-UO-GetMultis-uk) · [de](API-UO-GetMultis-de) · [fr](API-UO-GetMultis-fr) · [it](API-UO-GetMultis-it) · [es](API-UO-GetMultis-es) · [zh-tw](API-UO-GetMultis-zh-tw) · [ja](API-UO-GetMultis-ja) · [ko](API-UO-GetMultis-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
