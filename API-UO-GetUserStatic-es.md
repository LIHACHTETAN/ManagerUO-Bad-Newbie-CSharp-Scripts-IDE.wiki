# UO.GetUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee un registro static de usuario guardado.

## Sintaxis exacta

```text
UO.GetUserStatic(id:Any) -> String
```

## Parámetros

- `id` — Integer ID, recibido AddUserStatic; ni el graphic/type ni el serial del mundo.

## Devuelve

String: registro serializado guardado; desconocido ID da una cadena vacía.

## Comportamiento

- state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetUserStatic

Lee un registro static de usuario guardado.

String: registro serializado guardado; desconocido ID da una cadena vacía.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetUserStatic`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee un registro static de usuario guardado.
#
# String: registro serializado guardado; desconocido ID da una cadena vacía.

Sub Main()
    # Lee un registro static de usuario guardado.

    # Lee un registro static de usuario guardado.
    UO.Print(UO.GetUserStatic(1))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee un registro static de usuario guardado.

### Opción explícita

```vb
# Opción explícita
#
# Lee un registro static de usuario guardado.
#
# String: registro serializado guardado; desconocido ID da una cadena vacía.

Sub Main()
    # state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica -
    # "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.

    # state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee un registro static de usuario guardado.
#
# String: registro serializado guardado; desconocido ID da una cadena vacía.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.GetUserStatic(records[0][0]))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-GetUserStatic) · [en](API-UO-GetUserStatic-en) · [uk](API-UO-GetUserStatic-uk) · [de](API-UO-GetUserStatic-de) · [fr](API-UO-GetUserStatic-fr) · [it](API-UO-GetUserStatic-it) · [es](API-UO-GetUserStatic-es) · [zh-tw](API-UO-GetUserStatic-zh-tw) · [ja](API-UO-GetUserStatic-ja) · [ko](API-UO-GetUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
