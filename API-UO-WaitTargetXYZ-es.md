# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.

## Sintaxis exacta

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## Parámetros

- `X` — Coordenada mundial X en el mapa actual, 0..65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `x` — Coordenada mundial X en el mapa actual, 0..65535. Este no es un píxel de pantalla ni una coordenada de gump.
- `Y` — Coordenada mundial Y en el mapa actual, 0..65535.
- `y` — Coordenada mundial Y en el mapa actual, 0..65535.
- `Z` — La altura del punto de juego, para la red target use -128..127. Esto no es un piso ni una capa de equipo.
- `z` — La altura del punto de juego, para la red target use -128..127. Esto no es un piso ni una capa de equipo.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.

Formularios registrados:
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.

Fragmento probado C#:
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.

Fragmento probado C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetTile`.

#### 3. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.

Fragmento probado C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetTile`.

#### 4. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetTile`.

#### 5. LastTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `LastTile`.

#### 6. CancelNextTarget

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelNextTarget`.

#### 7. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetTile`.

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Especifica un punto en el mundo.

```vb
# Especifica un punto en el mundo.
#
# Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # X=1445, Y=1690, Z=0. Graphic es igual a 0.
    # La respuesta se enviará cuando aparezca la vista de coordenadas del servidor.

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- X=1445, Y=1690, Z=0. Graphic es igual a 0.
- La respuesta se enviará cuando aparezca la vista de coordenadas del servidor.

### Usar punto debajo del carácter

```vb
# Usar punto debajo del carácter
#
# Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # X/Y/Z se leen desde tu propio personaje.
    # Este es un objetivo de coordenadas, no object target en el serial del personaje. Para esto último necesitas
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- X/Y/Z se leen desde tu propio personaje.
- Este es un objetivo de coordenadas, no object target en el serial del personaje. Para este último necesitas WaitTargetSelf.

### Prepare una punta para la herramienta.

```vb
# Prepare una punta para la herramienta.
#
# Prepara un objetivo de coordenadas con graphic=0 para la siguiente vista del servidor.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # Reemplace las coordenadas con el punto de extracción. UseType busca una pala type=0x0F39 de cualquier color en la mochila.
    # Si no hay una herramienta adecuada, retire la preparación mediante CancelWaitTarget antes
    # pasar a otra acción.

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Reemplace las coordenadas con el punto de extracción. UseType busca una pala type=0x0F39 de cualquier color en la mochila.
- Si no hay una herramienta adecuada, retire la preparación mediante CancelWaitTarget antes de pasar a otra acción.

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
