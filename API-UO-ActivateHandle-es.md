# UO.ActivateHandle

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía a Windows/SDL una solicitud para traer la ventana del cliente actual al frente. No hay argumentos ni resultados. Este es un comando de ventana, no un elemento, habilidad o aplicación de destino; El enfoque real depende del sistema de ventanas.

## Sintaxis exacta

```text
UO.ActivateHandle() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

`Unit`. La llamada sólo solicita la activación de la ventana; no reconoce que el sistema de ventanas lo puso en primer plano.

## Comportamiento

- El cliente abre la ventana de vista del juego a través de SDL. El comando no envía un paquete de juego ni realiza una acción en el mundo. Una ventana minimizada o las limitaciones del sistema de ventanas pueden impedir el enfoque real.
- RequireGameView requiere Client.Game. Si la ventana de gráficos ClassicUO no está abierta, bridge descarta InvalidOperationException. SDL_RaiseWindow solicita abrir una ventana existente; La decisión sobre el enfoque se deja en manos del sistema de ventanas.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ActivateHandle

Envía a Windows/SDL una solicitud para traer la ventana del cliente actual al frente. No hay argumentos ni resultados. Este es un comando de ventana, no un elemento, habilidad o aplicación de destino; El enfoque real depende del sistema de ventanas. En esta etapa se llama `ActivateHandle`. El cliente abre la ventana de vista del juego a través de SDL. El comando no envía un paquete de juego ni realiza una acción en el mundo. Una ventana minimizada o las limitaciones del sistema de ventanas pueden impedir el enfoque real.

```csharp
public void ActivateHandle() => bridge.ActivateHandle();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ActivateHandle`.

#### 2. ActivateHandle

El método `ActivateHandle` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ActivateHandle() => Invoke(() => SDL3.SDL.SDL_RaiseWindow(RequireGameView("ActivateHandle").Window.Handle));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ActivateHandle`.

#### 3. RequireGameView

RequireGameView requiere Client.Game. Si la ventana de gráficos ClassicUO no está abierta, bridge descarta InvalidOperationException. SDL_RaiseWindow solicita abrir una ventana existente; La decisión sobre el enfoque se deja en manos del sistema de ventanas.

```csharp
private static GameController RequireGameView(string command) => Client.Game
            ?? throw new InvalidOperationException(command + " requires an open graphical ClassicUO window. Open it in Manager.");
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequireGameView`.

Resultado del comando externo: `Unit`. La llamada sólo solicita la activación de la ventana; no reconoce que el sistema de ventanas lo puso en primer plano.


## Ejemplos

### Solicite que la ventana del cliente pase a primer plano.

```vb
# Solicite que la ventana del cliente pase a primer plano.
#
# Envía a Windows/SDL una solicitud para traer la ventana del cliente actual al frente. No hay
# argumentos ni resultados. Este es un comando de ventana, no un elemento, habilidad o
# aplicación de destino; El enfoque real depende del sistema de ventanas.
#
# `Unit`. La llamada sólo solicita la activación de la ventana; no reconoce que el sistema de
# ventanas lo puso en primer plano.

SUB Main()
    # Solicite que la ventana del cliente pase a primer plano.

    # Solicite que la ventana del cliente pase a primer plano.
    UO.ActivateHandle()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Solicite que la ventana del cliente pase a primer plano.

### No solicites el foco de la ventana antes de conectarte al juego.

```vb
# No solicites el foco de la ventana antes de conectarte al juego.
#
# Envía a Windows/SDL una solicitud para traer la ventana del cliente actual al frente. No hay
# argumentos ni resultados. Este es un comando de ventana, no un elemento, habilidad o
# aplicación de destino; El enfoque real depende del sistema de ventanas.
#
# `Unit`. La llamada sólo solicita la activación de la ventana; no reconoce que el sistema de
# ventanas lo puso en primer plano.

SUB Main()
    # No solicites el foco de la ventana antes de conectarte al juego.

    # No solicites el foco de la ventana antes de conectarte al juego.
    IF UO.Connected THEN
        UO.ActivateHandle()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No solicites el foco de la ventana antes de conectarte al juego.

### Envuelva la acción de la ventana en un procedimiento reutilizable.

```vb
# Envuelva la acción de la ventana en un procedimiento reutilizable.
#
# Envía a Windows/SDL una solicitud para traer la ventana del cliente actual al frente. No hay
# argumentos ni resultados. Este es un comando de ventana, no un elemento, habilidad o
# aplicación de destino; El enfoque real depende del sistema de ventanas.
#
# `Unit`. La llamada sólo solicita la activación de la ventana; no reconoce que el sistema de
# ventanas lo puso en primer plano.

SUB RunAction()
    # Envuelva la acción de la ventana en un procedimiento reutilizable.
    UO.ActivateHandle()
END SUB

SUB Main()
    # Envuelva la acción de la ventana en un procedimiento reutilizable.
    # Ejecutar la solicitud a través de un procedimiento auxiliar.

    # Ejecutar la solicitud a través de un procedimiento auxiliar.
    RunAction()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Envuelva la acción de la ventana en un procedimiento reutilizable.
- Ejecutar la solicitud a través de un procedimiento auxiliar.

---

[ru](API-UO-ActivateHandle) · [en](API-UO-ActivateHandle-en) · [uk](API-UO-ActivateHandle-uk) · [de](API-UO-ActivateHandle-de) · [fr](API-UO-ActivateHandle-fr) · [it](API-UO-ActivateHandle-it) · [es](API-UO-ActivateHandle-es) · [zh-tw](API-UO-ActivateHandle-zh-tw) · [ja](API-UO-ActivateHandle-ja) · [ko](API-UO-ActivateHandle-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
