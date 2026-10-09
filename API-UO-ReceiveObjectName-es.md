# UO.ReceiveObjectName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita el nombre del objeto single-click con una consulta.

## Sintaxis exacta

```text
UO.ReceiveObjectName(id:Any) -> Unit
UO.ReceiveObjectName(id:Any, timeout:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `timeout` — Opcional Integer, milisegundos; predeterminado 0. Un valor negativo no añade anticipación.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.ReceiveObjectName llama a Click(id), luego espera hasta max(0,timeout) hasta que GetName(id) esté vacío; no hace más pausa que 25 ms. Un nombre ya conocido pone fin inmediatamente a la espera.
- Sin timeout, solo se ejecuta Click. No hay nombre de retorno: lea GetName por separado; el final de la espera puede indicar timeout.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ReceiveObjectName

Solicita el nombre del objeto single-click con una consulta.

Bridge.ReceiveObjectName llama a Click(id), luego espera hasta max(0,timeout) hasta que GetName(id) esté vacío; no hace más pausa que 25 ms. Un nombre ya conocido pone fin inmediatamente a la espera.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ReceiveObjectName`.

#### 2. ReceiveObjectName

Bridge.ReceiveObjectName llama a Click(id), luego espera hasta max(0,timeout) hasta que GetName(id) esté vacío; no hace más pausa que 25 ms. Un nombre ya conocido pone fin inmediatamente a la espera.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ReceiveObjectName`.

Sin timeout, solo se ejecuta Click. No hay nombre de retorno: lea GetName por separado; el final de la espera puede indicar timeout.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita el nombre del objeto single-click con una consulta.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita el nombre del objeto single-click con una consulta.

    # Solicita el nombre del objeto single-click con una consulta.
    UO.ReceiveObjectName("lasttarget")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita el nombre del objeto single-click con una consulta.

### Opción explícita

```vb
# Opción explícita
#
# Solicita el nombre del objeto single-click con una consulta.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.ReceiveObjectName llama a Click(id), luego espera hasta max(0,timeout) hasta GetName(id)
    # vacío; no hace más pausas que 25 ms. Un nombre ya conocido pone fin inmediatamente a la espera.

    # Bridge.ReceiveObjectName llama a Click(id), luego espera hasta max(0,timeout) hasta que GetName(id) esté vacío; no hace más pausa que 25 ms. Un nombre ya conocido pone fin inmediatamente a la espera.
    If UO.Exists("lasttarget") Then
        UO.ReceiveObjectName("lasttarget", 1000)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.ReceiveObjectName llama a Click(id), luego espera hasta max(0,timeout) hasta que GetName(id) esté vacío; no hace más pausa que 25 ms. Un nombre ya conocido pone fin inmediatamente a la espera.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita el nombre del objeto single-click con una consulta.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sin timeout, solo se ejecuta Click. No hay nombre de retorno: lea GetName por separado;
    # el final de la espera puede indicar timeout.

    # Sin timeout, solo se ejecuta Click. No hay nombre de retorno: lea GetName por separado; el final de la espera puede indicar timeout.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.ReceiveObjectName(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sin timeout, solo se ejecuta Click. No hay nombre de retorno: lea GetName por separado; el final de la espera puede indicar timeout.

---

[ru](API-UO-ReceiveObjectName) · [en](API-UO-ReceiveObjectName-en) · [uk](API-UO-ReceiveObjectName-uk) · [de](API-UO-ReceiveObjectName-de) · [fr](API-UO-ReceiveObjectName-fr) · [it](API-UO-ReceiveObjectName-it) · [es](API-UO-ReceiveObjectName-es) · [zh-tw](API-UO-ReceiveObjectName-zh-tw) · [ja](API-UO-ReceiveObjectName-ja) · [ko](API-UO-ReceiveObjectName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
