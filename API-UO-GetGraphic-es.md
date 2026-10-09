# UO.GetGraphic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.

## Sintaxis exacta

```text
UO.GetGraphic() -> String
UO.GetGraphic(id:Integer) -> String
UO.GetGraphic(id:String) -> String
```

## Parámetros

- `id` — Serial de un objeto específico o un alias resoluble, como "self", "backpack", "lasttarget" o el nombre almacenado AddObject. Graphic/type no se transmite aquí. La forma sin argumentos utiliza self.

## Devuelve

String de la forma "0x0EED" - objeto gráfico type/body. Este no es un ID/serial único. Para un objeto desconocido, bridge devuelve graphic 0, que tiene el formato "0x0000". El comando no devuelve true/false.

## Comportamiento

- El comando lee los datos locales del cliente. No envía target y no cambia el objeto en el servidor.
- El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto por Exists(serial), y no solo por el valor de su propiedad.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetGraphics

Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal. El comando lee los datos locales del cliente. No envía target y no cambia el objeto en el servidor. El número 0 puede ser un valor de datos válido. Verifique la ausencia de un objeto por Exists(serial), y no solo por el valor de su propiedad.

```csharp
public string GetGraphics() => GetGraphics(bridge.Self);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetGraphics`.

#### 2. GetGraphics

El método `GetGraphics` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetGraphics`.

#### 3. GetGraphics

El método `GetGraphics` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetGraphics`.

```csharp
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetGraphics`.

#### 4. GetGraphics

El método `GetGraphics` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGraphics`.

Resultado del comando externo: String de la forma "0x0EED" - gráfico type/body del objeto. Este no es un ID/serial único. Para un objeto desconocido, bridge devuelve graphic 0, que tiene el formato "0x0000". El comando no devuelve true/false.


## Ejemplos

### Verifique type del artículo encontrado

```vb
# Verifique type del artículo encontrado
#
# Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.
#
# String de la forma "0x0EED" - objeto gráfico type/body. Este no es un ID/serial único. Para un
# objeto desconocido, bridge devuelve graphic 0, que tiene el formato "0x0000". El comando no
# devuelve true/false.

SUB Main()
    # FindType recibe oro type y devuelve serial.
    # GetGraphic(serial) devuelve el texto "0x0EED"; las variables item y graphic tienen
    # significados diferentes.

    # FindType recibe oro type y devuelve serial.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetGraphic(item)
        UO.Print('Graphic: ' + graphic)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindType recibe oro type y devuelve serial.
- GetGraphic(serial) devuelve el texto "0x0EED"; las variables item y graphic tienen significados diferentes.

### Lee body tu personaje.

```vb
# Lee body tu personaje.
#
# Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.
#
# String de la forma "0x0EED" - objeto gráfico type/body. Este no es un ID/serial único. Para un
# objeto desconocido, bridge devuelve graphic 0, que tiene el formato "0x0000". El comando no
# devuelve true/false.

SUB Main()
    # El formulario sin argumento utiliza self.
    # body es el código de apariencia del personaje, no su serial.

    # El formulario sin argumento utiliza self.
    VAR body = UO.GetGraphic()
    UO.Print('Body graphic: ' + body)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El formulario sin argumento utiliza self.
- body es el código de apariencia del personaje, no su serial.

### Pase la lectura graphic a una nueva búsqueda

```vb
# Pase la lectura graphic a una nueva búsqueda
#
# Lee el graphic de un elemento o el body de un carácter y lo devuelve en texto hexadecimal.
#
# String de la forma "0x0EED" - objeto gráfico type/body. Este no es un ID/serial único. Para un
# objeto desconocido, bridge devuelve graphic 0, que tiene el formato "0x0000". El comando no
# devuelve true/false.

SUB Main()
    # lastobject - muestra; graphic es la cadena hex, que FindType acepta como type.
    # -1 permite cualquier color, backpack especifica el área de búsqueda. sameType vuelve a ser
    # serial.

    # lastobject - muestra; graphic es la cadena hex, que FindType acepta como type.
    VAR graphic = UO.GetGraphic('lastobject')
    VAR sameType = UO.FindType(graphic, -1, 'backpack')
    IF sameType <> '' THEN
        UO.Print('Matching serial: ' + sameType)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lastobject - muestra; graphic es la cadena hex, que FindType acepta como type.
- -1 permite cualquier color, backpack especifica el área de búsqueda. sameType vuelve a ser serial.

---

[ru](API-UO-GetGraphic) · [en](API-UO-GetGraphic-en) · [uk](API-UO-GetGraphic-uk) · [de](API-UO-GetGraphic-de) · [fr](API-UO-GetGraphic-fr) · [it](API-UO-GetGraphic-it) · [es](API-UO-GetGraphic-es) · [zh-tw](API-UO-GetGraphic-zh-tw) · [ja](API-UO-GetGraphic-ja) · [ko](API-UO-GetGraphic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
