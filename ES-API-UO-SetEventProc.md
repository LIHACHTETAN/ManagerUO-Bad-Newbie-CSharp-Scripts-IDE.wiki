[Українська](API-UO-SetEventProc) · [Русский](RU-API-UO-SetEventProc) · [English](EN-API-UO-SetEventProc) · [Deutsch](DE-API-UO-SetEventProc) · [Français](FR-API-UO-SetEventProc) · [Italiano](IT-API-UO-SetEventProc) · [Español](ES-API-UO-SetEventProc) · [繁體中文](ZH-TW-API-UO-SetEventProc) · [日本語](JA-API-UO-SetEventProc) · [한국어](KO-API-UO-SetEventProc)

# UO.SetEventProc

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetEventProc(object? arg0, object? arg1);
```

Designa un procedimiento que el cliente ejecutará cuando cambie un estado observado: por ejemplo, cuando se pierde salud, cambia maná o aparece un nuevo mobile. Le permite separar la reacción del ciclo principal. El registro en sí no ejecuta nada: el script principal debe permanecer activo; C#: puntos de control, WaitAsync y UO.Wait manejan eventos.

## Parámetros

- `Eventname`: una cadena con uno de cinco nombres: ChangeHitPoints, ChangeMana, ChangeStamina, Muerte, SeeNewPlayer. El caso no es importante; el prefijo ev es aceptable, por ejemplo evChangeMana. Se eliminan los espacios en blanco alrededor de los bordes. No existe un catálogo numérico de eventos; un nombre arbitrario no crea un nuevo evento.

## Valor devuelto

void - sin valor. Llame en una línea separada, sin resultado var = y sin comparación con true/1. Completar el registro no confirma que se haya encontrado, iniciado o que el servidor haya realizado alguna acción. Si el nombre del procedimiento no se encuentra en el evento, la llamada no se produce.

## Comportamiento

- Ambos argumentos son necesarios. La suscripción es recurrente: los nuevos cambios detectados provocan nuevos intentos de lanzamiento. En un script en ejecución, se asigna un controlador a un nombre de evento normalizado; el nuevo registro lo reemplaza y actualiza la instantánea inicial. SetEventProc(evento, "") se da de baja en el mismo script. Para una reacción única, utilice SetEvent(evento, true, false, "Handler").
- ChangeHitPoints compara el HP self actual con la instantánea anterior; desencadena tanto al perder como al recuperar la salud. ChangeMana y ChangeStamina reaccionan de manera similar en ambas direcciones. No se trata sólo de daño, consumo de maná o fatiga.
- La muerte se activa cuando se hace la transición vivo → muerto. Registrar un personaje ya muerto no llama inmediatamente al controlador; morir de nuevo después de la resurrección puede desencadenarlo nuevamente.
- SeeNewPlayer compara el conjunto de móviles descargados excluyendo 0 y self. El nombre no significa probar al jugador real: esto incluye a NPC y las criaturas. Uno o más serial nuevos por verificación provocan un intento de inicio. El regreso del mobile fallecido del conjunto cargado también puede considerarse una nueva aparición. ID no se pasa al controlador; los objetos necesarios deben encontrarse por separado.
- UO.Wait y WaitAsync dividen la espera en intervalos de hasta 25 ms y verifican si hay eventos después de cada uno; UO.Wait(0) también realiza la verificación. Se trata de sondear el estado disponible en lugar de interceptar cada paquete de red: es posible que se pierdan los cambios rápidos y las devoluciones entre comprobaciones. No hay un monitoreo constante en un ciclo de cálculo sin UO.Wait o después de que se haya completado el script principal.
- El nombre del controlador está preasociado con el delegado C# a través de RegisterRoutine. La devolución de llamada se ejecuta de forma asincrónica en esta sesión; una tarea no se superpone a sí misma. Una vez finalizado el guión principal, sus acciones adicionales están prohibidas.
- Una suscripción hace referencia a una instancia de un script en ejecución. Elimínelo en Main, que lo creó: el comando del mismo nombre dentro de un controlador iniciado por separado cambiará sus propias suscripciones. Dar de baja el registro no detiene un controlador que ya se está ejecutando. Utilice try/`finally` para una salida normal o un error manejable; Force Stop también detiene más sondeos de este script.
- Un nombre de evento desconocido que no esté vacío se rechaza con un mensaje del sistema al registrarse. Un nombre vacío no hace nada. La presencia de un controlador se comprueba sólo cuando se activa; Es mejor detectar un error en su nombre de antemano a través de SubExists y verificar el script en IDE.

En C# el controlador debe estar registrado explícitamente: RegisterRoutine("Handler", Handler). Los cambios en HP, maná y resistencia llegan a través de la cola de eventos nativa; Muerte y SeeNewPlayer se comparan con instantáneas del mundo local. Las suscripciones directas con argumentos están disponibles a través de SubscribeEvent("UO.JournalEntry", controlador) y nombres nativos similares. Todas las suscripciones se liberan cuando se completa o cancela esta ejecución.

## Archivos C# cargados

Además de los delegados locales, el administrador actual admite entradas C# cargadas explícitamente con una clave como Child.csx::Main. SubExists y FunRunning aceptan dicha clave; CallSub ejecuta el archivo sin Args y Exec("exec Child.csx::Main 'north gate' 42") pasa Args. La clave con espacios está entre comillas dentro de Exec. Se acepta un nombre corto único, un nombre ambiguo no selecciona un archivo aleatorio. El registro local tiene prioridad. El lanzamiento de un archivo obtiene su propio contexto y duración en el mundo/administrador actual; Los delegados locales pertenecen a la ejecución que los registró.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Supervise los cambios de estado durante 10 segundos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- ChangeHitPoints observa HP de su personaje. OnHealthChanged: nombre del método debajo/arriba de Principal en el mismo archivo cargado. UO.Wait maneja eventos; un segundo argumento vacío desactiva la repetición.
- El cuidador sólo avisa y no selecciona automáticamente el tratamiento. Al cambiar HP 60 → 50 → 70 se realizan dos reacciones; Este no es un contador de visitas.

```csharp
var registrationOnHealthChanged = RegisterRoutine("OnHealthChanged", OnHealthChanged);
UO.SetEventProc("ChangeHitPoints", "OnHealthChanged");
try
{
    for (int tick = (int)(1); tick <= 40; tick += (int)(1))
    {
        UO.Wait(250);
    }
}
finally
{
    UO.SetEventProc("ChangeHitPoints", "");
}

