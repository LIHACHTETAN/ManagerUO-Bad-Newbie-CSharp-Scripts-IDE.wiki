# UO.GetGumpInfo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee una instantánea coherente de un gump del servidor y sus controles.

## Sintaxis exacta

```text
UO.GetGumpInfo(GumpIndex:Any) -> Array
```

## Parámetros

- `GumpIndex` — Integer obligatorio: índice desde 0 hasta GetGumpsCount()-1, no serial ni GumpID. Un índice negativo o fuera de la lista es inválido. Abrir, cerrar o reordenar ventanas puede cambiar el índice.

## Devuelve

Array de cinco campos: [0] Integer serial; [1] Integer GumpID; [2] Array<String> de textos no vacíos; [3] Array<String> de descripciones de botones normales; [4] Array<String> de todos los controles activos, incluidos los anidados. Un gump inválido, cerrado o ignorado devuelve []. Los ID con el bit alto aparecen como Integer negativos; Hex muestra sus bits.

## Comportamiento

- Todo se copia en una petición al hilo del juego. Los cambios o cierres posteriores no modifican los arrays guardados. Solo incluye gumps activos del servidor; las ventanas locales de mochila, mapa y ajustes quedan fuera.
- Este array BASIC no es el registro Pascal TGumpInfo ni el paquete original de diseño. Las descripciones incluyen tipo, page, ID, X/Y y dimensiones; los botones añaden ButtonID, action, toPage y gráficos; los selectores añaden checked e inactive/active. El texto puede contener espacios y =. Los botones de opción están en [4], no en [3].
- AddGumpIgnoreByID/BySerial suprimen esta lectura en el script actual; ClearGumpsIgnore elimina el filtro. GetGumpsCount no cambia. Un gump existente puede tener arrays de texto vacíos. La longitud de un array se obtiene con GetArrayLength, no Len.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve una instantánea coherente de los identificadores y elementos de un único servidor gump. En esta etapa, se llaman `GetGumpId`, `GetGumpSerial`, `GetGumpTextLines`, `GetGumpButtonsDescription`, `GetGumpFullLines`. El estado de `IgnoredGumpIds`, `IgnoredGumpSerials` es leído o modificado. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista. La instantánea completa se copia en una solicitud de hilo del juego. Cambiar/cerrar la ventana después de regresar no cambia la matriz guardada. Este es el formato de proyecto BASIC API, no Pascal TGumpInfo: los campos con nombre Pascal no son compatibles. Los elementos están representados por cadenas que describen los controles actuales y no por el paquete de marcado original. La descripción del control indica el tipo, página, ID, X/Y, dimensiones. Los botones también incluyen ButtonID, action, toPage y graphic; interruptores - ID, checked, inactive/active. Los textos pueden contener espacios y =; La cadena no se puede analizar incondicionalmente por espacios. AddGumpIgnoreByID/AddGumpIgnoreBySerial oculta sólo el resultado de esta lectura en el script actual; El ClearGumpsIgnore elimina estos filtros. GetGumpsCount no disminuye.

```csharp
case "getgumpinfo":
                {
                    int index = Arg(0);
                    GumpSnapshot snapshot;
                    if (bridge is IApiGumpAccess reader)
                        snapshot = reader.ReadGump(index);
                    else
                    {
                        int id = bridge.GetGumpId(index);
                        snapshot = id == 0 ? null : new GumpSnapshot(bridge.GetGumpSerial(index), id,
                            bridge.GetGumpTextLines(index), bridge.GetGumpButtonsDescription(index), bridge.GetGumpFullLines(index));
                    }
                    if (snapshot == null || state.IgnoredGumpIds.Contains(snapshot.Id)
                        || state.IgnoredGumpSerials.Contains(snapshot.Serial))
                        return new InjectionValue(Array.Empty<InjectionValue>());
                    return new InjectionValue(new[]
                    {
                        new InjectionValue(snapshot.Serial), new InjectionValue(snapshot.Id), StringArray(snapshot.Text),
                        StringArray(snapshot.Buttons), StringArray(snapshot.Controls)
                    });
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 3. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 4. GetGumpId

El método `GetGumpId` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGumpId(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.ServerSerial ?? 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpId`.

#### 5. GetGumpSerial

El método `GetGumpSerial` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetGumpSerial(int index) => Invoke(() => (int)(ServerGumpsUnsafe().ElementAtOrDefault(index)?.LocalSerial ?? 0));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpSerial`.

#### 6. GetGumpTextLines

El método `GetGumpTextLines` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetGumpTextLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(GetControlText).Where(text => !string.IsNullOrWhiteSpace(text)).ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpTextLines`.

#### 7. GetGumpButtonsDescription

