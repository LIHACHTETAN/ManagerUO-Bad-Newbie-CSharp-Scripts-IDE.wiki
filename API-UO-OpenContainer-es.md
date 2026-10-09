# UO.OpenContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicitudes para abrir un contenedor.

## Sintaxis exacta

```text
UO.OpenContainer(id:Any) -> Unit
UO.OpenContainer(id:Any, timeout:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `timeout` — Opcional Integer, milisegundos; predeterminado 0. Un valor negativo no añade anticipación.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.OpenContainer llama a UseObject(id), luego a Wait(timeout) solo si timeout>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.
- Sin timeout no hay pausa. El final de la pausa no debe tomarse como evidencia de que el contenido se ha abierto o cargado por completo.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. OpenContainer

Solicitudes para abrir un contenedor.

Bridge.OpenContainer llama a UseObject(id), luego a Wait(timeout) solo si timeout>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `OpenContainer`.

#### 2. OpenContainer

Bridge.OpenContainer llama a UseObject(id), luego a Wait(timeout) solo si timeout>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `OpenContainer`.

Sin timeout no hay pausa. El final de la pausa no debe tomarse como evidencia de que el contenido se ha abierto o cargado por completo.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicitudes para abrir un contenedor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicitudes para abrir un contenedor.

    # Solicitudes para abrir un contenedor.
    UO.OpenContainer("lasttarget")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicitudes para abrir un contenedor.

### Opción explícita

```vb
# Opción explícita
#
# Solicitudes para abrir un contenedor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.OpenContainer llama a UseObject(id), luego a Wait(timeout) solo si timeout>0. Pausa
    # fijo; no se comprueba la presencia/contenido del contenedor.

    # Bridge.OpenContainer llama a UseObject(id), luego a Wait(timeout) solo si timeout>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.
    If UO.Exists("lasttarget") Then
        UO.OpenContainer("lasttarget", 1000)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.OpenContainer llama a UseObject(id), luego a Wait(timeout) solo si timeout>0. La pausa es fija; no se comprueba la presencia/contenido del contenedor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicitudes para abrir un contenedor.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sin timeout no hay pausa. El final de una pausa no debe considerarse evidencia de una apertura o completa
    # descargar contenido.

    # Sin timeout no hay pausa. El final de la pausa no debe tomarse como evidencia de que el contenido se ha abierto o cargado por completo.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.OpenContainer(id, 1000)
        UO.Print(UO.GetName(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sin timeout no hay pausa. El final de la pausa no debe tomarse como evidencia de que el contenido se ha abierto o cargado por completo.

---

[ru](API-UO-OpenContainer) · [en](API-UO-OpenContainer-en) · [uk](API-UO-OpenContainer-uk) · [de](API-UO-OpenContainer-de) · [fr](API-UO-OpenContainer-fr) · [it](API-UO-OpenContainer-it) · [es](API-UO-OpenContainer-es) · [zh-tw](API-UO-OpenContainer-zh-tw) · [ja](API-UO-OpenContainer-ja) · [ko](API-UO-OpenContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
