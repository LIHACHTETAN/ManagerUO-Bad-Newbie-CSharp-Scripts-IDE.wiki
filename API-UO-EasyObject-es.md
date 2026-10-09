# UO.EasyObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Almacena el nombre del objeto sin una consulta interactiva target.

## Sintaxis exacta

```text
UO.EasyObject(name:Any) -> Unit
UO.EasyObject(name:Any, object:Any) -> Unit
```

## Parámetros

- `name` — El nombre del registro es runtime Objects, que se convierte a String.
- `object` — Opcional serial/enlace. Sin él, GetLastObject se guarda.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- State.Objects.Set reemplaza la entrada del nombre. El formulario de un argumento utiliza el último objeto utilizado en lugar de LastTarget. Esta rama no comprueba por separado la presencia de un objeto en el mundo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteLegacyManualAlias

Almacena el nombre del objeto sin una consulta interactiva target. En esta etapa se llama `GetLastObject`. El estado de `Objects` es leído o cambiado. State.Objects.Set reemplaza la entrada del nombre. El formulario de un argumento utiliza el último objeto utilizado en lugar de LastTarget. Esta rama no comprueba por separado la presencia de un objeto en el mundo.

```csharp
case "easyobject":
                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));
                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. GetLastObject

El método `GetLastObject` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetLastObject() => Invoke(() => (int)_world.LastObject);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastObject`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Guardar último objeto

```vb
# Guardar último objeto
#
# Almacena el nombre del objeto sin una consulta interactiva target.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El nombre se le da al actual LastObject.

    # El nombre se le da al actual LastObject.
    UO.EasyObject('last-used')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El nombre se le da al actual LastObject.

### Sálvate a ti mismo

```vb
# Sálvate a ti mismo
#
# Almacena el nombre del objeto sin una consulta interactiva target.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La forma de dos argumentos conserva el serial pasado.

    # La forma de dos argumentos conserva el serial pasado.
    UO.EasyObject('me',UO.Self())
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La forma de dos argumentos conserva el serial pasado.

### Eliminar entrada temporal

```vb
# Eliminar entrada temporal
#
# Almacena el nombre del objeto sin una consulta interactiva target.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Forget elimina solo la asociación de nombre guardada.

    # Forget elimina solo la asociación de nombre guardada.
    UO.EasyObject('temporary',UO.Self())
    UO.Forget('temporary')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Forget elimina solo la asociación de nombre guardada.

---

[ru](API-UO-EasyObject) · [en](API-UO-EasyObject-en) · [uk](API-UO-EasyObject-uk) · [de](API-UO-EasyObject-de) · [fr](API-UO-EasyObject-fr) · [it](API-UO-EasyObject-it) · [es](API-UO-EasyObject-es) · [zh-tw](API-UO-EasyObject-zh-tw) · [ja](API-UO-EasyObject-ja) · [ko](API-UO-EasyObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
