# UO.IsYellowHits

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la bandera amarilla de la barra de salud mobile.

## Sintaxis exacta

```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

## Parámetros

- `id` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `ObjID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.
- `MobID` — Obligatorio serial/ID de un objeto específico: Integer, hex-string o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nombre AddObject. Este no es graphic/type. El nombre no especificado se resuelve en 0; el comando no abre ningún target nuevo. El argumento es necesario; para usted, pase self.

## Devuelve

Integer 1: el mobile cargado tiene el atributo IsYellowHits. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. Esta es una bandera compatible con el servidor, no un color de tema IDE ni una cantidad de HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.
- El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.
- Esta es una bandera compatible con el servidor, no el color del tema IDE ni la cantidad de HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Comprueba la bandera amarilla de la barra de salud mobile.

Formularios registrados:
```text
UO.IsYellowHits(ObjID:Any) -> Integer
```

Se lee el modelo del cliente local; No hay solicitudes al servidor, ni esperas ni movimientos.

Fragmento probado C#:
```csharp
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetYellowBar

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El resultado se refiere al momento de la lectura. Después de WAIT u otra acción, el objeto y sus indicadores pueden cambiar.

Fragmento probado C#:
```csharp
public int GetYellowBar(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsYellowHits == true ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetYellowBar`.

Integer 1: el mobile cargado tiene el atributo IsYellowHits. Integer 0: falta el atributo, el objeto no es mobile, es desconocido o eliminado. Esta es una bandera compatible con el servidor, no un color de tema IDE ni una cantidad de HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.


## Ejemplos

### Comprueba tu propia condición

```vb
# Comprueba tu propia condición
#
# Comprueba la bandera amarilla de la barra de salud mobile.
#
# Integer 1: el mobile cargado tiene el atributo IsYellowHits. Integer 0 - sin señales,
# el objeto no es mobile, desconocido o eliminado. Esta es una bandera compatible con el servidor, no un color.
# temas IDE y no cantidad HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede
# designar la protección de manera diferente.

SUB Main()
    # El argumento self elige claramente su carácter. state - sólo 1/0.
    # Esta es una bandera compatible con el servidor, no el color del tema IDE ni la cantidad de HP. Sin bandera
    # demuestra vulnerabilidad: el servidor puede indicar la protección de manera diferente.

    VAR state = UO.IsYellowHits('self')
    VAR hp = UO.GetHP('self')
    UO.Print('Yellow flag: ' + STR(state))
    UO.Print('Known HP: ' + STR(hp))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El argumento self elige claramente su carácter. state - sólo 1/0.
- Esta es una bandera compatible con el servidor, no el color del tema IDE ni la cantidad de HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede indicar la protección de manera diferente.

### Marque el mobile seleccionado

```vb
# Marque el mobile seleccionado
#
# Comprueba la bandera amarilla de la barra de salud mobile.
#
# Integer 1: el mobile cargado tiene el atributo IsYellowHits. Integer 0 - sin señales,
# el objeto no es mobile, desconocido o eliminado. Esta es una bandera compatible con el servidor, no un color.
# temas IDE y no cantidad HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede
# designar la protección de manera diferente.

SUB Main()
    # IsNpc excluye elementos y objetos desconocidos. target guarda un serial, no un enlace activo
    # al cambiante lasttarget.
    # El resultado se refiere al campo IsYellowHits. Los datos se actualizan solo después de recibirlos.
    # estado correspondiente por parte del cliente.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsYellowHits(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- IsNpc excluye elementos y objetos desconocidos. target almacena un serial, en lugar de un enlace activo a un lasttarget cambiante.
- El resultado se refiere al campo IsYellowHits. Los datos se actualizan solo después de que el cliente recibe el estado apropiado.

### Compara el estado antes y después de la pausa.

```vb
# Compara el estado antes y después de la pausa.
#
# Comprueba la bandera amarilla de la barra de salud mobile.
#
# Integer 1: el mobile cargado tiene el atributo IsYellowHits. Integer 0 - sin señales,
# el objeto no es mobile, desconocido o eliminado. Esta es una bandera compatible con el servidor, no un color.
# temas IDE y no cantidad HP. La ausencia de una bandera no prueba la vulnerabilidad: el servidor puede
# designar la protección de manera diferente.

SUB Main()
    # WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
    # Se comparan dos fotografías. Se pueden perder cambios intermedios y no es continuo.
    # suscripción a eventos del servidor.

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsYellowHits(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsYellowHits(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT(500): pausa en milisegundos. Después, se comprueba por separado que mobile todavía existe.
- Se comparan dos fotografías. Es posible que se pierdan los cambios intermedios y esta no es una suscripción continua a los eventos del servidor.

---

[ru](API-UO-IsYellowHits) · [en](API-UO-IsYellowHits-en) · [uk](API-UO-IsYellowHits-uk) · [de](API-UO-IsYellowHits-de) · [fr](API-UO-IsYellowHits-fr) · [it](API-UO-IsYellowHits-it) · [es](API-UO-IsYellowHits-es) · [zh-tw](API-UO-IsYellowHits-zh-tw) · [ja](API-UO-IsYellowHits-ja) · [ko](API-UO-IsYellowHits-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
