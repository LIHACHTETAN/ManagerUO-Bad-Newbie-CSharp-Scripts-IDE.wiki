# UO.Dump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.

## Sintaxis exacta

```text
UO.Dump() -> Unit
UO.Dump(object:Any) -> Unit
```

## Parámetros

- `object` — Opcional serial/enlace. Sin argumento, se utiliza bridge.LastTarget.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- El mensaje contiene serial como 0xXXXXXXXX, nombre, graphic/type, hue y X/Y/Z. Los campos se leen del modelo local; un objeto faltante da un nombre vacío y campos nulos. El comando no solicita server properties nuevos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Imprime una instantánea de diagnóstico de un objeto conocido por el cliente. En esta etapa, se llaman `GetName`, `GetGraphics`, `GetColor`, `GetX`, `GetY`, `GetZ`. El mensaje contiene serial como 0xXXXXXXXX, nombre, graphic/type, hue y X/Y/Z. Los campos se leen del modelo local; un objeto faltante da un nombre vacío y campos nulos. El comando no solicita server properties nuevo.

```csharp
case "dump":
                {
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage($"0x{id:X8} {bridge.GetName(id)} type=0x{bridge.GetGraphics(id):X4} hue=0x{bridge.GetColor(id):X4} xyz={bridge.GetX(id)},{bridge.GetY(id)},{bridge.GetZ(id)}");
                    break;
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. GetName

El método `GetName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetName`.

#### 3. GetGraphics

El método `GetGraphics` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGraphics(int id) => WithEntity(id, e => e.Graphic);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGraphics`.

#### 4. GetColor

El método `GetColor` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetColor(int id) => WithEntity(id, e => e.Hue);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetColor`.

#### 5. GetX

El método `GetX` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 6. GetY

El método `GetY` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 7. GetZ

El método `GetZ` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Instantánea del último objetivo.

```vb
# Instantánea del último objetivo.
#
# Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Un argumento faltante significa LastTarget.

    # Un argumento faltante significa LastTarget.
    UO.Dump()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un argumento faltante significa LastTarget.

### autodisparo

```vb
# autodisparo
#
# Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Todos los campos son específicos de tu propio personaje.

    # Todos los campos son específicos de tu propio personaje.
    UO.Dump('self')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Todos los campos son específicos de tu propio personaje.

### Instantánea del objeto verificado.

```vb
# Instantánea del objeto verificado.
#
# Imprime una instantánea de diagnóstico de un objeto conocido por el cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La verificación Exists separa un modelo faltante de un objeto con cero campos.

    # La verificación Exists separa un modelo faltante de un objeto con cero campos.
    VAR id = UO.LastTarget()
    IF UO.Exists(id) THEN
        UO.Dump(id)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La verificación Exists separa un modelo faltante de un objeto con cero campos.

---

[ru](API-UO-Dump) · [en](API-UO-Dump-en) · [uk](API-UO-Dump-uk) · [de](API-UO-Dump-de) · [fr](API-UO-Dump-fr) · [it](API-UO-Dump-it) · [es](API-UO-Dump-es) · [zh-tw](API-UO-Dump-zh-tw) · [ja](API-UO-Dump-ja) · [ko](API-UO-Dump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
