[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Attack(object? arg0);
```

Dirige una solicitud de ataque a un serial específico. Adecuado cuando el objetivo ya ha sido seleccionado por el usuario o encontrado por otro equipo; Aquí no existe una búsqueda independiente por ropa/distancia.

## Parámetros

- `id` — Serie mobile: int, cadena decimal/hexadecimal o nombre de objeto resoluble (por ejemplo, lasttarget o nombre AddObject). No graphic/type ni el nombre de la clase. Argumento requerido; 0 no es una orden para detener la pelea. Para seleccionar un objetivo sin su ID utilice el objetivo de búsqueda o de juego.
- `ObjID` — Serie mobile: int, cadena decimal/hexadecimal o nombre de objeto resoluble (por ejemplo, lasttarget o nombre AddObject). No graphic/type ni el nombre de la clase. Argumento requerido; 0 no es una orden para detener la pelea. Para seleccionar un objetivo sin su ID utilice el objetivo de búsqueda o de juego.

## Valor devuelto

void - sin valor. Escriba UO.Attack(enemy) en una línea separada, no var resultado=UO.Attack(...). Finalizar una llamada no confirma un acierto, daño o aceptación del servidor.

## Comportamiento

- El desafío en sí no derriba a muertos, distantes, self, aliados, serial vacíos ni elementos. Verifique el objetivo seleccionado; preferiblemente filtrado mobile de GetMobiles/FindMan.
- Se utiliza el estándar GameActions.Attack: es posible un ataque criminal con EnabledCriminalActionQuery. En progreso normal, LastAttack/NewTargetSystemSerial se actualizan y se envía un paquete de solicitud de ataque.
- El comando no activa WarMode, no hace doble clic, no calcula una ruta y no inicia un ciclo de ataques repetidos. El modo de combate y el combate posterior dependen del servidor.
- Puede producirse un error de resolución para una cadena con un nombre de objeto desconocido. La prueba Exists prueba la presencia de un objeto, pero no que sea mobile; GetMobiles lo dan los móviles.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Ataca el último objetivo vivo seleccionado después de comprobarlo: guión directo

**Parámetros y flujo de ejecución:**

- lasttarget puede ser un objeto o un personaje amistoso. La lista de permitidos excluye estos casos; Attack se llama como máximo una vez.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Encuentra al enemigo primero, luego ataca cuando la altitud esté disponible - función de script

**Parámetros y flujo de ejecución:**

- FindMan devuelve serial y no ataca. La verificación IsDead se agrega por separado porque FindMan no tiene aliveOnly.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Objetivo más cercano con verificación de geometría separada: clase de escenario

**Parámetros y flujo de ejecución:**

- GetMobiles ya está ordenado por el =true más cercano. Si hay una pared delante del primer objetivo, se comprueba el siguiente; la presencia de visibleOnly no reemplaza por sí sola a CheckLOS. La verificación del servidor puede variar.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
