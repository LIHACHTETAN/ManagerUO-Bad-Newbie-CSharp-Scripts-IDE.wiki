# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra un elemento en la capa especificada del equipo de tu propio personaje.

## Sintaxis exacta

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## Parámetros

- `layer` — Un argumento obligatorio: número de capa 1..29 o un nombre de cadena de la lista siguiente. El número 0 y el nombre Invalid dan como resultado 0. Se ignoran las mayúsculas y minúsculas y los espacios finales del nombre. Un nombre de cadena desconocido provoca un error de secuencia de comandos; la cadena numérica "1" no reemplaza el número 1.
- `LayerType` — Un argumento obligatorio: número de capa 1..29 o un nombre de cadena de la lista siguiente. El número 0 y el nombre Invalid dan como resultado 0. Se ignoran las mayúsculas y minúsculas y los espacios finales del nombre. Un nombre de cadena desconocido provoca un error de secuencia de comandos; la cadena numérica "1" no reemplaza el número 1.

## Devuelve

El formulario numérico devuelve Integer - serial para el elemento, o 0 para una capa vacía/no válida. El formato de cadena devuelve String del formato "0x40001001" si se encuentra el elemento; en caso contrario, Integer 0. Este es el ID del artículo, no el número de capa, graphic/type o la cantidad. Los metadatos del formulario de cadena Any reflejan dos posibles tipos de resultados.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- Se están verificando los datos del equipo self. El equipo no abre la bolsa, no se pone el artículo ni envía una solicitud de inspección.
- Los números fuera de 1..29 dan 0 sin conversión de módulo a 256; por ejemplo, 257 no puede seleccionar la mano derecha.
- Todas las capas numéricas y nombres de cadenas admitidos:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ObjAtLayer

Encuentra un elemento en la capa especificada del equipo de tu propio personaje.

Formularios registrados:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 3. GetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se están verificando los datos del equipo self. El equipo no abre la bolsa, no se pone el artículo ni envía una solicitud de inspección.

Fragmento probado C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetObject`.

#### 4. GetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Los números fuera de 1..29 dan 0 sin conversión de módulo a 256; por ejemplo, 257 no puede seleccionar la mano derecha.

Fragmento probado C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetObject`.

#### 5. GetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Todas las capas numéricas y nombres de cadenas admitidos:

Fragmento probado C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetObject`.

#### 6. GetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.

Fragmento probado C#:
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

#### 7. ObjAtLayer

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.

Fragmento probado C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ObjAtLayer`.

El formulario numérico devuelve Integer - serial para el elemento, o 0 para una capa vacía/no válida. El formato de cadena devuelve String del formato "0x40001001" si se encuentra el elemento; en caso contrario, Integer 0. Este es el ID del artículo, no el número de capa, graphic/type o la cantidad. Los metadatos del formulario de cadena Any reflejan dos posibles tipos de resultados.


## Ejemplos

### Elemento a la derecha por nombre de capa

```vb
# Elemento a la derecha por nombre de capa
#
# Encuentra un elemento en la capa especificada del equipo de tu propio personaje.
#
# El formulario numérico devuelve Integer - serial para el elemento, o 0 para una capa vacía/no válida.
# El formato de cadena devuelve String del formato "0x40001001" si se encuentra el elemento; en caso contrario, Integer 0. esto
# ID del artículo, no el número de capa, graphic/type o la cantidad. Forma de cadena de metadatos Any
# reflejan dos posibles tipos de resultados.

SUB Main()
    # Rhand selecciona la capa 1. Si tiene éxito, hand — hex-string; en caso de ausencia, el número 0.
    # STR le permite mostrar ambos tipos posibles. El resultado no puede confundirse con las armas graphic.

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Rhand selecciona la capa 1. Si tiene éxito, hand — hex-string; en caso de ausencia, el número 0.
- STR le permite mostrar ambos tipos posibles. El resultado no puede confundirse con las armas graphic.

### Propiedades numéricas de capa y elemento

```vb
# Propiedades numéricas de capa y elemento
#
# Encuentra un elemento en la capa especificada del equipo de tu propio personaje.
#
# El formulario numérico devuelve Integer - serial para el elemento, o 0 para una capa vacía/no válida.
# El formato de cadena devuelve String del formato "0x40001001" si se encuentra el elemento; en caso contrario, Integer 0. esto
# ID del artículo, no el número de capa, graphic/type o la cantidad. Forma de cadena de metadatos Any
# reflejan dos posibles tipos de resultados.

SUB Main()
    # El número 2 selecciona TwoHanded. Este formulario siempre devuelve Integer.
    # Exists comprueba que se puedan leer las propiedades del elemento. GetGraphic devuelve un separado
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El número 2 selecciona TwoHanded. Este formulario siempre devuelve Integer.
- Exists comprueba que se puedan leer las propiedades del elemento. GetGraphic devuelve un type independiente.

### Consigue la mochila y comprueba si hay una capa no válida.

```vb
# Consigue la mochila y comprueba si hay una capa no válida.
#
# Encuentra un elemento en la capa especificada del equipo de tu propio personaje.
#
# El formulario numérico devuelve Integer - serial para el elemento, o 0 para una capa vacía/no válida.
# El formato de cadena devuelve String del formato "0x40001001" si se encuentra el elemento; en caso contrario, Integer 0. esto
# ID del artículo, no el número de capa, graphic/type o la cantidad. Forma de cadena de metadatos Any
# reflejan dos posibles tipos de resultados.

SUB Main()
    # 21 - capa Backpack; El resultado 0 es posible antes de cargar el equipo.
    # 257 está fuera de la lista y siempre da 0. Esta no es una designación alternativa para la capa 1.

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 21 - capa Backpack; El resultado 0 es posible antes de cargar el equipo.
- 257 está fuera de la lista y siempre da 0. Esta no es una designación alternativa para la capa 1.

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
