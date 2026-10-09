# UO.UserStaticExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la presencia de ID en los registros de usuario static.

## Sintaxis exacta

```text
UO.UserStaticExists(id:Any) -> Integer
```

## Parámetros

- `id` — Integer ID AddUserStatic; ni graphic/type ni serial.

## Devuelve

Integer Boolean: 1 - la clave está en state.UserStatics, 0 - falta.

## Comportamiento

- Sólo ContainsKey está marcado en el diccionario runtime. La visibilidad de un objeto en el mapa, la creación exitosa de un objeto bridge y el mundo del servidor no se verifican.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. UserStaticExists

Comprueba la presencia de ID en los registros de usuario static.

Integer Boolean: 1 - la clave está en state.UserStatics, 0 - falta.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UserStaticExists`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Comprueba la presencia de ID en los registros de usuario static.
#
# Integer Boolean: 1 - la clave está en state.UserStatics, 0 - falta.

Sub Main()
    # Comprueba la presencia de ID en los registros de usuario static.

    # Comprueba la presencia de ID en los registros de usuario static.
    UO.Print(UO.UserStaticExists(1))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Comprueba la presencia de ID en los registros de usuario static.

### Opción explícita

```vb
# Opción explícita
#
# Comprueba la presencia de ID en los registros de usuario static.
#
# Integer Boolean: 1 - la clave está en state.UserStatics, 0 - falta.

Sub Main()
    # Sólo ContainsKey está marcado en el diccionario runtime. Visibilidad de objetos en el mapa, exitosa.
    # La creación de objetos bridge y el mundo del servidor no están marcados.

    # Sólo ContainsKey está marcado en el diccionario runtime. La visibilidad de un objeto en el mapa, la creación exitosa de un objeto bridge y el mundo del servidor no se verifican.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.GetUserStatic(1))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sólo ContainsKey está marcado en el diccionario runtime. La visibilidad de un objeto en el mapa, la creación exitosa de un objeto bridge y el mundo del servidor no se verifican.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Comprueba la presencia de ID en los registros de usuario static.
#
# Integer Boolean: 1 - la clave está en state.UserStatics, 0 - falta.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        UO.Print(UO.UserStaticExists(records[0][0]))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-UserStaticExists) · [en](API-UO-UserStaticExists-en) · [uk](API-UO-UserStaticExists-uk) · [de](API-UO-UserStaticExists-de) · [fr](API-UO-UserStaticExists-fr) · [it](API-UO-UserStaticExists-it) · [es](API-UO-UserStaticExists-es) · [zh-tw](API-UO-UserStaticExists-zh-tw) · [ja](API-UO-UserStaticExists-ja) · [ko](API-UO-UserStaticExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
