# UO.GetQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el número de unidades en una pila de elementos.

## Sintaxis exacta

```text
UO.GetQuantity(ObjID:Any) -> Any
UO.GetQuantity(id:Integer) -> Integer
UO.GetQuantity(id:String) -> Integer
```

## Parámetros

- `id` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self. Para este comando se requiere id.
- `ObjID` — Objeto Serial/ID, no graphic/type. Número, cadena hex, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia es verificada por Exists. El formulario registrado sin argumentos utiliza self. Para este comando se requiere id.

## Devuelve

Integer: campo Amount de un artículo específico. Una pila de unidades 1000 normalmente devuelve 1000; artículo único: 1. Para el desconocido serial y para el personaje, regresa 0. Esta no es la cantidad de elementos secundarios en el cofre, ni es el límite items del comando MassMove.

## Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetQuantity

Lee el número de unidades en una pila de elementos. Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor. Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Consulta Exists y las condiciones de una acción específica.

```csharp
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetQuantity`.

#### 2. GetQuantity

El método `GetQuantity` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetQuantity`.

```csharp
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetQuantity`.

#### 3. ExecuteClientApiCompatibility

El método `ExecuteClientApiCompatibility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetQuantity`.

```csharp
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 4. GetQuantity

El método `GetQuantity` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetQuantity(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item && !item.IsDestroyed ? item.Amount : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetQuantity`.

Resultado del comando externo: Integer - campo Amount de un ítem específico. Una pila de unidades 1000 normalmente devuelve 1000; artículo único: 1. Para el desconocido serial y para el personaje, regresa 0. Esta no es la cantidad de elementos secundarios en el cofre, ni es el límite items del comando MassMove.


## Ejemplos

### Ver el tamaño de la pila encontrada

```vb
# Ver el tamaño de la pila encontrada
#
# Lee el número de unidades en una pila de elementos.
#
# Integer: campo Amount de un artículo específico. Una pila de unidades 1000 normalmente
# devuelve 1000; artículo único: 1. Para el desconocido serial y para el personaje, regresa 0.
# Esta no es la cantidad de elementos secundarios en el cofre, ni es el límite items del comando
# MassMove.

SUB Main()
    # FindType busca oro type de cualquier color en la mochila.
    # gold contiene un serial, por lo que amount solo se aplica a una pila encontrada.

    # FindType busca oro type de cualquier color en la mochila.
    VAR gold = UO.FindType(0x0EED, -1, 'backpack')
    IF gold <> '' THEN
        VAR amount = UO.GetQuantity(gold)
        UO.Print('Units in this stack: ' + STR(amount))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindType busca oro type de cualquier color en la mochila.
- gold contiene un serial, por lo que amount solo se aplica a una pila encontrada.

### Consultar cantidad mínima

```vb
# Consultar cantidad mínima
#
# Lee el número de unidades en una pila de elementos.
#
# Integer: campo Amount de un artículo específico. Una pila de unidades 1000 normalmente
# devuelve 1000; artículo único: 1. Para el desconocido serial y para el personaje, regresa 0.
# Esta no es la cantidad de elementos secundarios en el cofre, ni es el límite items del comando
# MassMove.

SUB Main()
    # id=sample - último artículo usado.
    # 50 significa los de esta pila. El 50 del items individual no se cuenta aquí.

    # id=sample - último artículo usado.
    VAR sample = UO.GetSerial('lastobject')
    IF UO.Exists(sample) THEN
        IF UO.GetQuantity(sample) >= 50 THEN
            UO.Print('At least 50 units in this item')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id=sample - último artículo usado.
- 50 significa los de esta pila. El 50 del items individual no se cuenta aquí.

### Distinguir el número de pilas de las unidades.

```vb
# Distinguir el número de pilas de las unidades.
#
# Lee el número de unidades en una pila de elementos.
#
# Integer: campo Amount de un artículo específico. Una pila de unidades 1000 normalmente
# devuelve 1000; artículo único: 1. Para el desconocido serial y para el personaje, regresa 0.
# Esta no es la cantidad de elementos secundarios en el cofre, ni es el límite items del comando
# MassMove.

SUB Main()
    # FindCount se refiere a los últimos resultados de búsqueda; GetQuantity - a un serial.
    # Los números pueden variar mucho. MassMove quantity limita todo el items, incluidas las pilas.

    # FindCount se refiere a los últimos resultados de búsqueda; GetQuantity - a un serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    VAR stacks = UO.FindCount()
    IF item <> '' THEN
        VAR units = UO.GetQuantity(item)
        UO.Print('Matching items: ' + STR(stacks))
        UO.Print('Units in selected item: ' + STR(units))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindCount se refiere a los últimos resultados de búsqueda; GetQuantity - a un serial.
- Los números pueden variar mucho. MassMove quantity limita todo el items, incluidas las pilas.

---

[ru](API-UO-GetQuantity) · [en](API-UO-GetQuantity-en) · [uk](API-UO-GetQuantity-uk) · [de](API-UO-GetQuantity-de) · [fr](API-UO-GetQuantity-fr) · [it](API-UO-GetQuantity-it) · [es](API-UO-GetQuantity-es) · [zh-tw](API-UO-GetQuantity-zh-tw) · [ja](API-UO-GetQuantity-ja) · [ko](API-UO-GetQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
