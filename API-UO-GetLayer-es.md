# UO.GetLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la capa de equipo real del elemento y la convierte al nombre de capa Basic.

## Sintaxis exacta

```text
UO.GetLayer() -> String
UO.GetLayer(id:Any) -> String
```

## Parámetros

- `id` — Serial de un objeto específico o un alias resoluble, como "self", "backpack", "lasttarget" o el nombre almacenado AddObject. Graphic/type no se transmite aquí. La forma sin argumentos utiliza self.

## Devuelve

String es el nombre de la capa, como "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Se devuelve el primer nombre canónico para el número de capa, por lo que Helmet se genera como "Hat" y Backpack se genera como "Bpack". La capa cero, elemento desconocido o self da como resultado "Invalid". Un número desconocido distinto de cero tiene el formato "0xNN". Esta no es la altura de serial, ni de graphic ni de Z.

## Comportamiento

- El comando lee los datos locales del cliente. No envía target y no cambia el objeto en el servidor.
- El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto por Exists(serial), y no solo por el valor de su propiedad.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetLayer

Lee la capa de equipo real del elemento y la convierte al nombre de capa Basic. El comando lee los datos locales del cliente. No envía target y no cambia el objeto en el servidor. El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto por Exists(serial), y no solo por el valor de su propiedad.

```csharp
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetLayer`.

#### 2. GetLayer

El método `GetLayer` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetLayer`.

```csharp
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetLayer`.

#### 3. GetLayer

El método `GetLayer` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetLayer(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Layer : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLayer`.

Resumen del comando externo: String es el nombre de la capa, como "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Se devuelve el primer nombre canónico para el número de capa, por lo que Helmet se genera como "Hat" y Backpack se genera como "Bpack". La capa cero, elemento desconocido o self da como resultado "Invalid". Un número desconocido distinto de cero tiene el formato "0xNN". Esta no es la altura de serial, ni de graphic ni de Z.


## Ejemplos

### Determinar la capa del objeto en la mano derecha.

```vb
# Determinar la capa del objeto en la mano derecha.
#
# Lee la capa de equipo real del elemento y la convierte al nombre de capa Basic.
#
# String es el nombre de la capa, como "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Se devuelve
# el primer nombre canónico para el número de capa, por lo que Helmet se genera como "Hat" y
# Backpack se genera como "Bpack". La capa cero, elemento desconocido o self da como resultado
# "Invalid". Un número desconocido distinto de cero tiene el formato "0xNN". Esta no es la
# altura de serial, ni de graphic ni de Z.

SUB Main()
    # ObjAtLayer("Rhand") selecciona un elemento de la derecha; 0 significa ranura vacía.
    # GetLayer recibe serial del elemento encontrado y devuelve la cadena "Rhand".

    # ObjAtLayer("Rhand") selecciona un elemento de la derecha; 0 significa ranura vacía.
    VAR item = UO.ObjAtLayer('Rhand')
    IF item <> 0 THEN
        VAR layer = UO.GetLayer(item)
        UO.Print(layer)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjAtLayer("Rhand") selecciona un elemento de la derecha; 0 significa ranura vacía.
- GetLayer recibe serial del elemento encontrado y devuelve la cadena "Rhand".

### Verifique el nombre de la capa de la mochila

```vb
# Verifique el nombre de la capa de la mochila
#
# Lee la capa de equipo real del elemento y la convierte al nombre de capa Basic.
#
# String es el nombre de la capa, como "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Se devuelve
# el primer nombre canónico para el número de capa, por lo que Helmet se genera como "Hat" y
# Backpack se genera como "Bpack". La capa cero, elemento desconocido o self da como resultado
# "Invalid". Un número desconocido distinto de cero tiene el formato "0xNN". Esta no es la
# altura de serial, ni de graphic ni de Z.

SUB Main()
    # id="backpack" — serial de la mochila del personaje actual.
    # Se comprueba el nombre canónico Bpack, no el alias Backpack.

    # id="backpack" — serial de la mochila del personaje actual.
    VAR layer = UO.GetLayer('backpack')
    IF layer = 'Bpack' THEN
        UO.Print('Player backpack layer')
    ELSE
        UO.Print('Layer: ' + layer)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id="backpack" — serial de la mochila del personaje actual.
- Se comprueba el nombre canónico Bpack, no el alias Backpack.

### Manejar la falta de equipo.

```vb
# Manejar la falta de equipo.
#
# Lee la capa de equipo real del elemento y la convierte al nombre de capa Basic.
#
# String es el nombre de la capa, como "Rhand", "Lhand", "Hat", "Bpack" o "Mount". Se devuelve
# el primer nombre canónico para el número de capa, por lo que Helmet se genera como "Hat" y
# Backpack se genera como "Bpack". La capa cero, elemento desconocido o self da como resultado
# "Invalid". Un número desconocido distinto de cero tiene el formato "0xNN". Esta no es la
# altura de serial, ni de graphic ni de Z.

SUB Main()
    # lastobject debe ser un alias de artículo válido.
    # Invalid significa capa cero. Esto en sí mismo no prueba que falte el artículo: el artículo en
    # la bolsa tampoco está equipado.

    # lastobject debe ser un alias de artículo válido.
    VAR layer = UO.GetLayer('lastobject')
    IF layer = 'Invalid' THEN
        UO.Print('No equipment layer')
    ELSE
        UO.Print('Equipment layer: ' + layer)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lastobject debe ser un alias de artículo válido.
- Invalid significa capa cero. Esto en sí mismo no prueba que falte el artículo: el artículo en la bolsa tampoco está equipado.

---

[ru](API-UO-GetLayer) · [en](API-UO-GetLayer-en) · [uk](API-UO-GetLayer-uk) · [de](API-UO-GetLayer-de) · [fr](API-UO-GetLayer-fr) · [it](API-UO-GetLayer-it) · [es](API-UO-GetLayer-es) · [zh-tw](API-UO-GetLayer-zh-tw) · [ja](API-UO-GetLayer-ja) · [ko](API-UO-GetLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
