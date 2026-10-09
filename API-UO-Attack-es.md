# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Dirige una solicitud de ataque a un serial específico. Adecuado cuando el objetivo ya ha sido seleccionado por el usuario o encontrado por otro equipo; Aquí no existe una búsqueda independiente por ropa/distancia.

## Sintaxis exacta

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Parámetros

- `id` — Serial mobile: Integer, una cadena decimal/hex o un nombre de objeto que se puede resolver (por ejemplo, lasttarget o el nombre AddObject). Ni graphic/type ni el nombre de la clase. Argumento requerido; 0 no es una orden para detener la pelea. Para seleccionar un objetivo sin su ID, usa la búsqueda o el target en el juego.
- `ObjID` — Serial mobile: Integer, una cadena decimal/hex o un nombre de objeto que se puede resolver (por ejemplo, lasttarget o el nombre AddObject). Ni graphic/type ni el nombre de la clase. Argumento requerido; 0 no es una orden para detener la pelea. Para seleccionar un objetivo sin su ID, usa la búsqueda o el target en el juego.

## Devuelve

Unit: sin valor. Escriba UO.Attack(enemy) en una línea separada, no VAR result=UO.Attack(...). Finalizar una llamada no confirma el impacto, el daño o la aceptación del servidor.

## Comportamiento

- El desafío en sí no derriba a muertos, distantes, self, aliados, serial vacíos ni elementos. Verifique el objetivo seleccionado; preferiblemente filtrado mobile de GetMobiles/FindMan.
- Se utiliza el estándar GameActions.Attack: puede haber dudas sobre un ataque criminal con EnabledCriminalActionQuery. En funcionamiento normal, LastAttack/NewTargetSystemSerial se actualiza y se envía un paquete de solicitud de ataque.
- El comando no activa WarMode por separado, no hace doble clic con el mouse, no traza una ruta ni inicia un ciclo de ataques repetidos. El manejo del modo de combate y los combates posteriores dependen del servidor.
- Puede producirse un error de resolución para una cadena con un nombre de objeto desconocido. La prueba Exists prueba la presencia del objeto, pero no que sea mobile; GetMobiles produce exactamente mobiles.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. Attack

El formato de cadena resuelve el nombre en serial; numérico envía ID al cliente.

No hay valor de retorno.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

Llama a GameActions.Attack en el hilo del juego.

Se aplican la confirmación penal estándar y el envío de solicitudes.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

El usuario apuntar, clasificar y seleccionar equipos no son parte de este comando.


## Ejemplos

### Ataca al último objetivo vivo seleccionado después de comprobar

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # Buscamos este ID entre los vivos visibles mobiles, resuelto por notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- lasttarget puede ser un objeto o un personaje amistoso. La lista allowed excluye estos casos; Attack se llama como máximo una vez.

### Primero encuentra Enemy, luego ataca a la altura disponible.

```vb
SUB Main()
    # FindMan: estado=5, radio=6, nearest=true, maxZ=4, cualquier body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindMan devuelve serial y no ataca. La verificación IsDead se agregó por separado porque FindMan no tiene aliveOnly.

### Objetivo más cercano con verificación de geometría separada

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # Los siete argumentos CheckLOS: desde, hasta, número de tarjeta.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- GetMobiles ya está ordenado por nearest=true. Si hay una pared delante del primer objetivo, se comprueba el siguiente; la presencia de visibleOnly no reemplaza por sí sola a CheckLOS. La verificación del servidor puede variar.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
