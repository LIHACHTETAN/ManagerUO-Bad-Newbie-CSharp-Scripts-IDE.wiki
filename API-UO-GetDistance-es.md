# UO.GetDistance

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación geométrica sin búsqueda de caminos.

## Sintaxis exacta

```text
UO.GetDistance(ObjID:Any) -> Any
UO.GetDistance(id1:Any, x2:Any, y2:Any) -> Integer
UO.GetDistance(id:Integer) -> Integer
UO.GetDistance(id:String) -> Integer
UO.GetDistance(x1:Integer, y1:Integer, x2:Integer, y2:Integer) -> Integer
UO.GetDistance(x:Integer, y:Integer) -> Integer
```

## Parámetros

- `id` — Un argumento: serial o el alias del objeto cargado, la distancia a la que desea llegar.
- `ObjID` — Un argumento: serial o el alias del objeto cargado, la distancia a la que desea llegar.
- `x` — Dos argumentos: destino mundial. El comienzo es GetX(self), GetY(self).
- `y` — Dos argumentos: destino mundial. El comienzo es GetX(self), GetY(self).
- `id1` — En el formulario con tres argumentos - serial/alias del objeto cuyas coordenadas sirven como origen.
- `x1` — En forma de cuatro argumentos, las coordenadas de origen. No se necesita ningún objeto para este formulario.
- `y1` — En forma de cuatro argumentos, las coordenadas de origen. No se necesita ningún objeto para este formulario.
- `x2` — En formas con tres/cuatro argumentos, el final coordina. No los confundas con serial del segundo objeto.
- `y2` — En formas con tres/cuatro argumentos, el final coordina. No los confundas con serial del segundo objeto.

## Devuelve

Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical y diagonal a una celda adyacente tienen una distancia de 1. Z no se tienen en cuenta la altura ni los obstáculos. Para el desconocido serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia de un carácter: 65535. Para el desconocido id1, la forma de tres argumentos utiliza (0,0), así que verifique primero Exists(id1).

## Comportamiento

- La forma de objeto único utiliza el centro de rango actual World.RangeSize y la última posición en la cola de pasos del mob en movimiento. Mientras conduce, el resultado puede diferir del cálculo realizado mediante GetX/GetY.
- Los formularios de coordenadas funcionan con números pasados. Para las coordenadas del juego utilice el rango 0..65535; Los valores extremos Integer y el desbordamiento delta no son coordenadas admitidas.
- El equipo no promete que el objetivo sea alcanzable. Para moverte necesitas MoveXY/NewMoveXY y comprobar su resultado; Las paredes pueden hacer que el camino sea más largo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetDistance

Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación geométrica sin búsqueda de caminos. La forma de objeto único utiliza el centro de rango actual World.RangeSize y la última posición en la cola de pasos del mob en movimiento. Mientras conduce, el resultado puede diferir del cálculo realizado mediante GetX/GetY. Los formularios de coordenadas funcionan con números pasados. Para las coordenadas del juego utilice el rango 0..65535; Los valores extremos Integer y el desbordamiento de diferencia no son coordenadas admitidas. El equipo no promete que el objetivo sea alcanzable. Para moverte necesitas MoveXY/NewMoveXY y comprobar su resultado; Las paredes pueden hacer que el camino sea más largo.

```csharp
public int GetDistance(string id) => GetDistance(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDistance`.

#### 2. GetDistance

