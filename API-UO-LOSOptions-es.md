# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o guarda la máscara de parámetros local LOS runtime.

## Sintaxis exacta

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## Parámetros

- `value` — Opcional Integer; sin argumento solo lectura. En este hilo, el rango y los bits individuales no se verifican. El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.

## Devuelve

Integer - state.LosOptions después de una posible grabación. Este es un código/máscara de parámetro, no Boolean ni el resultado de una verificación de visibilidad.

## Comportamiento

- ExecuteClientApiCompatibility asigna state.LosOptions si se le da un argumento y devuelve el mismo campo. La llamada no ejecuta CheckLOS y no verifica las paredes.
- La configuración pertenece a runtime. No garantiza la visibilidad del servidor y no es una forma de sortear obstáculos.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.
- El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.
- Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.
- CheckLosCell recorre Land/Static/Multi/Item cargados en la celda. Impassable Land bloquea si abs(rayZ-land.Z)<=20. Los indicadores Static/Multi/Item se aplican en tile.Z-2 .. tile.Z+max(1,Height)+2; Window permitido en custom se omite antes de Wall/Impassable/NoShoot. El rayo X/Y usa Bresenham, máximo 4096 pasos; Z sigue superficies CheckWorldStep, no interpolación hacia Zto, con tolerancia final 20.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee o guarda la máscara de parámetros local LOS runtime.

Integer - state.LosOptions después de una posible grabación. Este es un código/máscara de parámetro, no Boolean ni el resultado de una verificación de visibilidad.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.

Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Un rayo de longitud no nula lee solo _world.Map/World.Map cargado: CheckWorldStep requiere WorldNum == _world.MapIndex y un Player.Pathfinder vivo. No carga ni consulta otro facet; mapa/jugador/pathfinder ausente o paso no disponible: 0. X/Y iguales omiten el bucle: X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 dan 1 incluso sin mapa o con otro número. No prueba geometría/accesibilidad. Es una comprobación local, no la decisión LOS del servidor.

CheckLosCell recorre Land/Static/Multi/Item cargados en la celda. Impassable Land bloquea si abs(rayZ-land.Z)<=20. Los indicadores Static/Multi/Item se aplican en tile.Z-2 .. tile.Z+max(1,Height)+2; Window permitido en custom se omite antes de Wall/Impassable/NoShoot. El rayo X/Y usa Bresenham, máximo 4096 pasos; Z sigue superficies CheckWorldStep, no interpolación hacia Zto, con tolerancia final 20.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CheckWorldStep`.

#### 4. CheckLosCell

El byte bajo (value & 0xFF) elige el algoritmo 1..4; otros valores usan 3 en CheckLosCell. 1/2 bloquean Wall e Impassable, 3 también NoShoot, y 4 activa NoShoot solo con 0x200 y omite obstáculos Window solo con 0x400. El bit 0x100 comprueba ambas celdas laterales de cada paso diagonal para cualquier algoritmo. value=0 desactiva comprobaciones adicionales CheckLosCell/diagonales, pero mantiene BadLocations y CheckWorldStep. 4+0x100+0x200+0x400 elige custom con los tres bits; el setter conserva el Integer original, no un algoritmo normalizado.

CheckLosCell recorre Land/Static/Multi/Item cargados en la celda. Impassable Land bloquea si abs(rayZ-land.Z)<=20. Los indicadores Static/Multi/Item se aplican en tile.Z-2 .. tile.Z+max(1,Height)+2; Window permitido en custom se omite antes de Wall/Impassable/NoShoot. El rayo X/Y usa Bresenham, máximo 4096 pasos; Z sigue superficies CheckWorldStep, no interpolación hacia Zto, con tolerancia final 20.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CheckLosCell`.

La configuración pertenece a runtime. No garantiza la visibilidad del servidor y no es una forma de sortear obstáculos.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee o guarda la máscara de parámetros local LOS runtime.
#
# Integer - state.LosOptions después de una posible grabación. Este es un código/máscara de parámetro, no Boolean ni
# resultado de la verificación de visibilidad.

Sub Main()
    # Lee o guarda la máscara de parámetros local LOS runtime.

    # Lee o guarda la máscara de parámetros local LOS runtime.
    UO.Print(UO.LOSOptions())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee o guarda la máscara de parámetros local LOS runtime.

### Opción explícita

```vb
# Opción explícita
#
# Lee o guarda la máscara de parámetros local LOS runtime.
#
# Integer - state.LosOptions después de una posible grabación. Este es un código/máscara de parámetro, no Boolean ni
# resultado de la verificación de visibilidad.

Sub Main()
    # ExecuteClientApiCompatibility asigna state.LosOptions dado un argumento y devuelve
    # este es el mismo campo. La llamada no ejecuta CheckLOS y no verifica las paredes.

    # ExecuteClientApiCompatibility asigna state.LosOptions si se le da un argumento y devuelve el mismo campo. La llamada no ejecuta CheckLOS y no verifica las paredes.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility asigna state.LosOptions si se le da un argumento y devuelve el mismo campo. La llamada no ejecuta CheckLOS y no verifica las paredes.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee o guarda la máscara de parámetros local LOS runtime.
#
# Integer - state.LosOptions después de una posible grabación. Este es un código/máscara de parámetro, no Boolean ni
# resultado de la verificación de visibilidad.

Sub Main()
    # La configuración pertenece a runtime. No garantiza la visibilidad del servidor y no es un método.
    # moverse a través de obstáculos.

    # La configuración pertenece a runtime. No garantiza la visibilidad del servidor y no es una forma de sortear obstáculos.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La configuración pertenece a runtime. No garantiza la visibilidad del servidor y no es una forma de sortear obstáculos.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
