# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

## Sintaxis exacta

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## Parámetros

- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `Resource` — Elemento Graphic/type a buscar, ResolveType permitido; este no es el número de campo resource de Pascal API.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- En esta implementación, FindType(ResolveType(Resource), -1, 0, -1, true) busca un artículo. Si found != 0, primero bridge.WaitTargetObject(ObjID), luego bridge.UseObject(found).
- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

En esta implementación, FindType(ResolveType(Resource), -1, 0, -1, true) busca un artículo. Si found != 0, primero bridge.WaitTargetObject(ObjID), luego bridge.UseObject(found).

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. FindType

En esta implementación, FindType(ResolveType(Resource), -1, 0, -1, true) busca un artículo. Si found != 0, primero bridge.WaitTargetObject(ObjID), luego bridge.UseObject(found).

No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindType`.

#### 3. WaitTargetObject

No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.

No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

#### 4. UseObject

No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

    # Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.

### Opción explícita

```vb
# Opción explícita
#
# Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En esta implementación, FindType(ResolveType(Resource), -1, 0, -1, true) busca un artículo. Si found !=
    # 0, primero bridge.WaitTargetObject(ObjID), luego bridge.UseObject(found).

    # En esta implementación, FindType(ResolveType(Resource), -1, 0, -1, true) busca un artículo. Si found != 0, primero bridge.WaitTargetObject(ObjID), luego bridge.UseObject(found).
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En esta implementación, FindType(ResolveType(Resource), -1, 0, -1, true) busca un artículo. Si found != 0, primero bridge.WaitTargetObject(ObjID), luego bridge.UseObject(found).

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Busca un elemento en graphic, prepara un objetivo determinado y utiliza el elemento encontrado.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un mensaje separado.
    # Paquete resource-target; scope=0 selecciona elementos con RootContainer=Player.Serial, incluyendo
    # contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama es la propia scope0
    # utiliza RootContainer.

    # No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No se encontró nada; no hay nada instalado ni utilizado. El comando no envía un paquete resource-target separado; scope=0 selecciona artículos con RootContainer=Player.Serial, incluido el contenido/equipo del inventario; recursive=true se transmite por bridge, pero esta rama scope0 usa RootContainer.

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
