# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si el objeto es mobile: NPC, un monstruo o un personaje del jugador, incluido self.

## Sintaxis exacta

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. Sólo IsNpc también tiene registrado un formulario sin argumentos: se utiliza self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. Sólo IsNpc también tiene registrado un formulario sin argumentos: se utiliza self.

## Devuelve

Integer 1: cargado, no eliminado mobile. Integer 0 es un elemento desconocido para serial o un objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": tu propio personaje y el de otros jugadores también dan 1.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- IsNpc y IsNPC tienen el mismo nombre y no distinguen entre mayúsculas y minúsculas. Este resultado no puede distinguir de manera confiable al reproductor de NPC; Las reglas para esta distinción dependen del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IsNpc

Comprueba si el objeto es mobile: NPC, un monstruo o un personaje jugador, incluido self.

Formularios registrados:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsNpc`.

#### 2. IsNpc

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsNpc`.

#### 3. IsNpc

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

IsNpc y IsNPC tienen el mismo nombre, no distinguen entre mayúsculas y minúsculas. Este resultado no puede distinguir de manera confiable al reproductor de NPC; Las reglas para esta distinción dependen del servidor.

Fragmento probado C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsNpc`.

#### 4. ExecuteClientApiCompatibility

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

IsNpc y IsNPC tienen el mismo nombre, no distinguen entre mayúsculas y minúsculas. Este resultado no puede distinguir de manera confiable al reproductor de NPC; Las reglas para esta distinción dependen del servidor.

Fragmento probado C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 5. IsNpc

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

IsNpc y IsNPC tienen el mismo nombre, no distinguen entre mayúsculas y minúsculas. Este resultado no puede distinguir de manera confiable al reproductor de NPC; Las reglas para esta distinción dependen del servidor.

Fragmento probado C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsNpc`.

Integer 1: cargado, no eliminado mobile. Integer 0 es un elemento desconocido para serial o un objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": tu propio personaje y el de otros jugadores también dan 1.


## Ejemplos

### Comprueba tu propio personaje

```vb
# Comprueba tu propio personaje
#
# Comprueba si el objeto es mobile: NPC, un monstruo o un personaje del jugador, incluido self.
#
# Integer 1: cargado, no eliminado mobile. Integer 0 - elemento desconocido para serial o
# objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": personaje propio
# y otros jugadores también dan 1.

SUB Main()
    # Los paréntesis vacíos seleccionan self. mobile es el carácter 1/0, no serial.
    # Este equipo no excluye su carácter.

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los paréntesis vacíos seleccionan self. mobile es el carácter 1/0, no serial.
- Este equipo no excluye su carácter.

### Distinguir entre mobile, un objeto y un objetivo desconocido

```vb
# Distinguir entre mobile, un objeto y un objetivo desconocido
#
# Comprueba si el objeto es mobile: NPC, un monstruo o un personaje del jugador, incluido self.
#
# Integer 1: cargado, no eliminado mobile. Integer 0 - elemento desconocido para serial o
# objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": personaje propio
# y otros jugadores también dan 1.

SUB Main()
    # lasttarget debe seleccionarse de antemano. Exists primero separa el objeto desconocido.
    # El segundo cheque obtiene serial target. No clasifica al jugador como enemigo.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget debe seleccionarse de antemano. Exists primero separa el objeto desconocido.
- El segundo cheque obtiene serial target. No clasifica al jugador como enemigo.

### Leer solo visitas de mobile

```vb
# Leer solo visitas de mobile
#
# Comprueba si el objeto es mobile: NPC, un monstruo o un personaje del jugador, incluido self.
#
# Integer 1: cargado, no eliminado mobile. Integer 0 - elemento desconocido para serial o
# objeto remoto. El nombre IsNPC no significa "solo personaje no jugador": personaje propio
# y otros jugadores también dan 1.

SUB Main()
    # Primero se verifica el tipo de objeto, luego se leen los campos HP conocidos por el cliente.
    # El servidor puede normalizar los accesos de otras personas. IsNpc no solicita el estado completo.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero se verifica el tipo de objeto, luego se leen los campos HP conocidos por el cliente.
- El servidor puede normalizar los accesos de otras personas. IsNpc no solicita el estado completo.

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
