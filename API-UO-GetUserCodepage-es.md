# UO.GetUserCodepage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.

## Sintaxis exacta

```text
UO.GetUserCodepage() -> Integer
```

## Parámetros

Sin parámetros.

## Devuelve

Integer - Encoding.Default.CodePage del proceso actual. Esta es la codificación .NET, no la codificación de voz UO seleccionada.

## Comportamiento

- Devuelve Encoding.Default.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar garantizado Windows ANSI.
- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. GetUserCodepage

Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.

Integer - Encoding.Default.CodePage del proceso actual. Esta es la codificación .NET, no la codificación de voz UO seleccionada.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetUserCodepage`.

Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.
#
# Integer - Encoding.Default.CodePage del proceso actual. Esta es la codificación .NET, no la elegida
# codificación de voz UO.

Sub Main()
    # Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.

    # Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.
    UO.Print(UO.GetUserCodepage())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.

### Opción explícita

```vb
# Opción explícita
#
# Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.
#
# Integer - Encoding.Default.CodePage del proceso actual. Esta es la codificación .NET, no la elegida
# codificación de voz UO.

Sub Main()
    # Devuelve Encoding.Default.CodePage sin leer la configuración del perfil. El valor depende del entorno.
    # .NET; no se puede considerar garantizado Windows ANSI.

    # Devuelve Encoding.Default.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar garantizado Windows ANSI.
    Dim codepage = UO.GetUserCodepage()
    If codepage = 65001 Then
        UO.Print("UTF-8")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Devuelve Encoding.Default.CodePage sin leer la configuración del perfil. El valor depende del entorno .NET; no se puede considerar garantizado Windows ANSI.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Devuelve Encoding.Default.CodePage sin leer la configuración del perfil.
#
# Integer - Encoding.Default.CodePage del proceso actual. Esta es la codificación .NET, no la elegida
# codificación de voz UO.

Sub Main()
    # Lee el estado local actual. No hay paquete, target y actualización automática; separar
    # Las lecturas pueden ver diferentes estados.

    # Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.
    Dim before = UO.GetUserCodepage()
    UO.Wait(500)
    Dim after = UO.GetUserCodepage()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee el estado local actual. No hay paquete, target y actualización automática; las lecturas individuales pueden ver diferentes estados.

---

[ru](API-UO-GetUserCodepage) · [en](API-UO-GetUserCodepage-en) · [uk](API-UO-GetUserCodepage-uk) · [de](API-UO-GetUserCodepage-de) · [fr](API-UO-GetUserCodepage-fr) · [it](API-UO-GetUserCodepage-it) · [es](API-UO-GetUserCodepage-es) · [zh-tw](API-UO-GetUserCodepage-zh-tw) · [ja](API-UO-GetUserCodepage-ja) · [ko](API-UO-GetUserCodepage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
