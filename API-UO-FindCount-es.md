# UO.FindCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cuenta objetos encontrados o unidades de una pila mediante su ID.

## Sintaxis exacta

```text
UO.FindCount() -> Integer
UO.FindCount(id:Any) -> Integer
```

## Parámetros

- `id` — Opcional solo para FindCount. Serial de un objeto: Integer, cadena decimal/hexadecimal, lasttarget, lastobject, backpack o nombre AddObject. Usar ID, no graphic/type. Nombre desconocido: 0. self identifica al personaje y aquí da 0. Sin argumento lee el número de objetos encontrados.

## Devuelve

Integer — FindCount() cuenta objetos: una pila cuenta como un item. FindCount(id) lee su Amount actual; los ID desconocidos/eliminados y los personajes devuelven 0. Un objeto no apilable normalmente tiene Amount=1. No devuelve ID, type ni Boolean.

## Comportamiento

- FindType con 1–5 argumentos, FindTypeEx y Count/CountEx/CountGround sustituyen los resultados de este script. Una búsqueda sin coincidencias vacía la instantánea. Guardar los valores necesarios antes de otra búsqueda.
- Estas llamadas no buscan, abren contenedores, mueven objetos ni envían paquetes. Leen datos cargados por el cliente. FindCount(id) no necesita una búsqueda anterior ni modifica sus resultados.
- FindItem/FindCount()/FindFullQuantity son instantáneas de la búsqueda. FindQuantity y FindCount(id) leen la cantidad actual; el objeto puede cambiar o desaparecer después de buscar.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. FindCount

Lee el número de unos en la pila especificada si se pasa ID. La forma sin argumentos conserva un significado separado: el número de objetos de la última búsqueda. En esta etapa se llama `FindCount`. FindCount(id) equivale a leer GetQuantity(id), no activa una búsqueda y no modifica FindItem/FindCount()/FindFullQuantity/GetFoundItems. ID significa serial de un artículo específico, no type. El cambio en cantidad se refleja en la próxima llamada a FindCount(id). La cantidad del artículo eliminado es 0; no busca automáticamente otra pila. Se conserva la compatibilidad original sin argumentos: FindCount() cuenta objetos. Ayuda Stealth:  ; FindQuantity() lee una pila encontrada, FindFullQuantity() suma las de la última búsqueda. Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplazan los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea. Una nueva búsqueda sin coincidencias restablece FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

```csharp
public int FindCount() => bridge.FindCount();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindCount`.

#### 2. FindCount

El método `FindCount` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetQuantity`.

```csharp
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `FindCount`.

#### 3. FindCount

El método `FindCount` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int FindCount() => _findCount;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindCount`.

#### 4. GetQuantity

El método `GetQuantity` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetQuantity`.

Resultado del comando externo: Integer: FindCount(id): el número de unidades en la pila especificada (Amount); un elemento único normal da 1, un elemento desconocido/eliminado, un alias erróneo o Mobile da 0. FindCount() sin ID es el número de objetos en la última búsqueda: una pila se considera un objeto independientemente de Amount. Por ejemplo, tres pilas de 20, 50 y 100: FindCount()=3, FindCount(ID de la segunda pila)=50, FindFullQuantity()=170.


## Ejemplos

### Leer una búsqueda de oro

```vb
# Leer una búsqueda de oro
#
# Cuenta objetos encontrados o unidades de una pila mediante su ID.
#
# Integer — FindCount() cuenta objetos: una pila cuenta como un item. FindCount(id) lee su
# Amount actual; los ID desconocidos/eliminados y los personajes devuelven 0. Un objeto no
# apilable normalmente tiene Amount=1. No devuelve ID, type ni Boolean.

SUB Main()
    # type=0x0EED es oro; color=-1 acepta cualquier color; backpack selecciona el contenido directo
    # con esta forma de FindType. value guarda el resultado; STR lo muestra como texto.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindCount()
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0EED es oro; color=-1 acepta cualquier color; backpack selecciona el contenido directo con esta forma de FindType. value guarda el resultado; STR lo muestra como texto.

### Comparar objetos, pila y total

```vb
# Comparar objetos, pila y total
#
# Cuenta objetos encontrados o unidades de una pila mediante su ID.
#
# Integer — FindCount() cuenta objetos: una pila cuenta como un item. FindCount(id) lee su
# Amount actual; los ID desconocidos/eliminados y los personajes devuelven 0. Un objeto no
# apilable normalmente tiene Amount=1. No devuelve ID, type ni Boolean.

SUB Main()
    # Las cuatro lecturas siguen la misma búsqueda. Dos pilas de 50: objetos=2, primera pila=50,
    # total=100. FindItem es el ID único de la primera pila, no su type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las cuatro lecturas siguen la misma búsqueda. Dos pilas de 50: objetos=2, primera pila=50, total=100. FindItem es el ID único de la primera pila, no su type.

### Guardar un valor antes de buscar otra vez

```vb
# Guardar un valor antes de buscar otra vez
#
# Cuenta objetos encontrados o unidades de una pila mediante su ID.
#
# Integer — FindCount() cuenta objetos: una pila cuenta como un item. FindCount(id) lee su
# Amount actual; los ID desconocidos/eliminados y los personajes devuelven 0. Un objeto no
# apilable normalmente tiene Amount=1. No devuelve ID, type ni Boolean.

SUB Main()
    # El primer type es oro; 0x0F7A es otro reactivo. El segundo FindType sustituye la instantánea.
    # saved conserva el valor anterior; la última lectura usa el nuevo resultado.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindCount()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindCount()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer type es oro; 0x0F7A es otro reactivo. El segundo FindType sustituye la instantánea. saved conserva el valor anterior; la última lectura usa el nuevo resultado.

### Leer directamente un objeto por ID

```vb
# Leer directamente un objeto por ID
#
# Cuenta objetos encontrados o unidades de una pila mediante su ID.
#
# Integer — FindCount() cuenta objetos: una pila cuenta como un item. FindCount(id) lee su
# Amount actual; los ID desconocidos/eliminados y los personajes devuelven 0. Un objeto no
# apilable normalmente tiene Amount=1. No devuelve ID, type ni Boolean.

SUB Main()
    # lasttarget debe identificar un objeto ya seleccionado en el juego. No aparece un nuevo cursor.
    # FindCount(id) lee la pila actual, devuelve 0 si falta el objeto y conserva la instantánea de
    # búsqueda.

    VAR id = lasttarget
    VAR amount = UO.FindCount(id)
    UO.Print(STR(amount))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget debe identificar un objeto ya seleccionado en el juego. No aparece un nuevo cursor. FindCount(id) lee la pila actual, devuelve 0 si falta el objeto y conserva la instantánea de búsqueda.

---

[ru](API-UO-FindCount) · [en](API-UO-FindCount-en) · [uk](API-UO-FindCount-uk) · [de](API-UO-FindCount-de) · [fr](API-UO-FindCount-fr) · [it](API-UO-FindCount-it) · [es](API-UO-FindCount-es) · [zh-tw](API-UO-FindCount-zh-tw) · [ja](API-UO-FindCount-ja) · [ko](API-UO-FindCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
