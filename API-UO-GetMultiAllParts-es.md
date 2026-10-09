# UO.GetMultiAllParts

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee registros de un componente de una casa.

## Sintaxis exacta

```text
UO.GetMultiAllParts(MultiID:Any) -> Any
```

## Parámetros

- `MultiID` — Serial/ID de un objeto específico: Integer, cadena decimal/hex o alias establecido self, backpack, lasttarget, lastobject o nombre AddObject. Este no es graphic/type. Debe haber ID cargado en casa en HouseManager.

## Devuelve

Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6] multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial - serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos individuales aquí no tienen su propio serial.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- Se devuelven los componentes conocidos, no eliminados, HouseManager. Las tarjetas estáticas independientes y land no se incluyen en esta lista. Las filas son una instantánea; No se promete un orden fijo ni una clasificación por Z.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee registros de un componente de una casa. En esta etapa se llama `GetMultiAllParts`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. Se devuelven los componentes HouseManager conocidos y no eliminados. Las tarjetas estáticas independientes y land no se incluyen en esta lista. Las filas son una instantánea; No se promete orden fijo ni clasificación por Z.

```csharp
case "getmultiallparts":
                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetMultiAllParts

El método `GetMultiAllParts` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[][] GetMultiAllParts(int multiId) => Invoke(() =>
        {
            if (!_world.HouseManager.TryGetHouse(unchecked((uint)multiId), out House house))
                return Array.Empty<int[]>();

            return house.Components
                .Where(component => component != null && !component.IsDestroyed)
                .Select(component => new[]
                {
                    (int)component.Graphic,
                    (int)component.Hue,
                    (int)component.X,
                    (int)component.Y,
                    (int)component.Z,
                    component.MultiOffsetX,
                    component.MultiOffsetY,
                    component.MultiOffsetZ,
                    multiId
                })
                .ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMultiAllParts`.

Resultado del comando externo: Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6] multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial - serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos individuales aquí no tienen su propio serial.


## Ejemplos

### Contar componentes

```vb
# Contar componentes
#
# Lee registros de un componente de una casa.
#
# Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue,
# [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6]
# multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial -
# serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos
# individuales aquí no tienen su propio serial.

SUB Main()
    # Primero, se selecciona una casa cargada.
    # La longitud es el número de componentes, no su altura ni el número de casas.

    # Primero, se selecciona una casa cargada.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero, se selecciona una casa cargada.
- La longitud es el número de componentes, no su altura ni el número de casas.

### Lea graphic y la posición del primer componente.

```vb
# Lea graphic y la posición del primer componente.
#
# Lee registros de un componente de una casa.
#
# Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue,
# [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6]
# multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial -
# serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos
# individuales aquí no tienen su propio serial.

SUB Main()
    # parts[0] es la primera fila de la matriz. Su [0] - type, [2]/[3]/[4] - mundo X/Y/Z.
    # Los índices [5]/[6]/[7] contienen desplazamientos relativos.

    # parts[0] es la primera fila de la matriz. Su [0] - type, [2]/[3]/[4] - mundo X/Y/Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    IF GetArrayLength(parts) > 0 THEN
        VAR part = parts[0]
        UO.Print('Type: 0x' + Hex(part[0]))
        UO.Print(STR(part[2]) + ',' + STR(part[3]) + ',' + STR(part[4]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- parts[0] es la primera fila de la matriz. Su [0] - type, [2]/[3]/[4] - mundo X/Y/Z.
- Los índices [5]/[6]/[7] contienen desplazamientos relativos.

### Omitir componentes y deducir propietarios

```vb
# Omitir componentes y deducir propietarios
#
# Lee registros de un componente de una casa.
#
# Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue,
# [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6]
# multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial -
# serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos
# individuales aquí no tienen su propio serial.

SUB Main()
    # [8] - serial en casa, [7] - componentes desplazados Z.
    # No pase part[0] a un comando que espera serial en casa: este es graphic de un componente
    # separado.

    # [8] - serial en casa, [7] - componentes desplazados Z.
    VAR houses = UO.GetMultis()
    IF GetArrayLength(houses) = 0 THEN
        RETURN
    END IF
    VAR parts = UO.GetMultiAllParts(houses[0])
    VAR i = 0
    WHILE i < GetArrayLength(parts)
        VAR part = parts[i]
        UO.Print('Multi: 0x' + Hex(part[8]) + ', offset Z: ' + STR(part[7]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- [8] - serial en casa, [7] - componentes desplazados Z.
- No pase part[0] a un comando que espera serial en casa: este es graphic de un componente separado.

---

[ru](API-UO-GetMultiAllParts) · [en](API-UO-GetMultiAllParts-en) · [uk](API-UO-GetMultiAllParts-uk) · [de](API-UO-GetMultiAllParts-de) · [fr](API-UO-GetMultiAllParts-fr) · [it](API-UO-GetMultiAllParts-it) · [es](API-UO-GetMultiAllParts-es) · [zh-tw](API-UO-GetMultiAllParts-zh-tw) · [ja](API-UO-GetMultiAllParts-ja) · [ko](API-UO-GetMultiAllParts-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
