# UO.OpenIDE

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Abre el editor gráfico Basic IDE.

## Sintaxis exacta

```text
UO.OpenIDE() -> Unit
UO.OpenIDE(filePath:Any) -> Unit
```

## Parámetros

- `filePath` — Camino opcional. En blanco/espacio en blanco: abre el editor sin seleccionar un archivo; relativo se resuelve a partir de _manager.AutoloadPath, absoluto se conserva.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.OpenIDE prepara requested path, luego Invoke llama a YokoScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.
- El editor es una ventana gráfica, no una aplicación externa Launch. Leer/mostrar el archivo depende de la existencia de la ruta y la lógica del editor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. OpenIDE

Abre el editor gráfico Basic IDE.

Bridge.OpenIDE prepara requested path, luego Invoke llama a YokoScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `OpenIDE`.

#### 2. OpenIDE

Bridge.OpenIDE prepara requested path, luego Invoke llama a YokoScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `OpenIDE`.

El editor es una ventana gráfica, no una aplicación externa Launch. Leer/mostrar el archivo depende de la existencia de la ruta y la lógica del editor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Abre el editor gráfico Basic IDE.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Abre el editor gráfico Basic IDE.

    # Abre el editor gráfico Basic IDE.
    UO.OpenIDE()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Abre el editor gráfico Basic IDE.

### Opción explícita

```vb
# Opción explícita
#
# Abre el editor gráfico Basic IDE.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.OpenIDE prepara requested path, luego llama Invoke
    # YokoScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.

    # Bridge.OpenIDE prepara requested path, luego Invoke llama a YokoScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.
    UO.OpenIDE("Example.bas")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.OpenIDE prepara requested path, luego Invoke llama a YokoScriptEditorGump.Open(_world,requested). El script del archivo no se ejecuta con el comando OpenIDE.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Abre el editor gráfico Basic IDE.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El editor es una ventana gráfica, no una aplicación externa Launch. Leer/mostrar un archivo depende de
    # existencia de ruta y lógica del editor.

    # El editor es una ventana gráfica, no una aplicación externa Launch. Leer/mostrar el archivo depende de la existencia de la ruta y la lógica del editor.
    Dim path = "C:\UO Scripts\Example.bas"
    UO.OpenIDE(path)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El editor es una ventana gráfica, no una aplicación externa Launch. Leer/mostrar el archivo depende de la existencia de la ruta y la lógica del editor.

---

[ru](API-UO-OpenIDE) · [en](API-UO-OpenIDE-en) · [uk](API-UO-OpenIDE-uk) · [de](API-UO-OpenIDE-de) · [fr](API-UO-OpenIDE-fr) · [it](API-UO-OpenIDE-it) · [es](API-UO-OpenIDE-es) · [zh-tw](API-UO-OpenIDE-zh-tw) · [ja](API-UO-OpenIDE-ja) · [ko](API-UO-OpenIDE-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
