# UO.ClearShopList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina las reglas de compra y venta automática del perfil activo.

## Sintaxis exacta

```text
UO.ClearShopList() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Borra BackNewbieAutoBuyRules y BackNewbieAutoSellRules, deshabilita AutoBuy/AutoSell general, actualiza OptionsGump y guarda el perfil. La lista de botín no cambia; la ausencia de un perfil da una acción vacía.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina las reglas de compra y venta automática del perfil activo. En esta etapa se llama `ClearAutoShopRules`. Borra BackNewbieAutoBuyRules y BackNewbieAutoSellRules, desactiva AutoBuy/AutoSell general, actualiza OptionsGump y guarda el perfil. La lista de botín no cambia; la ausencia de un perfil da una acción vacía.

```csharp
case "clearshoplist":
                    bridge.ClearAutoShopRules(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearAutoShopRules

El método `ClearAutoShopRules` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearAutoShopRules() => Invoke(() =>
        {
            Profile profile = ProfileManager.CurrentProfile;
            if (profile == null) return;
            profile.BackNewbieAutoBuyRules.Clear();
            profile.BackNewbieAutoSellRules.Clear();
            profile.BackNewbieAutoBuyEnabled = false;
            profile.BackNewbieAutoSellEnabled = false;
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoBuy, false);
            UIManager.GetGump<OptionsGump>()?.SetBackNewbieAutomationEnabled(BackNewbieAutomationType.AutoSell, false);
            ProfileManager.SaveCurrentProfile();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearAutoShopRules`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Elimina las reglas de compra y venta automática del perfil activo.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimina las reglas de compra y venta automática del perfil activo.

    # Elimina las reglas de compra y venta automática del perfil activo.
    UO.ClearShopList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimina las reglas de compra y venta automática del perfil activo.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Elimina las reglas de compra y venta automática del perfil activo.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Eliminar la regla para comprar vendajes junto con el resto de reglas comerciales.

    # Eliminar la regla para comprar vendajes junto con el resto de reglas comerciales.
    UO.AutoBuy(0x0E21,-1,10)
    UO.ClearShopList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Eliminar la regla para comprar vendajes junto con el resto de reglas comerciales.

### Relimpieza

```vb
# Relimpieza
#
# Elimina las reglas de compra y venta automática del perfil activo.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearShopList()
    UO.ClearShopList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-ClearShopList) · [en](API-UO-ClearShopList-en) · [uk](API-UO-ClearShopList-uk) · [de](API-UO-ClearShopList-de) · [fr](API-UO-ClearShopList-fr) · [it](API-UO-ClearShopList-it) · [es](API-UO-ClearShopList-es) · [zh-tw](API-UO-ClearShopList-zh-tw) · [ja](API-UO-ClearShopList-ja) · [ko](API-UO-ClearShopList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
