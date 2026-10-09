# UO.FillNewWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra la ventana de texto, agrega una línea y la muestra.

## Sintaxis exacta

```text
UO.FillNewWindow(S:Any) -> Unit
```

## Parámetros

- `S` — Texto de cadena; el valor se convierte a String.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Antes de TextPrint, se ejecuta TextClear; Las filas acumuladas previamente se eliminan.
- TextPrint agrega una línea y muestra el propio YokoTextWindowGump; TextOpen asegura el estado abierto. Cuando el búfer se desborda, las líneas más antiguas se eliminan. Esta es una ventana de texto separada, no el servidor gump ni el UO.GetInfo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Borra la ventana de texto, agrega una línea y la muestra. En esta etapa, se llaman `TextClear`, `TextPrint`, `TextOpen`. Antes de TextPrint, se ejecuta TextClear; Las filas acumuladas previamente se eliminan. TextPrint agrega una línea y muestra el propio YokoTextWindowGump; TextOpen asegura el estado abierto. Cuando el búfer se desborda, las líneas más antiguas se eliminan. Esta es una ventana de texto separada, no el servidor gump ni el UO.GetInfo.

```csharp
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. TextClear

El método `TextClear` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void TextClear()
        {
            _textWindow.Clear();
            if (_textWindowOpen)
                Invoke(() => YokoTextWindowGump.Show(_world, _textWindow));
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextClear`.

#### 3. TextPrint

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

#### 4. TextOpen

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

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Mostrar línea

```vb
# Mostrar línea
#
# Borra la ventana de texto, agrega una línea y la muestra.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El texto se envía a la ventana de texto del cliente.

    # El texto se envía a la ventana de texto del cliente.
    UO.FillNewWindow('Status ready')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El texto se envía a la ventana de texto del cliente.

### Texto de variable

```vb
# Texto de variable
#
# Borra la ventana de texto, agrega una línea y la muestra.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La línea se forma a partir de la corriente local HP.

    # La línea se forma a partir de la corriente local HP.
    VAR status = 'HP: '+STR(UO.GetHP())
    UO.FillNewWindow(status)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La línea se forma a partir de la corriente local HP.

### Dos líneas consecutivas

```vb
# Dos líneas consecutivas
#
# Borra la ventana de texto, agrega una línea y la muestra.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El segundo comando reemplaza el contenido: permanece second.

    # El segundo comando reemplaza el contenido: permanece second.
    UO.FillNewWindow('first')
    UO.FillNewWindow('second')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El segundo comando reemplaza el contenido: permanece second.

---

[ru](API-UO-FillNewWindow) · [en](API-UO-FillNewWindow-en) · [uk](API-UO-FillNewWindow-uk) · [de](API-UO-FillNewWindow-de) · [fr](API-UO-FillNewWindow-fr) · [it](API-UO-FillNewWindow-it) · [es](API-UO-FillNewWindow-es) · [zh-tw](API-UO-FillNewWindow-zh-tw) · [ja](API-UO-FillNewWindow-ja) · [ko](API-UO-FillNewWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
