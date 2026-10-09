# UO.EmoteAction

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía el nombre de cadena de la acción/animación del personaje a GameActions.EmoteAction.

## Sintaxis exacta

```text
UO.EmoteAction(action:Any) -> Unit
```

## Parámetros

- `action` — Nombre de la acción, como bow o salute; convertido a String. El reconocimiento de acciones lo realiza GameActions.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Esta es una acción de personaje, no imprimir una frase en una revista. El comando no devuelve una confirmación del servidor y no espera la animación.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Envía el nombre de cadena de la acción/animación del personaje a GameActions.EmoteAction. En esta etapa se llama `EmoteAction`. Esta es una acción de personaje, no imprimir una frase en una revista. El comando no devuelve una confirmación del servidor y no espera la animación.

```csharp
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. EmoteAction

El método `EmoteAction` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void EmoteAction(string action) => Invoke(() => GameActions.EmoteAction(action ?? string.Empty));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `EmoteAction`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### arco

```vb
# arco
#
# Envía el nombre de cadena de la acción/animación del personaje a GameActions.EmoteAction.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Se pasa el nombre de acción bow.

    # Se pasa el nombre de acción bow.
    UO.EmoteAction('bow')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se pasa el nombre de acción bow.

### Saludos

```vb
# Saludos
#
# Envía el nombre de cadena de la acción/animación del personaje a GameActions.EmoteAction.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Se pasa el nombre de acción salute.

    # Se pasa el nombre de acción salute.
    UO.EmoteAction('salute')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se pasa el nombre de acción salute.

### Nombre de variable

```vb
# Nombre de variable
#
# Envía el nombre de cadena de la acción/animación del personaje a GameActions.EmoteAction.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La cadena action se pasa sin asignar un objetivo de objeto.

    # La cadena action se pasa sin asignar un objetivo de objeto.
    VAR action = 'bow'
    UO.EmoteAction(action)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La cadena action se pasa sin asignar un objetivo de objeto.

---

[ru](API-UO-EmoteAction) · [en](API-UO-EmoteAction-en) · [uk](API-UO-EmoteAction-uk) · [de](API-UO-EmoteAction-de) · [fr](API-UO-EmoteAction-fr) · [it](API-UO-EmoteAction-it) · [es](API-UO-EmoteAction-es) · [zh-tw](API-UO-EmoteAction-zh-tw) · [ja](API-UO-EmoteAction-ja) · [ko](API-UO-EmoteAction-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
