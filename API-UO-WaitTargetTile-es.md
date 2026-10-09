# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.

## Sintaxis exacta

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Parámetros

- `selector` — Sólo en el formulario con un argumento: la cadena "lasttile", repitiendo el punto guardado.
- `type` — Azulejo Graphic/type, 0..65535, no serial. Cero indica un objetivo de coordenadas sin gráficos especificados. Presente en forma de cuatro argumentos; en la forma x/y/z es igual a 0.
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

#### 1. WaitTargetTile

Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.

Formularios registrados:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.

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

#### 2. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.

Fragmento probado C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetTile`.

#### 3. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.

Fragmento probado C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WaitTargetTile`.

#### 4. LastTile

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

#### 5. CancelNextTarget

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelNextTarget`.

#### 6. WaitTargetTile

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

Fragmento probado C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitTargetTile`.

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Coordenadas sin graphic

```vb
# Coordenadas sin graphic
#
# Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # x=1445, y=1690, z=0; el type que falta es igual a 0.
    # Éste es el objetivo del mundo. El comando no mueve al personaje ni coloca el elemento en el gump.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x=1445, y=1690, z=0; el type que falta es igual a 0.
- Éste es el objetivo del mundo. El comando no mueve al personaje ni coloca el elemento en el gump.

### Indicar explícitamente el mosaico graphic

```vb
# Indicar explícitamente el mosaico graphic
#
# Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # type=0x0CCA - gráficos de ejemplo; Utilice el type real del mosaico seleccionado. x/y/z - su mundo
    # posición.
    # Graphic y las coordenadas deben describir el objeto del mapa deseado; el servidor comprueba la validez del objetivo.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0CCA - gráficos de ejemplo; Utilice el type real del mosaico seleccionado. x/y/z es su posición mundial.
- Graphic y las coordenadas deben describir el objeto del mapa deseado; el servidor comprueba la validez del objetivo.

### Repita el punto guardado del último target

```vb
# Repita el punto guardado del último target
#
# Prepara un objetivo de coordenadas con gráficos en mosaico opcionales.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # selector solo permite que la cadena lasttile no distinga entre mayúsculas y minúsculas. Otra cadena o número en
    # La forma de un solo argumento provoca un error.
    # Se utilizan los últimos campos del mosaico en TargetManager. Antes de la primera elección pueden ser nulos:
    # Primero seleccione el punto deseado en el juego. Tres o cuatro argumentos le permiten configurarlo explícitamente.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- selector solo permite que la cadena lasttile no distinga entre mayúsculas y minúsculas. Otra cadena o número en formato de un argumento provoca un error.
- Se utilizan los últimos campos del mosaico en TargetManager. Antes de la primera elección, pueden ser cero: primero selecciona el punto deseado en el juego. Tres o cuatro argumentos le permiten configurarlo explícitamente.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
