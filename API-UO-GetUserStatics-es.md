# UO.GetUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee state.UserStatics.

## Sintaxis exacta

```text
UO.GetUserStatics() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Filas Array [id, serializedText], ordenadas por id. Cada id - Integer, serializedText - String; un diccionario vacío da una matriz vacía.

## Comportamiento

- Lee state.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; Las entradas de texto AddUserStatic más antiguas pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetUserStatics

Lee state.UserStatics.

Filas Array [id, serializedText], ordenadas por id. Cada id - Integer, serializedText - String; un diccionario vacío da una matriz vacía.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetUserStatics`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee state.UserStatics.
#
# Filas Array [id, serializedText], ordenadas por id. Cada id - Integer, serializedText -
# String; un diccionario vacío da una matriz vacía.

Sub Main()
    # Lee state.UserStatics.

    # Lee state.UserStatics.
    Dim records = UO.GetUserStatics()
    UO.Print(UO.GetArrayLength(records))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee state.UserStatics.

### Opción explícita

```vb
# Opción explícita
#
# Lee state.UserStatics.
#
# Filas Array [id, serializedText], ordenadas por id. Cada id - Integer, serializedText -
# String; un diccionario vacío da una matriz vacía.

Sub Main()
    # Lee state.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; viejo
    # Las entradas de texto AddUserStatic pueden tener un formato diferente. Estos son usuarios locales.
    # registros, no todos los mapas estáticos.

    # Lee state.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; Las entradas de texto AddUserStatic más antiguas pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(records[0][0])
        UO.Print(records[0][1])
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee state.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; Las entradas de texto AddUserStatic más antiguas pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee state.UserStatics.
#
# Filas Array [id, serializedText], ordenadas por id. Cada id - Integer, serializedText -
# String; un diccionario vacío da una matriz vacía.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.GetUserStatics()
    UO.Wait(500)
    Dim after = UO.GetUserStatics()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-GetUserStatics) · [en](API-UO-GetUserStatics-en) · [uk](API-UO-GetUserStatics-uk) · [de](API-UO-GetUserStatics-de) · [fr](API-UO-GetUserStatics-fr) · [it](API-UO-GetUserStatics-it) · [es](API-UO-GetUserStatics-es) · [zh-tw](API-UO-GetUserStatics-zh-tw) · [ja](API-UO-GetUserStatics-ja) · [ko](API-UO-GetUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
