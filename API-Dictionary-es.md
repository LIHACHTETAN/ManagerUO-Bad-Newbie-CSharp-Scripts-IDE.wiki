# Dictionary

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Dictionary() crea una colección clave → valor. Use los métodos del objeto devuelto. Las claves numéricas y textuales son distintas; "ore" y "Ore" también difieren.

## Sintaxis exacta

```text
Dictionary() -> Object
Dictionary(source:Any) -> Object
```

## Parámetros

- `source` — source: omitirlo crea una colección vacía. List acepta una matriz o List; Dictionary acepta Dictionary. Se copia el contenedor exterior y se comparten referencias anidadas.

## Devuelve

El constructor devuelve Object:Dictionary. Item/índice/Get devuelven valores; Count cuenta claves. ContainsKey/Remove devuelven 1=TRUE o 0=FALSE. Add/Set/Clear devuelven Unit; Keys/Values, nuevos Array. For Each entrega entradas: Key() devuelve la clave, Value() su valor.

## Comportamiento

- index / key: posiciones List numéricas enteras desde 0; Insert también admite Count(). Dictionary admite texto o números finitos. Los números 1 y 1.0 identifican una clave; el texto "1", otra.
- value: valor Basic inicializado, incluida matriz o colección. Unit no se puede almacenar. Igualdad numérica, texto sensible a mayúsculas o identidad de referencias.
- fallback: Get devuelve este valor si falta la clave, sin insertarla. Todos los argumentos, incluida la expresión fallback, se evalúan antes de llamar.
- Add rechaza una clave existente sin sobrescribir. Set/índice crea o reemplaza; Item/índice exige una clave existente, Get ofrece un valor alternativo. Remove devuelve 0 si falta; Clear vacía todo.
- NaN, infinito, matrices, objetos y Unit no son claves válidas. El orden no está garantizado. Cada entrada conserva su pareja incluso al avanzar a otras iteraciones.
- Keys/Values crean copias superficiales. Recorra Keys() para eliminar/reemplazar; For Each directo sobre el diccionario produce objetos de entrada.
- Modificar durante For Each directo, incluso con Set, produce un error capturable en el siguiente paso. Try/Finally se desenrolla correctamente. Los cambios rechazados conservan los datos.
- Los alias y ByVal comparten la colección. Las copias duplican solo el contenedor exterior. ByRef indexado y la asignación compuesta evalúan contenedor/clave una vez; reemplazar la variable no redirige la escritura.
- Son datos locales del script: los métodos no mueven objetos del juego ni usan la red. Una pila guardada como elemento ocupa una posición.

### Funciones internas: parámetros, estado e implementación real.

Se analiza la creación de Dictionary y las posteriores llamadas explícitas a métodos de objetos a partir de los ejemplos. El constructor crea un diccionario vacío o copia entradas; Add y GetAt indexado se realizan en operaciones separadas en el objeto resultante.

#### 1. BasicDictionary

Dictionary() crea un diccionario clave → valor. Los métodos se llaman en el objeto recibido. Las teclas numéricas y de texto son diferentes; "ore" y "Ore" son claves diferentes. index / key: la posición List es un valor numérico entero de 0; Insert también permite Count(). Clave Dictionary - texto o número final. Los números numéricos 1 y 1.0 son una clave, la cadena "1" es otra. value: valor inicializado de Basic, incluidas matrices y colecciones anidadas. Unit no se puede almacenar. Se comparan valores numéricos, texto que distingue entre mayúsculas y minúsculas o identidad de referencias de matrices/objetos. fallback: Get devuelve este valor si no hay clave, sin agregarla. Todos los argumentos, incluida la expresión fallback, se evalúan antes de llamar al método. Add no sobrescribe la clave existente, pero produce un error. Set y la entrada clave agregan o reemplazan un valor. Item/index requiere una clave, Get permite un valor alternativo. Remove devuelve 0 si no hay clave; Clear borra el diccionario. NaN, infinito, matrices, objetos y Unit no están permitidos como claves. El orden de las claves no está garantizado. Cada entrada de búsqueda almacena su propio par; el registro guardado no se modifica en la siguiente iteración. Keys/Values devuelven copias superficiales. Para eliminar/reemplazar al iterar, use Keys(); For Each produce objetos de registro utilizando el propio diccionario. Cambiar la colección durante For Each inmediato, incluido Set, provoca un error que se puede detectar en el siguiente paso. Try/Finally sale correctamente. Un cambio fallido conserva los datos originales. Los alias y argumentos de ByVal comparten una colección común. El constructor de copias y las instantáneas solo copian el contenedor exterior. El ByRef indexado y la asignación compuesta evalúan el contenedor/clave una vez; reemplazar una variable no redirige la escritura. Estos son datos de script local: los métodos no transfieren elementos en el juego y no acceden a la red. Una pila almacenada por un elemento ocupa una posición en la lista.

