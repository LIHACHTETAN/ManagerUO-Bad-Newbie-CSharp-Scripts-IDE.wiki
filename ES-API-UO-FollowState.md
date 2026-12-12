[Українська](API-UO-FollowState) · [Русский](RU-API-UO-FollowState) · [English](EN-API-UO-FollowState) · [Deutsch](DE-API-UO-FollowState) · [Français](FR-API-UO-FollowState) · [Italiano](IT-API-UO-FollowState) · [Español](ES-API-UO-FollowState) · [繁體中文](ZH-TW-API-UO-FollowState) · [日本語](JA-API-UO-FollowState) · [한국어](KO-API-UO-FollowState)

# UO.FollowState

[Funciones internas y código fuente](ES-Runtime-Movement-Internals#follow-state)

[UO API](ES-Runtime-API-Alphabetical-Index) · [UO.Follow](ES-UO-Topic-movement#uo-follow)

Devuelve el estado de la ruta Follow que pertenece a la ejecución actual del script.

## Firma de C#

```csharp
int UO.FollowState();
```

## Parámetros

Este comando no requiere parámetros.

## Valor devuelto

- `0` — La ejecución actual del script no tiene ninguna ruta Follow activa.
- `1` — Follow está activo. El motor puede estar calculando la ruta o esperando a que avance el personaje.
- `2` — El motor está rodeando un obstáculo invisible en la ruta Follow actual.

El recálculo tras 2 segundos en los que se puede enviar un paso sin que ninguno entre en la cola de salida mantiene el estado `1`. El estado `2` indica un desvío para rodear un obstáculo invisible.

El comando solo lee el estado de la ejecución actual del script. Si devuelve 0, comprueba la posición del personaje para confirmar la llegada.

## Scripts C# independientes

Puedes guardar cada uno de los dos primeros ejemplos en un archivo `.csx` independiente y ejecutarlo en el IDE.

### 1. Mostrar el estado actual

```csharp
UO.Print("FollowState = " + UO.FollowState());
```

### 2. Iniciar una ruta y consultar su estado

Inicia Follow una sola vez para el destino. Usa UO.FollowState() para observar la ruta, incluso durante un desvío para rodear un obstáculo invisible.

```csharp
if (UO.Follow(1430, 1660, "all", 1, false) == 0)
{
    UO.Print("La solicitud de Follow fue rechazada.");
    return;
}

int previous = 0;
for (int state = UO.FollowState(); state != 0; state = UO.FollowState())
{
    if (state == 2 && previous != 2)
        UO.Print("Desvío activo para rodear un obstáculo invisible.");

    previous = state;
    UO.Wait(100);
}

UO.Print("Follow ha terminado. Comprueba la posición para confirmar la llegada.");
```

### 3. Detener Follow y consultar su estado

Llama a UO.Follow(0) para detener Follow y consulta el estado con UO.FollowState().

```csharp
if (UO.FollowState() != 0)
    UO.Follow(0);
```

## Comandos relacionados

- [UO.Follow](ES-UO-Topic-movement#uo-follow)

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

Extracto del código fuente `InjectionApiUO.cs`.

```csharp INTERNALIMPLEMENTATION
            metadata.Add(new NativeSubrutineDefinition("UO.FollowState", 0,
                _ => new InjectionValue(bridge is IApiFollowStateBridge follow ? follow.FollowState() : 0),
                Array.Empty<string>(),
                new[] { "BRIDGE CONTRACT -> IApiFollowStateBridge.FollowState",
                    "RESULT -> 0 if no owned follow is active, 1 while active, 2 during hidden obstacle recovery" },
                InjectionValueKind.Integer));
```

- **Llama o utiliza** · [`ClassicUOInjectionApiBridge.FollowState`](ES-Runtime-Movement-Internals#follow-bridge) → [`BadNewbieInjectionManager.GetFollowState`](ES-Runtime-Movement-Internals#follow-manager) → [`NativeFollowController.GetState`](ES-Runtime-Movement-Internals#follow-state)

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
