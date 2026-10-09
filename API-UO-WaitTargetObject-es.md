# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara una o dos respuestas serial consecutivas a las vistas del servidor.

## Sintaxis exacta

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## Parámetros

- `id` — Serial/ID de un elemento o carácter, un número o hex/cadena decimal, self/backpack/lasttarget/lastobject, o el nombre guardado AddObject. Este no es type. Antes de actuar sobre un objeto con nombre, verifique Exists; un alias no resuelto da serial 0. Un solo argumento especifica un objetivo. Las formas numérica y de cadena actualizan TicksTarget de la misma manera.
- `ObjID` — Serial/ID de un elemento o carácter, un número o hex/cadena decimal, self/backpack/lasttarget/lastobject, o el nombre guardado AddObject. Este no es type. Antes de actuar sobre un objeto con nombre, verifique Exists; un alias no resuelto da serial 0. Un solo argumento especifica un objetivo. Las formas numérica y de cadena actualizan TicksTarget de la misma manera.
- `id1` — Serial/ID de un elemento o carácter, un número o hex/cadena decimal, self/backpack/lasttarget/lastobject, o el nombre guardado AddObject. Este no es type. Antes de actuar sobre un objeto con nombre, verifique Exists; un alias no resuelto da serial 0. El primer objetivo del formulario es con dos líneas.
- `id2` — Serial/ID de un elemento o carácter, un número o hex/cadena decimal, self/backpack/lasttarget/lastobject, o el nombre guardado AddObject. Este no es type. Antes de actuar sobre un objeto con nombre, verifique Exists; un alias no resuelto da serial 0. El segundo propósito del formulario es de dos líneas; se aplica al siguiente alcance individual.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WaitTargetObject

Prepara una o dos respuestas serial consecutivas a las vistas del servidor.

Formularios registrados:
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.

Fragmento probado C#:
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 2. WaitTargetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.

Fragmento probado C#:
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 3. WaitTargetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.

Fragmento probado C#:
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 4. WaitTargetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

#### 7. WaitTargetObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetObject`.

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Preseleccione usted mismo para una habilidad

```vb
# Preseleccione usted mismo para una habilidad
#
# Prepara una o dos respuestas serial consecutivas a las vistas del servidor.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # id="self" - serial de tu personaje. CancelWaitTarget elimina las respuestas preparadas previamente.
    # UseSkill solicita una habilidad; la vista de su servidor recibe un objetivo preparado.

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- id="self" - serial de tu personaje. CancelWaitTarget elimina las respuestas preparadas previamente.
- UseSkill solicita una habilidad; la vista de su servidor recibe un objetivo preparado.

### Seleccione un objeto conocido por el valor numérico serial

```vb
# Seleccione un objeto conocido por el valor numérico serial
#
# Prepara una o dos respuestas serial consecutivas a las vistas del servidor.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # objectId - ejemplo serial: reemplácelo por el suyo. Esto no es graphic/type.
    # Aquí el objetivo acaba de ser preparado. El siguiente paso del guión debe llamar a una acción que
    # Realmente esperando target.

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- objectId - ejemplo serial: reemplácelo por el suyo. Esto no es graphic/type.
- Aquí el objetivo acaba de ser preparado. El siguiente paso del script debería llamar a la acción que realmente espera target.

### Dos miras: primer objeto y segundo objeto.

```vb
# Dos miras: primer objeto y segundo objeto.
#
# Prepara una o dos respuestas serial consecutivas a las vistas del servidor.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # source y destination son nombres predefinidos de AddObject. GetSerial devuelve las filas
    # adecuado para la forma id1/id2.
    # La primera vista del servidor usa first, la segunda, second. Sólo apto para acción con dos.
    # miras secuenciales; Elimina un segundo objetivo innecesario antes de realizar otra acción.

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- source y destination son nombres predefinidos de AddObject. GetSerial devuelve filas adecuadas para el formulario id1/id2.
- La primera vista del servidor usa first, la segunda, second. Sólo apto para acción con dos miras secuenciales; Elimina un segundo objetivo innecesario antes de realizar otra acción.

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
