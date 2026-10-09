# UO.ContainerOf

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el padre inmediato del elemento.

## Sintaxis exacta

```text
UO.ContainerOf(name:Any) -> String
```

## Parámetros

- `name` — Serial/ID de un objeto específico: Integer, cadena decimal/hex o alias establecido self, backpack, lasttarget, lastobject o nombre AddObject. Este no es graphic/type.

## Devuelve

String de la forma "0x40001234" - serial del propietario del contenedor/carácter. Para un artículo en el suelo es "0x00000000" o "0xFFFFFFFF". Para nombre/objeto desconocido o Mobile - "0x00000000". Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el propietario raíz de la bolsa anidada.

## Comportamiento

- Se lee el campo Container de un elemento local, sin recorrido recursivo y acceso al servidor. Verifique Exists antes de interpretar un resultado nulo. Ground utiliza dos representaciones válidas.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ContainerOf

Lee el padre inmediato del elemento. En esta etapa se llama `ContainerOf`. Se lee el campo Container de un elemento local, sin recorrido recursivo y acceso al servidor. Verifique Exists antes de interpretar un resultado nulo. Ground utiliza dos representaciones válidas.

```csharp
public string ContainerOf(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
            {
                var containerId = bridge.ContainerOf(id);
                if (containerId < 0)
                    return "0xFFFFFFFF";

                return $"0x{containerId:X8}";
            }

            return "0x00000000";
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ContainerOf`.

#### 2. ContainerOf

El método `ContainerOf` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ContainerOf`.

Resultado del comando externo: String de la forma "0x40001234" - serial del carácter contenedor/propietario. Para un artículo en el suelo es "0x00000000" o "0xFFFFFFFF". Para nombre/objeto desconocido o Mobile - "0x00000000". Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el propietario raíz de la bolsa anidada.


## Ejemplos

### Descubra el contenedor del artículo.

```vb
# Descubra el contenedor del artículo.
#
# Lee el padre inmediato del elemento.
#
# String de la forma "0x40001234" - serial del propietario del contenedor/carácter. Para un
# artículo en el suelo es "0x00000000" o "0xFFFFFFFF". Para nombre/objeto desconocido o Mobile -
# "0x00000000". Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el
# propietario raíz de la bolsa anidada.

SUB Main()
    # item - serial de la pila encontrada. type=0x0EED se transmite únicamente por FindType.
    # parent denota la mochila en sí, no el personaje que contiene la mochila.

    # item - serial de la pila encontrada. type=0x0EED se transmite únicamente por FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.ContainerOf(item)
        UO.Print(CStr(parent))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- item - serial de la pila encontrada. type=0x0EED se transmite únicamente por FindType.
- parent denota la mochila en sí, no el personaje que contiene la mochila.

### Descubre el dueño de la mochila.

```vb
# Descubre el dueño de la mochila.
#
# Lee el padre inmediato del elemento.
#
# String de la forma "0x40001234" - serial del propietario del contenedor/carácter. Para un
# artículo en el suelo es "0x00000000" o "0xFFFFFFFF". Para nombre/objeto desconocido o Mobile -
# "0x00000000". Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el
# propietario raíz de la bolsa anidada.

SUB Main()
    # El argumento es la propia mochila.
    # El padre de la mochila equipada será el personaje serial.

    # El argumento es la propia mochila.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.ContainerOf(bag)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento es la propia mochila.
- El padre de la mochila equipada será el personaje serial.

### Verifique el artículo en el suelo.

```vb
# Verifique el artículo en el suelo.
#
# Lee el padre inmediato del elemento.
#
# String de la forma "0x40001234" - serial del propietario del contenedor/carácter. Para un
# artículo en el suelo es "0x00000000" o "0xFFFFFFFF". Para nombre/objeto desconocido o Mobile -
# "0x00000000". Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el
# propietario raíz de la bolsa anidada.

SUB Main()
    # GetContent("ground") proporciona elementos ID fuera de contenedores.
    # Ambas representaciones de la tierra son válidas. Un padre nulo sin Exists no es suficiente
    # para inferir la posición de un objeto.

    # GetContent("ground") proporciona elementos ID fuera de contenedores.
    VAR items = UO.GetContent('ground')
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print(CStr(UO.ContainerOf(item)))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetContent("ground") proporciona elementos ID fuera de contenedores.
- Ambas representaciones de la tierra son válidas. Un padre nulo sin Exists no es suficiente para inferir la posición de un objeto.

---

[ru](API-UO-ContainerOf) · [en](API-UO-ContainerOf-en) · [uk](API-UO-ContainerOf-uk) · [de](API-UO-ContainerOf-de) · [fr](API-UO-ContainerOf-fr) · [it](API-UO-ContainerOf-it) · [es](API-UO-ContainerOf-es) · [zh-tw](API-UO-ContainerOf-zh-tw) · [ja](API-UO-ContainerOf-ja) · [ko](API-UO-ContainerOf-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