El método `GetDistance` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetDistance`.

```csharp
public int GetDistance(int id) => bridge.GetDistance(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDistance`.

#### 3. GetDistance

El método `GetDistance` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetX`, `GetY`.

```csharp
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDistance`.

#### 4. GetDistance

El método `GetDistance` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetDistance(int x1, int y1, int x2, int y2)
        {
            int dx = Math.Abs(x1 - x2);
            int dy = Math.Abs(y1 - y2);

            return Math.Max(dx, dy);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDistance`.

#### 5. GetDistance

El método `GetDistance` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetX`, `GetY`.

```csharp
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)
        {
            var obj1 = GetObject(id1);
            int x1 = bridge.GetX(obj1);
            int y1 = bridge.GetY(obj1);

            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDistance`.

#### 6. GetDistance

El método `GetDistance` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetHP`, `GetMaxHP`, `GetNotoriety`.

```csharp
return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));
        }

        public int GetHP() => GetHP("self");
        public int GetHP(string id) => GetHP(GetObject(id));
        public int GetHP(int id) => bridge.GetHP(id);

        public int GetMaxHP() => GetMaxHP("self");
        public int GetMaxHP(string id) => GetMaxHP(GetObject(id));
        public int GetMaxHP(int id) => bridge.GetMaxHP(id);

        public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
        public int GetNotoriety(int id) => bridge.GetNotoriety(id);

        private string GetInfo(string arg)
        {
            if (arg.Equals("character", StringComparison.Ordinal))
                return GetName("self");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetDistance`.

#### 7. ExecuteClientApiCompatibility

El método `ExecuteClientApiCompatibility` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetDistance`.

```csharp
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 8. GetDistance

El método `GetDistance` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetDistance(int id) => WithEntity(id, e => e.Distance);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetDistance`.

#### 9. GetX

El método `GetX` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 10. GetY

El método `GetY` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 11. GetHP

El método `GetHP` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetHP`.

#### 12. GetMaxHP

El método `GetMaxHP` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMaxHP`.

#### 13. GetNotoriety

El método `GetNotoriety` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Get`.

```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetNotoriety`.

Resultado del comando externo: Integer - max(abs(x2-x1), abs(y2-y1)): la horizontal, vertical y diagonal a la celda adyacente tienen una distancia de 1. Z no se tienen en cuenta la altura ni los obstáculos. Para el desconocido serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia de un carácter: 65535. Para el desconocido id1, la forma de tres argumentos utiliza (0,0), así que verifique primero Exists(id1).


## Ejemplos

### Comprobar rango al objetivo

```vb
# Comprobar rango al objetivo
#
# Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación
# geométrica sin búsqueda de caminos.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical y diagonal a una celda adyacente
# tienen una distancia de 1. Z no se tienen en cuenta la altura ni los obstáculos. Para el
# desconocido serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia
# de un carácter: 65535. Para el desconocido id1, la forma de tres argumentos utiliza (0,0), así
# que verifique primero Exists(id1).

SUB Main()
    # target - serial, no type. La comprobación Exists evita que el cero de un objeto desconocido se
    # confunda con un objetivo cercano.
    # distance<=2 compara el rango con X/Y. La visibilidad y la transitabilidad se comprueban por
    # separado.

    # target - serial, no type. La comprobación Exists evita que el cero de un objeto desconocido se confunda con un objetivo cercano.
    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) THEN
        VAR distance = UO.GetDistance(target)
        IF distance <= 2 THEN
            UO.Print('Target is within two tiles')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- target - serial, no type. La comprobación Exists evita que el cero de un objeto desconocido se confunda con un objetivo cercano.
- distance<=2 compara el rango con X/Y. La visibilidad y la transitabilidad se comprueban por separado.

### Distancia entre dos puntos

```vb
# Distancia entre dos puntos
#
# Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación
# geométrica sin búsqueda de caminos.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical y diagonal a una celda adyacente
# tienen una distancia de 1. Z no se tienen en cuenta la altura ni los obstáculos. Para el
# desconocido serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia
# de un carácter: 65535. Para el desconocido id1, la forma de tres argumentos utiliza (0,0), así
# que verifique primero Exists(id1).

SUB Main()
    # x1=100, y1=200, x2=103, y2=204. Las diferencias son 3 y 4.
    # El resultado es 4, no 7 ni 5 euclidiano.

    # x1=100, y1=200, x2=103, y2=204. Las diferencias son 3 y 4.
    VAR distance = UO.GetDistance(100, 200, 103, 204)
    UO.Print(STR(distance))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x1=100, y1=200, x2=103, y2=204. Las diferencias son 3 y 4.
- El resultado es 4, no 7 ni 5 euclidiano.

### Empieza desde el objeto y desde tu personaje.

```vb
# Empieza desde el objeto y desde tu personaje.
#
# Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación
# geométrica sin búsqueda de caminos.
#
# Integer - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical y diagonal a una celda adyacente
# tienen una distancia de 1. Z no se tienen en cuenta la altura ni los obstáculos. Para el
# desconocido serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia
# de un carácter: 65535. Para el desconocido id1, la forma de tres argumentos utiliza (0,0), así
# que verifique primero Exists(id1).

SUB Main()
    # Los dos argumentos x/y utilizan la posición actual de self. Los tres argumentos id1/x2/y2 le
    # permiten especificar explícitamente el objeto inicial.
    # Con una posición constante, ambas cantidades son iguales a 3. Las coordenadas deben permanecer
    # dentro de los límites del mapa.

    # Los dos argumentos x/y utilizan la posición actual de self. Los tres argumentos id1/x2/y2 le permiten especificar explícitamente el objeto inicial.
    VAR x = UO.GetX() + 3
    VAR y = UO.GetY() + 1
    VAR fromSelf = UO.GetDistance(x, y)
    VAR fromObject = UO.GetDistance('self', x, y)
    UO.Print(STR(fromSelf) + ' / ' + STR(fromObject))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los dos argumentos x/y utilizan la posición actual de self. Los tres argumentos id1/x2/y2 le permiten especificar explícitamente el objeto inicial.
- Con una posición constante, ambas cantidades son iguales a 3. Las coordenadas deben permanecer dentro de los límites del mapa.

---

[ru](API-UO-GetDistance) · [en](API-UO-GetDistance-en) · [uk](API-UO-GetDistance-uk) · [de](API-UO-GetDistance-de) · [fr](API-UO-GetDistance-fr) · [it](API-UO-GetDistance-it) · [es](API-UO-GetDistance-es) · [zh-tw](API-UO-GetDistance-zh-tw) · [ja](API-UO-GetDistance-ja) · [ko](API-UO-GetDistance-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
