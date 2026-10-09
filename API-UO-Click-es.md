# UO.Click

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía un solo clic sobre un objeto a través de GameActions.SingleClick.

## Sintaxis exacta

```text
UO.Click(name:Any) -> Unit
```

## Parámetros

- `name` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Click resuelve el enlace a través de ObjectChecked. ClickOnObject primero usa Arg para serial y llama a Click(int). Esta es una solicitud de firma/información del artículo, no de DoubleClick ni del uso del artículo. La respuesta del servidor llega de forma asincrónica.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Click

Envía un solo clic sobre un objeto a través de GameActions.SingleClick. Click resuelve el enlace a través de ObjectChecked. ClickOnObject primero usa Arg para serial y llama a Click(int). Esta es una solicitud de firma/información del artículo, no de DoubleClick ni del uso del artículo. La respuesta del servidor llega de forma asincrónica.

```csharp
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Click`.

#### 2. Click

El método `Click` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `Click`.

```csharp
public void Click(int id) => bridge.Click(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Click`.

#### 3. Click

El método `Click` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void Click(int id) => Invoke(() => GameActions.SingleClick(_world, (uint)id));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Click`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Haz clic en el personaje

```vb
# Haz clic en el personaje
#
# Envía un solo clic sobre un objeto a través de GameActions.SingleClick.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Un solo clic se envía a self.

    # Un solo clic se envía a self.
    UO.Click('self')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un solo clic se envía a self.

### Haga clic en el último objetivo

```vb
# Haga clic en el último objetivo
#
# Envía un solo clic sobre un objeto a través de GameActions.SingleClick.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Antes de enviar, se comprueba la existencia local del objetivo.

    # Antes de enviar, se comprueba la existencia local del objetivo.
    VAR target = UO.LastTarget()
    IF UO.Exists(target) THEN
        UO.Click(target)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Antes de enviar, se comprueba la existencia local del objetivo.

### Haga clic en la mochila

```vb
# Haga clic en la mochila
#
# Envía un solo clic sobre un objeto a través de GameActions.SingleClick.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.

    # Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.
    VAR bag = UO.Backpack()
    IF bag <> 0 THEN
        UO.Click(bag)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un solo clic en una mochila no la abre como si se hiciera doble clic en ella.

---

[ru](API-UO-Click) · [en](API-UO-Click-en) · [uk](API-UO-Click-uk) · [de](API-UO-Click-de) · [fr](API-UO-Click-fr) · [it](API-UO-Click-it) · [es](API-UO-Click-es) · [zh-tw](API-UO-Click-zh-tw) · [ja](API-UO-Click-ja) · [ko](API-UO-Click-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
