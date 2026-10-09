# UO.GetMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Recoge un registro compacto de propiedades un ID.

## Sintaxis exacta

```text
UO.GetMobile(ID:Any) -> Any
```

## Parámetros

- `ID` — Serial/ID de un objeto específico: Integer, cadena decimal/hex o alias establecido self, backpack, lasttarget, lastobject o nombre AddObject. Este no es graphic/type.

## Devuelve

Array de los campos 9: [0] Integer serial, [1] Nombre String, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer dirección 0..7. Para el ID desconocido, la matriz también tiene campos 9: el ID pasado se guarda, el nombre está vacío, las propiedades numéricas no disponibles son iguales a 0. Este no es un Pascal record TMobile completo.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- Tener nueve campos no confirma la existencia del personaje; utilice Exists. El comando en sí no verifica que ID pertenezca a Mobile. Se pueden devolver el nombre/coordenadas del elemento y las propiedades de cero caracteres.
- HP/MaxHP de otro carácter dependen de la escala enviada por el servidor. Z: altura, no una capa de equipo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Recoge un registro compacto de propiedades un ID. En esta etapa, se llaman `GetName`, `GetX`, `GetY`, `GetZ`, `GetHP`, `GetMaxHP`, `GetNotoriety`, `GetDir`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. Tener nueve campos no confirma la existencia del personaje; Utilice Exists. El propio equipo no comprueba que ID pertenezca a Mobile. Se pueden devolver el nombre/coordenadas del elemento y las propiedades de cero caracteres. HP/MaxHP de otro carácter dependen de la báscula enviada por el servidor. Z: altura, no una capa de equipo.

```csharp
case "getmobile":
                {
                    int id = Arg(0);
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(id), new InjectionValue(bridge.GetName(id)), new InjectionValue(bridge.GetX(id)),
                        new InjectionValue(bridge.GetY(id)), new InjectionValue(bridge.GetZ(id)), new InjectionValue(bridge.GetHP(id)),
                        new InjectionValue(bridge.GetMaxHP(id)), new InjectionValue(bridge.GetNotoriety(id)), new InjectionValue(bridge.GetDir(id))
                    });
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetName`.

#### 3. GetX

El método `GetX` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 4. GetY

El método `GetY` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 5. GetZ

El método `GetZ` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

#### 6. GetHP

El método `GetHP` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetHP`.

#### 7. GetMaxHP

El método `GetMaxHP` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMaxHP`.

#### 8. GetNotoriety

El método `GetNotoriety` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetNotoriety`.

#### 9. GetDir

El método `GetDir` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetDir`.

Resultado del comando externo: Array de los campos 9: [0] Integer serial, [1] String nombre, [2] Integer X, [3] Integer Y, [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer dirección 0..7. Para el ID desconocido, la matriz también tiene campos 9: el ID pasado se guarda, el nombre está vacío, las propiedades numéricas no disponibles son iguales a 0. Este no es un Pascal record TMobile completo.


## Ejemplos

### Lee el nombre y la salud de tu personaje.

```vb
# Lee el nombre y la salud de tu personaje.
#
# Recoge un registro compacto de propiedades un ID.
#
# Array de los campos 9: [0] Integer serial, [1] Nombre String, [2] Integer X, [3] Integer Y,
# [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer dirección
# 0..7. Para el ID desconocido, la matriz también tiene campos 9: el ID pasado se guarda, el
# nombre está vacío, las propiedades numéricas no disponibles son iguales a 0. Este no es un
# Pascal record TMobile completo.

SUB Main()
    # ID=self. [1] es el nombre, [5]/[6] es el HP actual y máximo, no Mana.
    # La matriz ha arreglado nueve campos. Es posible dejar vacío el nombre y 0/0 antes de ingresar
    # al mundo.

    # ID=self. [1] es el nombre, [5]/[6] es el HP actual y máximo, no Mana.
    VAR mobile = UO.GetMobile('self')
    UO.Print(mobile[1] + ': ' + STR(mobile[5]) + '/' + STR(mobile[6]))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ID=self. [1] es el nombre, [5]/[6] es el HP actual y máximo, no Mana.
- La matriz ha arreglado nueve campos. Es posible dejar vacío el nombre y 0/0 antes de ingresar al mundo.

### Leer las coordenadas del personaje seleccionado.

```vb
# Leer las coordenadas del personaje seleccionado.
#
# Recoge un registro compacto de propiedades un ID.
#
# Array de los campos 9: [0] Integer serial, [1] Nombre String, [2] Integer X, [3] Integer Y,
# [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer dirección
# 0..7. Para el ID desconocido, la matriz también tiene campos 9: el ID pasado se guarda, el
# nombre está vacío, las propiedades numéricas no disponibles son iguales a 0. Este no es un
# Pascal record TMobile completo.

SUB Main()
    # lasttarget debería apuntar a un carácter. [2]/[3]/[4] - X/Y/Z del mundo.
    # Primero se comprueba la presencia del objeto. Si target es un artículo en la bolsa, las
    # coordenadas se refieren a su goma.

    # lasttarget debería apuntar a un carácter. [2]/[3]/[4] - X/Y/Z del mundo.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print(STR(mobile[2]) + ',' + STR(mobile[3]) + ',' + STR(mobile[4]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget debería apuntar a un carácter. [2]/[3]/[4] - X/Y/Z del mundo.
- Primero se comprueba la presencia del objeto. Si target es un artículo en la bolsa, las coordenadas se refieren a su goma.

### Consulta el estado del Mobile seleccionado

```vb
# Consulta el estado del Mobile seleccionado
#
# Recoge un registro compacto de propiedades un ID.
#
# Array de los campos 9: [0] Integer serial, [1] Nombre String, [2] Integer X, [3] Integer Y,
# [4] Integer Z, [5] Integer HP, [6] Integer MaxHP, [7] Integer notoriety, [8] Integer dirección
# 0..7. Para el ID desconocido, la matriz también tiene campos 9: el ID pasado se guarda, el
# nombre está vacío, las propiedades numéricas no disponibles son iguales a 0. Este no es un
# Pascal record TMobile completo.

SUB Main()
    # [7] es el valor de notoriety, [8] es la dirección de 0..7. Ningún campo es type.
    # El comando lee datos conocidos, no dirige al personaje ni cambia el modo de combate.

    # [7] es el valor de notoriety, [8] es la dirección de 0..7. Ningún campo es type.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR mobile = UO.GetMobile(target)
        UO.Print('Notoriety: ' + STR(mobile[7]))
        UO.Print('Direction: ' + STR(mobile[8]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- [7] es el valor de notoriety, [8] es la dirección de 0..7. Ningún campo es type.
- El comando lee datos conocidos, no dirige al personaje ni cambia el modo de combate.

---

[ru](API-UO-GetMobile) · [en](API-UO-GetMobile-en) · [uk](API-UO-GetMobile-uk) · [de](API-UO-GetMobile-de) · [fr](API-UO-GetMobile-fr) · [it](API-UO-GetMobile-it) · [es](API-UO-GetMobile-es) · [zh-tw](API-UO-GetMobile-zh-tw) · [ja](API-UO-GetMobile-ja) · [ko](API-UO-GetMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
