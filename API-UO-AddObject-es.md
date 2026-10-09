# UO.AddObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Guarda un objeto serial con nombre para que los scripts lo utilicen más adelante. La forma de dos argumentos especifica el objeto inmediatamente; un argumento desencadena la selección de un objeto por el cursor.

## Sintaxis exacta

```text
UO.AddObject(name:Any, objectRawId:Any) -> Unit
UO.AddObject(name:String) -> Unit
```

## Parámetros

- `name` — Nombre no vacío por el cual el objeto estará disponible en runtime.
- `objectRawId` — serial o un nombre de objeto ya guardado. La sobrecarga de un argumento no acepta este parámetro, sino que solicita la selección de un objeto.

## Devuelve

`Unit`. Verifique el enlace guardado leyendo el objeto por nombre; la llamada no devuelve serial.

## Comportamiento

- Dados dos argumentos, runtime resuelve `objectRawId` y almacena serial en `name`. Con un argumento, el cliente solicita una selección de objeto: se selecciona el elemento o mobile, pero no la celda del mapa. Antes de seleccionar, se elimina el enlace anterior con el mismo nombre; cancelar/perder el cursor no lo restaura.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. AddObject

Guarda un objeto serial con nombre para que los scripts lo utilicen más adelante. La forma de dos argumentos especifica el objeto inmediatamente; un argumento desencadena la selección de un objeto por el cursor. Dados dos argumentos, runtime resuelve `objectRawId` y almacena serial en `name`. Con un argumento, el cliente solicita una selección de objeto: se selecciona el elemento o mobile, pero no la celda del mapa. Antes de seleccionar, se elimina el enlace anterior con el mismo nombre; cancelar/perder el cursor no lo restaura.

```csharp
public void AddObject(InjectionValue name, InjectionValue objectRawId) 
            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `AddObject`.

#### 2. AddObject

El método `AddObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Set`.

```csharp
public void AddObject(string name, int id)
            => objects.Set(name, id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `AddObject`.

#### 3. AddObject

El método `AddObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `AddObject`.

```csharp
public void AddObject(string name)
        {
            SystemMessage($"What is {name}");
            bridge.AddObject(name);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `AddObject`.

#### 4. AddObject

El método `AddObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `Objects` es leído o cambiado.

```csharp
public void AddObject(string name)
        {
            if (string.IsNullOrWhiteSpace(name) || _runtime == null)
            {
                Error("UO.AddObject: object name is empty");
                return;
            }

            _runtime.State.Objects.Remove(name);
            GameObject result = SelectObject();
            if (result is Entity entity)
            {
                _runtime.SetObject(name, (int)entity.Serial);
                ReportStatus($"Object '{name}' = 0x{entity.Serial:X8}");
            }
            else if (result != null)
                Error("UO.AddObject: select an item or mobile, not a map tile");
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AddObject`.

Resultado del comando externo: `Unit`. Verifique el enlace guardado leyendo el objeto por nombre; la llamada no devuelve serial.


## Ejemplos

### Guarde serial de un elemento conocido con un nombre conveniente.

```vb
# Guarde serial de un elemento conocido con un nombre conveniente.
#
# Guarda un objeto serial con nombre para que los scripts lo utilicen más adelante. La forma de
# dos argumentos especifica el objeto inmediatamente; un argumento desencadena la selección de
# un objeto por el cursor.
#
# `Unit`. Verifique el enlace guardado leyendo el objeto por nombre; la llamada no devuelve
# serial.

SUB Main()
    # Guarde serial de un elemento conocido con un nombre conveniente.

    # Guarde serial de un elemento conocido con un nombre conveniente.
    UO.AddObject('supplyBox', '0x40012345')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guarde serial de un elemento conocido con un nombre conveniente.

### Solicite la selección de un artículo o mobile con el cursor y asígnele el nombre target.

```vb
# Solicite la selección de un artículo o mobile con el cursor y asígnele el nombre target.
#
# Guarda un objeto serial con nombre para que los scripts lo utilicen más adelante. La forma de
# dos argumentos especifica el objeto inmediatamente; un argumento desencadena la selección de
# un objeto por el cursor.
#
# `Unit`. Verifique el enlace guardado leyendo el objeto por nombre; la llamada no devuelve
# serial.

SUB Main()
    # Solicite la selección de un artículo o mobile con el cursor y asígnele el nombre target.

    # Solicite la selección de un artículo o mobile con el cursor y asígnele el nombre target.
    UO.AddObject('target')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Solicite la selección de un artículo o mobile con el cursor y asígnele el nombre target.

### Al guardar el nombre nuevamente, se reemplaza el enlace con un nuevo serial.

```vb
# Al guardar el nombre nuevamente, se reemplaza el enlace con un nuevo serial.
#
# Guarda un objeto serial con nombre para que los scripts lo utilicen más adelante. La forma de
# dos argumentos especifica el objeto inmediatamente; un argumento desencadena la selección de
# un objeto por el cursor.
#
# `Unit`. Verifique el enlace guardado leyendo el objeto por nombre; la llamada no devuelve
# serial.

SUB Main()
    # Al guardar el nombre nuevamente, se reemplaza el enlace con un nuevo serial.

    # Al guardar el nombre nuevamente, se reemplaza el enlace con un nuevo serial.
    VAR selectedSerial = '0x40012345'
    UO.AddObject('supplyBox', selectedSerial)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Al guardar el nombre nuevamente, se reemplaza el enlace con un nuevo serial.

---

[ru](API-UO-AddObject) · [en](API-UO-AddObject-en) · [uk](API-UO-AddObject-uk) · [de](API-UO-AddObject-de) · [fr](API-UO-AddObject-fr) · [it](API-UO-AddObject-it) · [es](API-UO-AddObject-es) · [zh-tw](API-UO-AddObject-zh-tw) · [ja](API-UO-AddObject-ja) · [ko](API-UO-AddObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
