# UO.ContainerOff

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Restablece el contenedor receptor designado runtime.

## Sintaxis exacta

```text
UO.ContainerOff() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Llama a UnsetReceivingContainer y escribe State.ReceivingContainer=0. Las siguientes operaciones Grab sin una asignación explícita utilizan la mochila, si hay una disponible. Los artículos no se mueven y la ventana del contenedor no se cierra.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. UnsetReceivingContainer

Restablece el contenedor receptor designado runtime. En esta etapa se llama `UnsetReceivingContainer`. Llama a UnsetReceivingContainer y escribe State.ReceivingContainer=0. Las siguientes operaciones Grab sin una asignación explícita utilizan la mochila, si hay una disponible. Los artículos no se mueven y la ventana del contenedor no se cierra.

```csharp
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `UnsetReceivingContainer`.

#### 2. UnsetReceivingContainer

El método `UnsetReceivingContainer` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `ReceivingContainer` es leído o cambiado.

```csharp
public void UnsetReceivingContainer() => State.ReceivingContainer = 0;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UnsetReceivingContainer`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Restablecer asignación

```vb
# Restablecer asignación
#
# Restablece el contenedor receptor designado runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El estado ReceivingContainer se convierte en 0.

    # El estado ReceivingContainer se convierte en 0.
    UO.ContainerOff()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El estado ReceivingContainer se convierte en 0.

### Restablecer después de la asignación

```vb
# Restablecer después de la asignación
#
# Restablece el contenedor receptor designado runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La asignación está borrada; la acción no mueve el contenido.

    # La asignación está borrada; la acción no mueve el contenido.
    UO.SetReceivingContainer('backpack')
    UO.ContainerOff()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La asignación está borrada; la acción no mueve el contenido.

### Reiniciar

```vb
# Reiniciar
#
# Restablece el contenedor receptor designado runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El estado nulo permite un reinicio repetido.

    # El estado nulo permite un reinicio repetido.
    UO.ContainerOff()
    UO.ContainerOff()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El estado nulo permite un reinicio repetido.

---

[ru](API-UO-ContainerOff) · [en](API-UO-ContainerOff-en) · [uk](API-UO-ContainerOff-uk) · [de](API-UO-ContainerOff-de) · [fr](API-UO-ContainerOff-fr) · [it](API-UO-ContainerOff-it) · [es](API-UO-ContainerOff-es) · [zh-tw](API-UO-ContainerOff-zh-tw) · [ja](API-UO-ContainerOff-ja) · [ko](API-UO-ContainerOff-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
