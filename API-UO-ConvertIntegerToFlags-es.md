# UO.ConvertIntegerToFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Analiza la máscara numérica tile flags en una matriz de nombres de enumeración TileFlag.

## Sintaxis exacta

```text
UO.ConvertIntegerToFlags(Group:Any, Value:Any) -> Any
```

## Parámetros

- `Group` — Integer: Sólo 1 o 2 permiten la conversión; cualquier otro valor da como resultado una matriz vacía.
- `Value` — Una máscara que Arg convierte a 32-bit con signo Integer, luego bridge conduce a ulong. Para indicadores de bits 64 altos, este formulario no conserva la máscara completa.

## Devuelve

Cadenas Array con nombres de TileFlag distintos de cero, cuyos bits están completamente presentes en la máscara. La máscara 0 proporciona una matriz vacía.

## Comportamiento

- Group 1 y 2 usan el mismo Enum.GetValues<TileFlag>, no directorios diferentes. Esta es una transformación de máscara local; No se solicitan datos de tiledata.
- El registro API utiliza Any, pero el despachador Arg(1) transmite int. Negativo int sign-extends cuando se reduce a ulong. GetTileFlags también devuelve solo los bits bajos de 32 como signed Integer: este par compatible no proporciona el contrato de bits 64 completo de tiledata.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Analiza la máscara numérica tile flags en una matriz de nombres de enumeración TileFlag. En esta etapa se llama `ConvertTileFlags`. Group 1 y 2 usan el mismo Enum.GetValues<TileFlag>, no directorios diferentes. Esta es una transformación de máscara local; No se solicitan datos de tiledata. El registro API utiliza Any, pero el despachador Arg(1) transmite int. Negativo int sign-extends cuando se reduce a ulong. GetTileFlags también devuelve solo los bits bajos de 32 como signed Integer: Este par compatible no proporciona el contrato de bits 64 completo de tiledata.

```csharp
case "convertintegertoflags":
                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))
                        .Select(flag => new InjectionValue(flag)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ConvertTileFlags

El método `ConvertTileFlags` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] ConvertTileFlags(int group, long value) => Invoke(() =>
        {
            if (group != 1 && group != 2) return Array.Empty<string>();
            ulong flags = unchecked((ulong)value);
            return Enum.GetValues<TileFlag>()
                .Where(flag => flag != 0 && (flags & (ulong)flag) == (ulong)flag)
                .Select(flag => flag.ToString())
                .ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ConvertTileFlags`.

Resultado del comando externo: líneas Array con nombres de TileFlag distintos de cero, cuyos bits están completamente presentes en la máscara. La máscara 0 proporciona una matriz vacía.


## Ejemplos

### máscara nula

```vb
# máscara nula
#
# Analiza la máscara numérica tile flags en una matriz de nombres de enumeración TileFlag.
#
# Cadenas Array con nombres de TileFlag distintos de cero, cuyos bits están completamente
# presentes en la máscara. La máscara 0 proporciona una matriz vacía.

SUB Main()
    # No hay ningún flag distinto de cero presente en la máscara 0.

    # No hay ningún flag distinto de cero presente en la máscara 0.
    VAR flags = UO.ConvertIntegerToFlags(1,0)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay ningún flag distinto de cero presente en la máscara 0.

### Máscara de bits bajos

```vb
# Máscara de bits bajos
#
# Analiza la máscara numérica tile flags en una matriz de nombres de enumeración TileFlag.
#
# Cadenas Array con nombres de TileFlag distintos de cero, cuyos bits están completamente
# presentes en la máscara. La máscara 0 proporciona una matriz vacía.

SUB Main()
    # La matriz contiene los nombres reales TileFlag de la máscara seleccionada.

    # La matriz contiene los nombres reales TileFlag de la máscara seleccionada.
    VAR flags = UO.ConvertIntegerToFlags(2,1)
    FOR i = 0 TO GetArrayLength(flags)-1
        UO.Print(flags[i])
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La matriz contiene los nombres reales TileFlag de la máscara seleccionada.

### grupo equivocado

```vb
# grupo equivocado
#
# Analiza la máscara numérica tile flags en una matriz de nombres de enumeración TileFlag.
#
# Cadenas Array con nombres de TileFlag distintos de cero, cuyos bits están completamente
# presentes en la máscara. La máscara 0 proporciona una matriz vacía.

SUB Main()
    # Este comando no acepta el grupo 0 y devuelve una matriz vacía.

    # Este comando no acepta el grupo 0 y devuelve una matriz vacía.
    VAR flags = UO.ConvertIntegerToFlags(0,1)
    UO.Print(STR(GetArrayLength(flags)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Este comando no acepta el grupo 0 y devuelve una matriz vacía.

---

[ru](API-UO-ConvertIntegerToFlags) · [en](API-UO-ConvertIntegerToFlags-en) · [uk](API-UO-ConvertIntegerToFlags-uk) · [de](API-UO-ConvertIntegerToFlags-de) · [fr](API-UO-ConvertIntegerToFlags-fr) · [it](API-UO-ConvertIntegerToFlags-it) · [es](API-UO-ConvertIntegerToFlags-es) · [zh-tw](API-UO-ConvertIntegerToFlags-zh-tw) · [ja](API-UO-ConvertIntegerToFlags-ja) · [ko](API-UO-ConvertIntegerToFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
