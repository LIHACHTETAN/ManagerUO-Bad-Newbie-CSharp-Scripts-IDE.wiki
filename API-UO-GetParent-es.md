# UO.GetParent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el padre inmediato del elemento.

## Sintaxis exacta

```text
UO.GetParent(ObjID:Any) -> Any
```

## Parámetros

- `ObjID` — Serial/ID de un objeto específico: Integer, cadena decimal/hex o alias establecido self, backpack, lasttarget, lastobject o nombre AddObject. Este no es graphic/type.

## Devuelve

Integer — serial del propietario del contenedor/carácter. Para un artículo en tierra, este es 0 o -1 (bits 0xFFFFFFFF), dependiendo de la entrada del cliente. Para un objeto desconocido o Mobile - 0. Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el propietario raíz de la bolsa anidada.

## Comportamiento

- Se lee el campo Container de un elemento local, sin recorrido recursivo y acceso al servidor. Verifique Exists antes de interpretar un resultado nulo. Ground utiliza dos representaciones válidas.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el padre inmediato del elemento. En esta etapa se llama `ContainerOf`. Se lee el campo Container de un elemento local, sin recorrido recursivo y acceso al servidor. Verifique Exists antes de interpretar un resultado nulo. Ground utiliza dos representaciones válidas.

```csharp
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ContainerOf

El método `ContainerOf` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ContainerOf(int id) => Invoke(() => _world.Items.Get((uint)id) is Item item ? (int)item.Container : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ContainerOf`.

Resultado del comando externo: Integer - serial del propietario del contenedor/carácter. Para un artículo en tierra, este es 0 o -1 (bits 0xFFFFFFFF), dependiendo de la entrada del cliente. Para un objeto desconocido o Mobile - 0. Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el propietario raíz de la bolsa anidada.


## Ejemplos

### Descubra el contenedor del artículo.

```vb
# Descubra el contenedor del artículo.
#
# Lee el padre inmediato del elemento.
#
# Integer — serial del propietario del contenedor/carácter. Para un artículo en tierra, este es
# 0 o -1 (bits 0xFFFFFFFF), dependiendo de la entrada del cliente. Para un objeto desconocido o
# Mobile - 0. Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el
# propietario raíz de la bolsa anidada.

SUB Main()
    # item - serial de la pila encontrada. type=0x0EED se transmite únicamente por FindType.
    # parent denota la mochila en sí, no el personaje que contiene la mochila.

    # item - serial de la pila encontrada. type=0x0EED se transmite únicamente por FindType.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR parent = UO.GetParent(item)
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
# Integer — serial del propietario del contenedor/carácter. Para un artículo en tierra, este es
# 0 o -1 (bits 0xFFFFFFFF), dependiendo de la entrada del cliente. Para un objeto desconocido o
# Mobile - 0. Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el
# propietario raíz de la bolsa anidada.

SUB Main()
    # El argumento es la propia mochila.
    # El padre de la mochila equipada será el personaje serial.

    # El argumento es la propia mochila.
    VAR bag = UO.GetSerial('backpack')
    IF UO.Exists(bag) THEN
        UO.Print(CStr(UO.GetParent(bag)))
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
# Integer — serial del propietario del contenedor/carácter. Para un artículo en tierra, este es
# 0 o -1 (bits 0xFFFFFFFF), dependiendo de la entrada del cliente. Para un objeto desconocido o
# Mobile - 0. Este no es el graphic del contenedor, ni el ID del artículo en sí, ni el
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
            UO.Print(CStr(UO.GetParent(item)))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetContent("ground") proporciona elementos ID fuera de contenedores.
- Ambas representaciones de la tierra son válidas. Un padre nulo sin Exists no es suficiente para inferir la posición de un objeto.

---

[ru](API-UO-GetParent) · [en](API-UO-GetParent-en) · [uk](API-UO-GetParent-uk) · [de](API-UO-GetParent-de) · [fr](API-UO-GetParent-fr) · [it](API-UO-GetParent-it) · [es](API-UO-GetParent-es) · [zh-tw](API-UO-GetParent-zh-tw) · [ja](API-UO-GetParent-ja) · [ko](API-UO-GetParent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
