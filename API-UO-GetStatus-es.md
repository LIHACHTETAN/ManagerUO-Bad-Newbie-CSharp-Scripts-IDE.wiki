# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía una solicitud de estado del servidor al mobile especificado.

## Sintaxis exacta

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## Parámetros

- `id` — Objeto Serial o nombre admitido self/backpack/lasttarget/objeto guardado; runtime permite cadenas numéricas y cadenas 0x.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- El formulario String resuelve el nombre mediante GetObject; El formulario Integer transfiere serial directamente. Bridge llama a GameActions.RequestMobileStatus(world,serial,true). El comando no devuelve datos y no espera una respuesta. Lea GetHP/GetMaxHP y otros getters por separado después de la actualización mundial.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetStatus

Envía una solicitud de estado del servidor al mobile especificado. El formulario String resuelve el nombre mediante GetObject; El formulario Integer transfiere serial directamente. Bridge llama a GameActions.RequestMobileStatus(world,serial,true). El comando no devuelve datos y no espera una respuesta. Lea GetHP/GetMaxHP y otros getters por separado después de la actualización mundial.

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetStatus`.

#### 2. GetStatus

El método `GetStatus` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetStatus`.

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetStatus`.

#### 3. GetStatus

El método `GetStatus` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetStatus`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Solicita tu estado

```vb
# Solicita tu estado
#
# Envía una solicitud de estado del servidor al mobile especificado.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Se envía una solicitud de estado sin esperar respuesta.

    # Se envía una solicitud de estado sin esperar respuesta.
    UO.GetStatus('self')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se envía una solicitud de estado sin esperar respuesta.

### Solicitud de serial

```vb
# Solicitud de serial
#
# Envía una solicitud de estado del servidor al mobile especificado.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El formulario Integer envía la misma solicitud.

    # El formulario Integer envía la misma solicitud.
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El formulario Integer envía la misma solicitud.

### Leer después de un descanso

```vb
# Leer después de un descanso
#
# Envía una solicitud de estado del servidor al mobile especificado.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Una pausa no garantiza una nueva respuesta; getters devuelve el modelo local actual.

    # Una pausa no garantiza una nueva respuesta; getters devuelve el modelo local actual.
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una pausa no garantiza una nueva respuesta; getters devuelve el modelo local actual.

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
