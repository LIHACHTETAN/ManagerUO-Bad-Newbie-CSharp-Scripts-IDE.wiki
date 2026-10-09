# UO.GetGumpButtonsDescription

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve descripciones de los botones regulares de gump del servidor.

## Sintaxis exacta

```text
UO.GetGumpButtonsDescription(GumpIndex:Any) -> Array
```

## Parámetros

- `GumpIndex` — Obligatorio Integer es el índice del servidor activo, desde 0 hasta GetGumpsCount()-1. Esto no es GumpID/serial. Los números negativos y los índices fuera de la lista no son válidos. Abrir, cerrar y reordenar ventanas puede cambiar el índice; Verifique GetGumpID/GetGumpSerial antes de continuar.

## Devuelve

Array<String>: descripciones de botones normales. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con 0; no es control ID.

## Comportamiento

- Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista.
- Cada línea contiene ButtonID, action, toPage y gráficos. Los botones de radio no son botones de respuesta normales.
- Cuando SilentMode=0 el resultado no vacío también se agrega a la ventana de texto y la abre. SetSilentMode(1) deja solo devolver una matriz.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Devuelve descripciones de los botones regulares de gump del servidor. En esta etapa se llama `GetGumpButtonsDescription`. Funciona con gumps de servidor activos. La mochila, el mapa, la configuración y otras ventanas locales no están incluidas en esta lista. Una llamada lee datos en el hilo del juego; diferentes llamadas pueden ver diferentes estados de la lista. Cada línea contiene ButtonID, action, toPage y gráficos. Los botones de radio no son botones de respuesta normales. Cuando SilentMode=0 el resultado no vacío también se agrega a la ventana de texto y la abre. SetSilentMode(1) deja solo devolver una matriz.

```csharp
case "getgumpbuttonsdescription": return GumpLinesResult(bridge.GetGumpButtonsDescription(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

El método `GumpLinesResult` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `TextPrint`, `TextOpen`. El estado de `SilentMode` es leído o cambiado.

```csharp
private InjectionValue GumpLinesResult(string[] lines)
        {
            if (lines == null)
                lines = Array.Empty<string>();

            if (state.SilentMode == 0 && lines.Length > 0)
            {
                foreach (string line in lines)
                    bridge.TextPrint(line ?? string.Empty);
                bridge.TextOpen();
            }

            return StringArray(lines);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GumpLinesResult`.

#### 3. GetGumpButtonsDescription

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

#### 4. TextPrint

El método `TextPrint` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void TextPrint(string text)
        {
            if (_textWindow.Count >= MaxTextWindowLines)
                _textWindow.RemoveRange(0,
                    _textWindow.Count - MaxTextWindowLines + 1);
            _textWindow.Add(text ?? string.Empty);
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus($"UO.TextPrint: {_textWindow.Count} line(s) visible");
            });
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextPrint`.

#### 5. TextOpen

El método `TextOpen` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void TextOpen()
        {
            _textWindowOpen = true;
            Invoke(() =>
            {
                YokoTextWindowGump.Show(_world, _textWindow);
                ReportStatus("UO.TextOpen: text window is visible");
            });
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextOpen`.

Resultado del comando externo: Array<String> - descripciones de botones normales. [] - índice no válido o elementos no coincidentes. El índice de fila comienza con 0; no es control ID.


## Ejemplos

### Leer primera línea

```vb
# Leer primera línea
#
# Devuelve descripciones de los botones regulares de gump del servidor.
#
# Array<String>: descripciones de botones normales. [] - índice no válido o elementos no
# coincidentes. El índice de fila comienza con 0; no es control ID.

SUB Main()
    # 0: índice de ventana. GetArrayLength comprueba la presencia de la cadena antes de llamar a
    # lines[0].

    # 0: índice de ventana. GetArrayLength comprueba la presencia de la cadena antes de llamar a lines[0].
    VAR lines = UO.GetGumpButtonsDescription(0)
    IF GetArrayLength(lines) > 0 THEN
        UO.Print(lines[0])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0: índice de ventana. GetArrayLength comprueba la presencia de la cadena antes de llamar a lines[0].

### Recorre todas las líneas sin ventana automática.

```vb
# Recorre todas las líneas sin ventana automática.
#
# Devuelve descripciones de los botones regulares de gump del servidor.
#
# Array<String>: descripciones de botones normales. [] - índice no válido o elementos no
# coincidentes. El índice de fila comienza con 0; no es control ID.

SUB Main()
    # SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo
    # todavía genera cadenas.
    # i — índice de matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

    # SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera cadenas.
    UO.SetSilentMode(1)
    VAR lines = UO.GetGumpButtonsDescription(0)
    VAR i = 0
    WHILE i < GetArrayLength(lines)
        UO.Print(lines[i])
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- SetSilentMode(1) desactiva la ventana de texto adicional. El Print explícito en el ejemplo todavía genera cadenas.
- i — índice de matriz; Tome ID del botón/interruptor deseado de la descripción correspondiente.

### Lea los mismos datos en una instantánea

```vb
# Lea los mismos datos en una instantánea
#
# Devuelve descripciones de los botones regulares de gump del servidor.
#
# Array<String>: descripciones de botones normales. [] - índice no válido o elementos no
# coincidentes. El índice de fila comienza con 0; no es control ID.

SUB Main()
    # GetGumpInfo devuelve el ID coincidente y tres matrices. El campo [4] contiene descripciones
    # completas; [2] - textos, [3] - botones.

    # GetGumpInfo devuelve el ID coincidente y tres matrices. El campo [4] contiene descripciones completas; [2] - textos, [3] - botones.
    VAR info = UO.GetGumpInfo(0)
    IF GetArrayLength(info) = 5 THEN
        VAR texts = info[2]
        VAR buttons = info[3]
        VAR controls = info[4]
        UO.Print(STR(GetArrayLength(controls)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetGumpInfo devuelve el ID coincidente y tres matrices. El campo [4] contiene descripciones completas; [2] - textos, [3] - botones.

---

[ru](API-UO-GetGumpButtonsDescription) · [en](API-UO-GetGumpButtonsDescription-en) · [uk](API-UO-GetGumpButtonsDescription-uk) · [de](API-UO-GetGumpButtonsDescription-de) · [fr](API-UO-GetGumpButtonsDescription-fr) · [it](API-UO-GetGumpButtonsDescription-it) · [es](API-UO-GetGumpButtonsDescription-es) · [zh-tw](API-UO-GetGumpButtonsDescription-zh-tw) · [ja](API-UO-GetGumpButtonsDescription-ja) · [ko](API-UO-GetGumpButtonsDescription-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