```csharp
private static InjectionObject BasicDictionary() => new DictionaryObject();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicDictionary`.

#### 2. BasicDictionary

El método `BasicDictionary` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static InjectionObject BasicDictionary(InjectionValue source) => new DictionaryObject(source);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicDictionary`.

#### 3. DictionaryObject

El método `DictionaryObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal DictionaryObject() : base("Dictionary")
        {
            Register(new NativeSubrutineDefinition("Add", (Action<InjectionValue, InjectionValue>)Add));
            Register(new NativeSubrutineDefinition("Item", (Func<InjectionValue, InjectionValue>)GetAt));
            Register(new NativeSubrutineDefinition("Set", (Action<InjectionValue, InjectionValue>)SetAt));
            Register(new NativeSubrutineDefinition("Get", (Func<InjectionValue, InjectionValue, InjectionValue>)Get));
            Register(new NativeSubrutineDefinition("Count", (Func<int>)Count));
            Register(new NativeSubrutineDefinition("ContainsKey", (Func<InjectionValue, int>)ContainsKey));
            Register(new NativeSubrutineDefinition("Remove", (Func<InjectionValue, int>)Remove));
            Register(new NativeSubrutineDefinition("Clear", (Action)Clear));
            Register(new NativeSubrutineDefinition("Keys", (Func<InjectionValue[]>)Keys));
            Register(new NativeSubrutineDefinition("Values", (Func<InjectionValue[]>)Values));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; función `DictionaryObject`.

#### 4. DictionaryObject

El método `DictionaryObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. Las ramas de error arrojan StatementFailedException: las condiciones se dan en el código.

```csharp
internal DictionaryObject(InjectionValue source) : this()
        {
            if (!(source.Object is DictionaryObject dictionary))
                throw new StatementFailedException("Dictionary(source) requires a Dictionary.");
            lock (dictionary.gate)
                foreach (var entry in dictionary.items) items.Add(entry.Key, entry.Value);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; función `DictionaryObject`.

#### 5. Add

El método `Add` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. Las ramas de error arrojan StatementFailedException: las condiciones se dan en el código.

```csharp
public void Add(InjectionValue key, InjectionValue value)
        {
            CollectionArguments.Key(key);
            CollectionArguments.Value(value);
            lock (gate)
            {
                if (items.ContainsKey(key)) throw new StatementFailedException($"Dictionary already contains key '{key}'.");
                items.Add(key, value);
                version++;
            }
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; función `Add`.

#### 6. GetAt

El método `GetAt` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. Las ramas de error arrojan StatementFailedException: las condiciones se dan en el código.

```csharp
public InjectionValue GetAt(InjectionValue key)
        {
            CollectionArguments.Key(key);
            lock (gate)
            {
                if (items.TryGetValue(key, out var value)) return value;
                throw new StatementFailedException($"Dictionary key '{key}' was not found.");
            }
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/ObjectTypes/DictionaryObject.cs`; función `GetAt`.

Resultado del comando externo: El constructor devuelve Object:Dictionary. Item, índice de lectura y valor de retorno Get; Count: número de claves. ContainsKey/Remove devuelve 1=TRUE o 0=FALSE. Add/Set/Clear devuelve Unit; Keys/Values - nuevo Array. For Each produce registros: Key() devuelve la clave, Value() devuelve el valor.


## Ejemplos

### Tipos de claves y valor alternativo

```vb
# Tipos de claves y valor alternativo
#
# Dictionary() crea una colección clave → valor. Use los métodos del objeto devuelto. Las claves
# numéricas y textuales son distintas; "ore" y "Ore" también difieren.
#
# El constructor devuelve Object:Dictionary. Item/índice/Get devuelven valores; Count cuenta
# claves. ContainsKey/Remove devuelven 1=TRUE o 0=FALSE. Add/Set/Clear devuelven Unit;
# Keys/Values, nuevos Array. For Each entrega entradas: Key() devuelve la clave, Value() su
# valor.

Option Explicit On
Sub Main()
    # "ore" cambia de 5 a 8. La clave numérica 1 guarda 2, el texto "1" guarda 3. Get("wood",7)
    # devuelve 7 sin inserción. Main devuelve 8*100+2*10+3+7, Integer 830.

    Var values = Dictionary()
    values.Add("ore", 5)
    values.Set("ore", 8)
    values[1] = 2
    values["1"] = 3
    Return values.Item("ore")*100 + values[1]*10 + values["1"] + values.Get("wood", 7)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- "ore" cambia de 5 a 8. La clave numérica 1 guarda 2, el texto "1" guarda 3. Get("wood",7) devuelve 7 sin inserción. Main devuelve 8*100+2*10+3+7, Integer 830.

### Entradas, copias y eliminación

```vb
# Entradas, copias y eliminación
#
# Dictionary() crea una colección clave → valor. Use los métodos del objeto devuelto. Las claves
# numéricas y textuales son distintas; "ore" y "Ore" también difieren.
#
# El constructor devuelve Object:Dictionary. Item/índice/Get devuelven valores; Count cuenta
# claves. ContainsKey/Remove devuelven 1=TRUE o 0=FALSE. Add/Set/Clear devuelven Unit;
# Keys/Values, nuevos Array. For Each entrega entradas: Key() devuelve la clave, Value() su
# valor.

Option Explicit On
Sub Main()
    # Los valores suman 5. Keys() permite eliminar durante el recorrido. copied conserva ore=2 y
    # snapshot dos valores. Tras Clear, Count()=0. Main devuelve 5*100+2*10+2+0, Integer 522.

    Var values = Dictionary()
    values.Add("ore", 2)
    values.Add("wood", 3)
    Var copied = Dictionary(values)
    Var snapshot = values.Values()
    Var total = 0
    For Each entry In values
        If values.ContainsKey(entry.Key()) Then
            total += entry.Value()
        End If
    Next
    For Each key In values.Keys()
        values.Remove(key)
    Next
    values.Clear()
    Return total*100 + copied["ore"]*10 + GetArrayLength(snapshot) + values.Count()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Los valores suman 5. Keys() permite eliminar durante el recorrido. copied conserva ore=2 y snapshot dos valores. Tras Clear, Count()=0. Main devuelve 5*100+2*10+2+0, Integer 522.

### Gestionar claves duplicadas

```vb
# Gestionar claves duplicadas
#
# Dictionary() crea una colección clave → valor. Use los métodos del objeto devuelto. Las claves
# numéricas y textuales son distintas; "ore" y "Ore" también difieren.
#
# El constructor devuelve Object:Dictionary. Item/índice/Get devuelven valores; Count cuenta
# claves. ContainsKey/Remove devuelven 1=TRUE o 0=FALSE. Add/Set/Clear devuelven Unit;
# Keys/Values, nuevos Array. For Each entrega entradas: Key() devuelve la clave, Value() su
# valor.

Option Explicit On
Sub Main()
    # El primer Add guarda ore=4. El segundo con 7 genera un error; Catch pone caught=1. ore=4 se
    # conserva. Main devuelve 4*10+1, Integer 41.

    Var values = Dictionary()
    values.Add("ore", 4)
    Var caught = 0
    Try
        values.Add("ore", 7)
    Catch problem
        caught = 1
    End Try
    Return values["ore"]*10 + caught
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El primer Add guarda ore=4. El segundo con 7 genera un error; Catch pone caught=1. ore=4 se conserva. Main devuelve 4*10+1, Integer 41.

---

[ru](API-Dictionary) · [en](API-Dictionary-en) · [uk](API-Dictionary-uk) · [de](API-Dictionary-de) · [fr](API-Dictionary-fr) · [it](API-Dictionary-it) · [es](API-Dictionary-es) · [zh-tw](API-Dictionary-zh-tw) · [ja](API-Dictionary-ja) · [ko](API-Dictionary-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
