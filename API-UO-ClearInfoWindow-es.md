# UO.ClearInfoWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra las líneas de la ventana de texto del cliente.

## Sintaxis exacta

```text
UO.ClearInfoWindow() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- TextClear borra el búfer; si la ventana estaba abierta, la actualiza con contenido vacío. La ventana no necesariamente se cierra.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Borra las líneas de la ventana de texto del cliente. En esta etapa se llama `TextClear`. TextClear borra el búfer; si la ventana estaba abierta, la actualiza con contenido vacío. La ventana no necesariamente se cierra.

```csharp
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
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

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Borra las líneas de la ventana de texto del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borra las líneas de la ventana de texto del cliente.

    # Borra las líneas de la ventana de texto del cliente.
    UO.ClearInfoWindow()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borra las líneas de la ventana de texto del cliente.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Borra las líneas de la ventana de texto del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borre una línea de ventana de texto agregada anteriormente.

    # Borre una línea de ventana de texto agregada anteriormente.
    UO.FillInfoWindow('status')
    UO.ClearInfoWindow()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borre una línea de ventana de texto agregada anteriormente.

### Relimpieza

```vb
# Relimpieza
#
# Borra las líneas de la ventana de texto del cliente.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearInfoWindow()
    UO.ClearInfoWindow()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearInfoWindow) · [en](API-UO-ClearInfoWindow-en) · [uk](API-UO-ClearInfoWindow-uk) · [de](API-UO-ClearInfoWindow-de) · [fr](API-UO-ClearInfoWindow-fr) · [it](API-UO-ClearInfoWindow-it) · [es](API-UO-ClearInfoWindow-es) · [zh-tw](API-UO-ClearInfoWindow-zh-tw) · [ja](API-UO-ClearInfoWindow-ja) · [ko](API-UO-ClearInfoWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