El método `GetGumpButtonsDescription` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetGumpButtonsDescription(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump)
                .Where(IsButtonControl).Select(DescribeControl).ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpButtonsDescription`.

#### 8. GetGumpFullLines

El método `GetGumpFullLines` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetGumpFullLines(int index) => Invoke(() =>
        {
            Gump gump = ServerGumpsUnsafe().ElementAtOrDefault(index);
            return gump == null ? Array.Empty<string>() : Descendants(gump).Select(DescribeControl).ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetGumpFullLines`.

Resultado del comando externo: Array - exactamente cinco elementos: [0] Integer serial; [1] Integer GumpID; [2] Array<String> textos no vacíos; [3] Array<String> descripciones de botones normales; [4] Array<String> descripciones de todos los elementos vivos, incluidos los anidados. Un gump no válido/cerrado o ignorado por este script produce una matriz vacía []. ID con el bit más significativo está representado por Integer negativo. Una matriz de texto vacía en sí misma no significa que no haya ventana.


## Ejemplos

### Leer ambos ID

```vb
# Leer ambos ID
#
# Lee una instantánea coherente de un gump del servidor y sus controles.
#
# Array de cinco campos: [0] Integer serial; [1] Integer GumpID; [2] Array<String> de textos no
# vacíos; [3] Array<String> de descripciones de botones normales; [4] Array<String> de todos los
# controles activos, incluidos los anidados. Un gump inválido, cerrado o ignorado devuelve [].
# Los ID con el bit alto aparecen como Integer negativos; Hex muestra sus bits.

SUB Main()
    # 0 selecciona el primer gump del servidor. Comprobar GetArrayLength(info)=5 antes de acceder a
    # los campos. info[0] es serial e info[1] es GumpID de la misma instantánea.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        UO.Print('Serial=' + Hex(info[0]))
        UO.Print('GumpID=' + Hex(info[1]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0 selecciona el primer gump del servidor. Comprobar GetArrayLength(info)=5 antes de acceder a los campos. info[0] es serial e info[1] es GumpID de la misma instantánea.

### Enumerar los ButtonID reales

```vb
# Enumerar los ButtonID reales
#
# Lee una instantánea coherente de un gump del servidor y sus controles.
#
# Array de cinco campos: [0] Integer serial; [1] Integer GumpID; [2] Array<String> de textos no
# vacíos; [3] Array<String> de descripciones de botones normales; [4] Array<String> de todos los
# controles activos, incluidos los anidados. Un gump inválido, cerrado o ignorado devuelve [].
# Los ID con el bit alto aparecen como Integer negativos; Hex muestra sus bits.

SUB Main()
    # info[3] contiene descripciones de botones. i es el índice de una línea; el campo ButtonID de
    # la descripción es el ID para responder. Los botones de opción pertenecen a la lista completa.

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR buttons = info[3]
        VAR i = 0
        WHILE i < GetArrayLength(buttons)
            UO.Print(buttons[i])
            i = i + 1
        WEND
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- info[3] contiene descripciones de botones. i es el índice de una línea; el campo ButtonID de la descripción es el ID para responder. Los botones de opción pertenecen a la lista completa.

### Guardar el texto antes de cerrar

```vb
# Guardar el texto antes de cerrar
#
# Lee una instantánea coherente de un gump del servidor y sus controles.
#
# Array de cinco campos: [0] Integer serial; [1] Integer GumpID; [2] Array<String> de textos no
# vacíos; [3] Array<String> de descripciones de botones normales; [4] Array<String> de todos los
# controles activos, incluidos los anidados. Un gump inválido, cerrado o ignorado devuelve [].
# Los ID con el bit alto aparecen como Integer negativos; Hex muestra sus bits.

SUB Main()
    # info[2] es una copia del texto. CloseSimpleGump(0) cierra localmente solo sin NoClose y no
    # devuelve un valor. Los textos guardados permanecen; comprobar la longitud antes de texts[0].

    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        UO.CloseSimpleGump(0)
        IF GetArrayLength(texts) > 0 THEN
            UO.Print(texts[0])
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- info[2] es una copia del texto. CloseSimpleGump(0) cierra localmente solo sin NoClose y no devuelve un valor. Los textos guardados permanecen; comprobar la longitud antes de texts[0].

---

[ru](API-UO-GetGumpInfo) · [en](API-UO-GetGumpInfo-en) · [uk](API-UO-GetGumpInfo-uk) · [de](API-UO-GetGumpInfo-de) · [fr](API-UO-GetGumpInfo-fr) · [it](API-UO-GetGumpInfo-it) · [es](API-UO-GetGumpInfo-es) · [zh-tw](API-UO-GetGumpInfo-zh-tw) · [ja](API-UO-GetGumpInfo-ja) · [ko](API-UO-GetGumpInfo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