void OnHealthChanged()
{
    var hp = UO.HP();
    if (Truth(hp < 40))
    {
        UO.Print("Low health: " + Convert.ToString(hp) + ". Check healing or retreat.");
    }
    else
    {
        UO.Print("Health changed: " + Convert.ToString(hp));
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Monitorear el maná y la resistencia durante la preparación es una función del script.

**Parámetros y flujo de ejecución:**

- evChangeMana y ChangeMana son un evento. Hay dos suscripciones independientes y dos manejadores diferentes, no dos manejadores con el mismo nombre. Los umbrales 20 y 10 se pueden cambiar.
- La espera dura 5 segundos. También se detecta la recuperación de recursos, pero no emite una advertencia cuando el valor ya está por encima del umbral.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationOnManaChanged = RegisterRoutine("OnManaChanged", OnManaChanged);
    var registrationOnStaminaChanged = RegisterRoutine("OnStaminaChanged", OnStaminaChanged);
    UO.SetEventProc("evChangeMana", "OnManaChanged");
    UO.SetEventProc("ChangeStamina", "OnStaminaChanged");
    try
    {
        for (int tick = (int)(1); tick <= 20; tick += (int)(1))
        {
            UO.Wait(250);
        }
    }
    finally
    {
        UO.SetEventProc("ChangeMana", "");
        UO.SetEventProc("ChangeStamina", "");
    }

    return null;
}

void OnManaChanged()
{
    if (Truth(UO.Mana() < 20))
    {
        UO.Print("Mana below 20: postpone expensive spells");
    }
}

void OnStaminaChanged()
{
    if (Truth(UO.Stamina() < 10))
    {
        UO.Print("Stamina below 10: consider a movement break");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Observe nuevos móviles, luego deshabilite el monitoreo - clase de script

**Parámetros y flujo de ejecución:**

- SeeNewPlayer detecta la aparición de serial en el conjunto de móviles cargados, incluido NPC. Cargar cinco criaturas a la vez no garantiza cinco invocaciones.
- GetMobiles(): lectura separada del conjunto real, no ID del evento. Seleccionar un enemigo requiere condiciones explícitas; el ejemplo no ataca intencionalmente a nadie.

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
        var registrationOnMobileAppeared = RegisterRoutine("OnMobileAppeared", OnMobileAppeared);
        UO.SetEventProc("SeeNewPlayer", "OnMobileAppeared");
        try
        {
            UO.Wait(5000);
        }
        finally
        {
            UO.SetEventProc("SeeNewPlayer", "");
        }

        UO.Wait(1000);
        return null;
    }

    void OnMobileAppeared()
    {
        var mobiles = UO.GetMobiles();
        UO.Print("Loaded mobiles now: " + Convert.ToString(ArrayLength(mobiles)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```
