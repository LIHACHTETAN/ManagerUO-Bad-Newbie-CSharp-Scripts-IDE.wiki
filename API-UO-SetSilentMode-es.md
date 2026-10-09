# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia la bandera local SilentMode runtime.

## Sintaxis exacta

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Parámetros

- `Value` — 0 se apaga; cualquier número entero distinto de cero incluye.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Cambia la bandera local SilentMode runtime.

Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GumpLinesResult`.

Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.


## Ejemplos

### llamada directa

```vb

Sub Main()
    # Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos
    # de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la
    # ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto
    # no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

    UO.SetSilentMode(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

### Opción explícita

```vb

Sub Main()
    # Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos
    # de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la
    # ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto
    # no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

    UO.SetSilentMode(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

### Función de ayuda completa

```vb

Sub Main()
    # Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos
    # de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la
    # ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto
    # no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda SilentMode como 0/1. GumpLinesResult lee el indicador: con 0, los resultados no vacíos de GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription también se muestran en la ventana de texto y la abren; con 1 se suprime esta visualización adicional. El array devuelto no cambia. Los demás Print, sonidos y mensajes del servidor no se suprimen.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
