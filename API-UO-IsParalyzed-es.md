# UO.IsParalyzed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el indicador de parálisis de un mobile conocido por el cliente.

## Sintaxis exacta

```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

## Parámetros

- `ObjID` — Serial/ID opcional del mobile: entero, cadena hexadecimal, self, lasttarget, otro alias estándar o nombre AddObject. No es graphic/type. Sin argumento se elige self. Un alias desconocido da 0; no abre un cursor de selección.

## Devuelve

Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la duración restante; 0 no garantiza que pueda moverse.

## Comportamiento

- Usa Paralyzed para comprobar el indicador de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen el mismo indicador.
- La consulta es local. No aplica ni cura la parálisis, no espera a que termine y no solicita una actualización al servidor.
- Para esta comprobación, value = TRUE, value = 1 e IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El resultado es un indicador, no una cantidad ni un ID.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. RegisterCharacterGetterAliases

Comprueba la bandera de parálisis del personaje conocida por el cliente.

Formularios registrados:
```text
UO.IsParalyzed() -> Integer
UO.IsParalyzed(ObjID:Any) -> Integer
```

Utilice Paralyzed para probar el indicador de parálisis. Las variantes Is/Get, GetParalisa, Frozen y GetLocked leen la misma bandera.

Fragmento probado C#:
```csharp
            AddState(serial => bridge.GetLocked(serial),
                "Paralyzed", "IsParalyzed", "GetParalyzed",
                "IsParalysed", "GetParalysed", "GetParalisa",
                "Frozen", "IsFrozen", "GetFrozen");
            AddState(serial => bridge.Flying(serial), "Flying", "IsFlying", "GetFlying");
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCharacterGetterAliases`.

#### 2. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El comando solo lee datos locales. No aplica ni elimina la parálisis, no espera a que finalice y no envía una solicitud de actualización al servidor.

Fragmento probado C#:
```csharp
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 3. Dead

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int Dead() => Invoke(() => _world.Player?.IsDead == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Dead`.

#### 4. IsDead

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int IsDead(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsDead == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsDead`.

#### 5. GetHP

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetHP(int id) => WithEntity(id, e => e.Hits);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetHP`.

#### 6. GetMaxHP

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetMaxHP(int id) => WithEntity(id, e => e.HitsMax);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMaxHP`.

#### 7. GetX

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 8. GetY

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 9. GetZ

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

#### 10. GetDir

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetDir(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)(m.Direction & Direction.Mask) : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetDir`.

#### 11. GetNotoriety

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetNotoriety(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile) is Mobile m ? (int)m.NotorietyFlag : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetNotoriety`.

#### 12. Exists

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Exists`.

#### 13. Hidden

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int Hidden(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsHidden == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Hidden`.

#### 14. Poisoned

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int Poisoned(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsPoisoned == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Poisoned`.

#### 15. GetLocked

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int GetLocked(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsParalyzed == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLocked`.

#### 16. Flying

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int Flying(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFlying == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Flying`.

#### 17. IsMoving

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int IsMoving() => Invoke(() => _world.Player != null && (_world.Player.Pathfinder.AutoWalking || _world.Player.Steps.Count > 0) ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsMoving`.

#### 18. IsOnline

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public int IsOnline() => Invoke(() =>
            _world.InGame && NetClient.Socket.IsConnected ? 1 : 0
        );
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsOnline`.

#### 19. GetName

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para el resultado de esta verificación, las condiciones value = TRUE, value = 1 y IF value son equivalentes. TRUE/FALSE se escriben sin comillas. El valor conserva el significado de la bandera, no la cantidad o ID.

Fragmento verificado C#:
```csharp
public string GetName(int id) => Invoke(() => _world.Get((uint)id)?.Name ?? string.Empty);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetName`.

Integer Boolean: 1 = TRUE - mobile cargado tiene el indicador IsParalyzed; 0 = FALSE: sin marca, mobile es desconocido, eliminado o el objeto es un elemento. Este no es un momento de parálisis y no garantiza la capacidad de moverse con un resultado de 0.


## Ejemplos

### Comprobar self con TRUE

```vb
# Comprobar self con TRUE
#
# Lee el indicador de parálisis de un mobile conocido por el cliente.
#
# Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el
# indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la
# duración restante; 0 no garantiza que pueda moverse.

SUB Main()
    # Los paréntesis vacíos eligen self. state guarda una instantánea; TRUE es la constante numérica
    # 1.
    # FALSE no descarta una pared, falta de stamina u otra causa que impida moverse.

    VAR state = UO.IsParalyzed()
    IF state = TRUE THEN
        UO.Print('Paralysis flag is set')
    ELSE
        UO.Print('Paralysis flag is absent or unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los paréntesis vacíos eligen self. state guarda una instantánea; TRUE es la constante numérica 1.
- FALSE no descarta una pared, falta de stamina u otra causa que impida moverse.

### Comprobar el mobile seleccionado

```vb
# Comprobar el mobile seleccionado
#
# Lee el indicador de parálisis de un mobile conocido por el cliente.
#
# Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el
# indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la
# duración restante; 0 no garantiza que pueda moverse.

SUB Main()
    # target guarda el serial del último objetivo como cadena hexadecimal. IsNpc comprueba un mobile
    # cargado, incluidos los jugadores.
    # El argumento elige ese target guardado. No abre un cursor ni cambia lasttarget.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsParalyzed(target)
        UO.Print('Selected mobile paralysis 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- target guarda el serial del último objetivo como cadena hexadecimal. IsNpc comprueba un mobile cargado, incluidos los jugadores.
- El argumento elige ese target guardado. No abre un cursor ni cambia lasttarget.

### Esperar el final con un límite

```vb
# Esperar el final con un límite
#
# Lee el indicador de parálisis de un mobile conocido por el cliente.
#
# Integer Boolean: 1 = TRUE si un mobile cargado tiene IsParalyzed; 0 = FALSE si falta el
# indicador, el mobile es desconocido o está eliminado, o el objeto es un item. No es la
# duración restante; 0 no garantiza que pueda moverse.

SUB Main()
    # Como máximo diez esperas de 100 ms. Cada llamada sin argumento vuelve a leer self.
    # Después del bucle se comprueba por separado que self siga disponible. Se observa
    # aproximadamente un segundo más la ejecución; no se garantiza la recuperación.

    VAR attempts = 0
    WHILE UO.IsParalyzed() = TRUE AND attempts < 10
        WAIT(100)
        attempts = attempts + 1
    WEND
    IF UO.IsNpc('self') THEN
        IF UO.IsParalyzed() = FALSE THEN
            UO.Print('Paralysis flag is clear')
        ELSE
            UO.Print('Still paralyzed')
        END IF
    ELSE
        UO.Print('Self is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Como máximo diez esperas de 100 ms. Cada llamada sin argumento vuelve a leer self.
- Después del bucle se comprueba por separado que self siga disponible. Se observa aproximadamente un segundo más la ejecución; no se garantiza la recuperación.

---

[ru](API-UO-IsParalyzed) · [en](API-UO-IsParalyzed-en) · [uk](API-UO-IsParalyzed-uk) · [de](API-UO-IsParalyzed-de) · [fr](API-UO-IsParalyzed-fr) · [it](API-UO-IsParalyzed-it) · [es](API-UO-IsParalyzed-es) · [zh-tw](API-UO-IsParalyzed-zh-tw) · [ja](API-UO-IsParalyzed-ja) · [ko](API-UO-IsParalyzed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
