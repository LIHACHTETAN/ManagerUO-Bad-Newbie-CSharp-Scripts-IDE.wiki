# UO.SetEasyUO

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Escribe un valor de cadena en Windows registry EasyUO.

## Sintaxis exacta

```text
UO.SetEasyUO(number:Any, value:Any) -> Unit
```

## Parámetros

- `number` — Número de valor Integer, formateado decimal sin prefijo *.
- `value` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- En Windows abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,value,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.
- Esta es una entrada permanente externa al registry del usuario actual, no a scoped global runtime ni al juego serial. Los errores de acceso a registry no quedan ocultos por esta función.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetEasyUO

Escribe un valor de cadena en Windows registry EasyUO.

En Windows abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,value,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetEasyUO`.

#### 2. SetEasyUO

En Windows abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,value,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetEasyUO`.

Esta es una entrada permanente externa al registry del usuario actual, no a scoped global runtime ni al juego serial. Los errores de acceso a registry no quedan ocultos por esta función.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Escribe un valor de cadena en Windows registry EasyUO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Escribe un valor de cadena en Windows registry EasyUO.

    # Escribe un valor de cadena en Windows registry EasyUO.
    UO.SetEasyUO(9001, "manual-example")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Escribe un valor de cadena en Windows registry EasyUO.

### Opción explícita

```vb
# Opción explícita
#
# Escribe un valor de cadena en Windows registry EasyUO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En Windows abre/crea HKCU\Software\EasyUO con permiso de escritura,
    # SetValue(decimalNumber,value,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no
    # anota.

    # En Windows abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,value,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.
    UO.SetEasyUO(9001, "")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En Windows abre/crea HKCU\Software\EasyUO con permiso de escritura, SetValue(decimalNumber,value,RegistryValueKind.String). En otros sistemas operativos muestra un mensaje y no lo graba.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Escribe un valor de cadena en Windows registry EasyUO.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Esta es una entrada permanente externa en registry del usuario actual, no scoped global runtime y no
    # juegos serial. Los errores de acceso a registry no quedan ocultos por esta función.

    # Esta es una entrada permanente externa al registry del usuario actual, no a scoped global runtime ni al juego serial. Los errores de acceso a registry no quedan ocultos por esta función.
    UO.SetEasyUO(9001, "manual-example")
    UO.Print(UO.GetEasyUO(9001))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Esta es una entrada permanente externa al registry del usuario actual, no a scoped global runtime ni al juego serial. Los errores de acceso a registry no quedan ocultos por esta función.

---

[ru](API-UO-SetEasyUO) · [en](API-UO-SetEasyUO-en) · [uk](API-UO-SetEasyUO-uk) · [de](API-UO-SetEasyUO-de) · [fr](API-UO-SetEasyUO-fr) · [it](API-UO-SetEasyUO-it) · [es](API-UO-SetEasyUO-es) · [zh-tw](API-UO-SetEasyUO-zh-tw) · [ja](API-UO-SetEasyUO-ja) · [ko](API-UO-SetEasyUO-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
