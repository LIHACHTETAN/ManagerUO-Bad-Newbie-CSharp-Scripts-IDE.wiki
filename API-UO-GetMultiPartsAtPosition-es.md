# UO.GetMultiPartsAtPosition

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee los componentes de las casas en la celda mundial especificada.

## Sintaxis exacta

```text
UO.GetMultiPartsAtPosition(X:Any, Y:Any) -> Any
```

## Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no el desplazamiento dentro de la casa.
- `Y` — Coordenada mundial Y de la celda. Se devuelven los componentes de todas las casas cargadas en esta celda, en todas las alturas Z.

## Devuelve

Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6] multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial - serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos individuales aquí no tienen su propio serial.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- Se devuelven los componentes conocidos, no eliminados, HouseManager. Las tarjetas estáticas independientes y land no se incluyen en esta lista. Las filas son una instantánea; No se promete un orden fijo ni una clasificación por Z.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee los componentes de las casas en la celda mundial especificada. En esta etapa se llama `GetMultiPartsAtPosition`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. Se devuelven los componentes HouseManager conocidos y no eliminados. Las tarjetas estáticas independientes y land no se incluyen en esta lista. Las filas son una instantánea; No se promete orden fijo ni clasificación por Z.

```csharp
case "getmultipartsatposition":
                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())
                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetMultiPartsAtPosition

El método `GetMultiPartsAtPosition` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[][] GetMultiPartsAtPosition(int x, int y) => Invoke(() =>
            _world.HouseManager.Houses
                .SelectMany(house => house.GetMultiAt(x, y)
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
                        unchecked((int)house.Serial)
                    }))
                .ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMultiPartsAtPosition`.

Resultado del comando externo: Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue, [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6] multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial - serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos individuales aquí no tienen su propio serial.


## Ejemplos

### Contar componentes

```vb
# Contar componentes
#
# Lee los componentes de las casas en la celda mundial especificada.
#
# Array<Array<Integer>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue,
# [2] world X, [3] world Y, [4] world Z, [5] multiOffsetX - desplazamiento de X desde multi, [6]
# multiOffsetY - desplazamiento de Y, [7] multiOffsetZ - desplazamiento de Z, [8] multiSerial -
# serial en casa. Sin componentes: Array vacío. Graphic no es ID; Los componentes estáticos
# individuales aquí no tienen su propio serial.

SUB Main()
    # X/Y: la posición actual del personaje.
    # La longitud es el número de componentes, no su altura ni el número de casas.

    # X/Y: la posición actual del personaje.
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
    UO.Print(STR(GetArrayLength(parts)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- X/Y: la posición actual del personaje.
- La longitud es el número de componentes, no su altura ni el número de casas.

### Lea graphic y la posición del primer componente.

```vb
# Lea graphic y la posición del primer componente.
#
# Lee los componentes de las casas en la celda mundial especificada.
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
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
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
# Lee los componentes de las casas en la celda mundial especificada.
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
    VAR parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY())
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

[ru](API-UO-GetMultiPartsAtPosition) · [en](API-UO-GetMultiPartsAtPosition-en) · [uk](API-UO-GetMultiPartsAtPosition-uk) · [de](API-UO-GetMultiPartsAtPosition-de) · [fr](API-UO-GetMultiPartsAtPosition-fr) · [it](API-UO-GetMultiPartsAtPosition-it) · [es](API-UO-GetMultiPartsAtPosition-es) · [zh-tw](API-UO-GetMultiPartsAtPosition-zh-tw) · [ja](API-UO-GetMultiPartsAtPosition-ja) · [ko](API-UO-GetMultiPartsAtPosition-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
