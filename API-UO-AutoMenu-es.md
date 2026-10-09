# UO.AutoMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Registra un menu hook permanente: cuando aparece un menú del servidor con una firma adecuada, el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de forma síncrona.

## Sintaxis exacta

```text
UO.AutoMenu(prompt:Any, choice:Any) -> Unit
```

## Parámetros

- `prompt` — subcadena del título del menú del servidor.
- `choice` — subcadena de la firma del elemento del menú.

## Devuelve

`Unit`. La llamada solo registra hook y no informa si se encontró el menú o si el elemento se seleccionó correctamente.

## Comportamiento

- Cada vez que se actualiza el cliente, hook busca un menú del servidor que aún no se ha cerrado y cuyo título contiene `prompt`. Si se encuentra un elemento cuya firma contiene `choice`, el cliente lo selecciona. Hook permanece registrado después de la selección, por lo que funcionará en menús coincidentes posteriores. Puede eliminar hooks a través de `UO.CancelMenu()`.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Registra un menu hook permanente: cuando aparece un menú del servidor con una firma adecuada, el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de forma síncrona. En esta etapa se llama `AddMenuHook`. Cada vez que se actualiza el cliente, hook busca un menú del servidor que aún no se ha cerrado y cuyo título contiene `prompt`. Si se encuentra un elemento cuya firma contiene `choice`, el cliente lo selecciona. Hook permanece registrado después de la selección, por lo que funcionará en menús adecuados posteriores. Puede eliminar hooks a través de `UO.CancelMenu()`.

```csharp
case "automenu":
                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. AddMenuHook

El método `AddMenuHook` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `AddMenuHook`.

```csharp
public void AddMenuHook(string caption, string item, bool persistent) => Invoke(() => _manager.AddMenuHook(caption, item, persistent));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AddMenuHook`.

Resultado del comando externo: `Unit`. La llamada solo registra hook y no informa si se encontró el menú o si el elemento se seleccionó correctamente.


## Ejemplos

### Espere un menú con el título "Choose material" y seleccione el elemento con el texto "Copper".

```vb
# Espere un menú con el título "Choose material" y seleccione el elemento con el texto "Copper".
#
# Registra un menu hook permanente: cuando aparece un menú del servidor con una firma adecuada,
# el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de
# forma síncrona.
#
# `Unit`. La llamada solo registra hook y no informa si se encontró el menú o si el elemento se
# seleccionó correctamente.

SUB Main()
    # Espere un menú con el título "Choose material" y seleccione el elemento con el texto "Copper".

    # Espere un menú con el título "Choose material" y seleccione el elemento con el texto "Copper".
    UO.AutoMenu('Choose material', 'Copper')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Espere un menú con el título "Choose material" y seleccione el elemento con el texto "Copper".

### Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; hook también se aplica a los menús coincidentes posteriores.

```vb
# Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; hook también se
# aplica a los menús coincidentes posteriores.
#
# Registra un menu hook permanente: cuando aparece un menú del servidor con una firma adecuada,
# el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de
# forma síncrona.
#
# `Unit`. La llamada solo registra hook y no informa si se encontró el menú o si el elemento se
# seleccionó correctamente.

SUB Main()
    # Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; hook también se
    # aplica a los menús coincidentes posteriores.

    # Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; hook también se aplica a los menús coincidentes posteriores.
    VAR menuCaption = 'choose color'
    VAR itemCaption = 'blue'
    UO.AutoMenu(menuCaption, itemCaption)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las subcadenas se comparan sin distinguir entre mayúsculas y minúsculas; hook también se aplica a los menús coincidentes posteriores.

### Registre hook mientras dure esta tarea y luego elimine todos los hooks de este cliente.

```vb
# Registre hook mientras dure esta tarea y luego elimine todos los hooks de este cliente.
#
# Registra un menu hook permanente: cuando aparece un menú del servidor con una firma adecuada,
# el cliente selecciona el elemento apropiado. La llamada no abre el menú y no lo espera de
# forma síncrona.
#
# `Unit`. La llamada solo registra hook y no informa si se encontró el menú o si el elemento se
# seleccionó correctamente.

SUB Main()
    # Registre hook mientras dure esta tarea y luego elimine todos los hooks de este cliente.
    # Se pueden realizar otras acciones del script antes de que aparezca el menú.

    # Registre hook mientras dure esta tarea y luego elimine todos los hooks de este cliente.
    UO.AutoMenu('Choose material', 'Iron')
    # Se pueden realizar otras acciones del script antes de que aparezca el menú.
    UO.CancelMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Registre hook mientras dure esta tarea y luego elimine todos los hooks de este cliente.
- Se pueden realizar otras acciones del script antes de que aparezca el menú.

---

[ru](API-UO-AutoMenu) · [en](API-UO-AutoMenu-en) · [uk](API-UO-AutoMenu-uk) · [de](API-UO-AutoMenu-de) · [fr](API-UO-AutoMenu-fr) · [it](API-UO-AutoMenu-it) · [es](API-UO-AutoMenu-es) · [zh-tw](API-UO-AutoMenu-zh-tw) · [ja](API-UO-AutoMenu-ja) · [ko](API-UO-AutoMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
