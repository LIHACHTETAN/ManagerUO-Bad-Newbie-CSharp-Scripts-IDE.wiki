# Compra y venta: propietarios de reglas y ofertas del vendedor

[Українська](Shop-Lists) · [English](EN-Shop-Lists) · [Русский](RU-Shop-Lists) · [Deutsch](DE-Shop-Lists) · [Français](FR-Shop-Lists) · [Italiano](IT-Shop-Lists) · [Español](ES-Shop-Lists) · [繁體中文](ZH-TW-Shop-Lists) · [日本語](JA-Shop-Lists) · [한국어](KO-Shop-Lists)

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

La automatización del script funciona mientras su ejecución está activa; finalizar o Stop retira su controlador. En el ejemplo, 5000 es la espera en milisegundos durante la cual abre manualmente la oferta del PNJ deseado. Configurar una regla no abre el comercio ni confirma una transacción.

Crea, actualiza o elimina una regla en la lista default de esta ejecución. Una regla nueva se activa, pero una lista desactivada no se activa automáticamente. El perfil gráfico no cambia.

-1 o 65535 indica cualquier color;0 indica sin teñir. Use 0…65534 para un color exacto.

Límite positivo de unidades por oferta, como máximo 65535. Cero o un valor negativo elimina la regla, a diferencia de Amount=0 en el DTO tipado. No es una cantidad objetivo en la mochila.

Vacía las reglas de compra/venta de este propietario y desactiva ambas automatizaciones. Mantiene las definiciones de listas y reglas de botín. No cancela solicitudes ya enviadas al servidor.

Valor inicial: Buy/Sell `color=-1`, `quantity=1`; Buy `maxPrice=0`, `name=""`.

C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

## Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

### reglas de compra

```csharp
UO.BackNewbieAutoBuyRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoBuyLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

### reglas de venta

```csharp
UO.BackNewbieAutoSellRules(Array.Empty<global::ClassicUO.CSharp.GameplayItemRule>());
UO.BackNewbieAutoSellLists(new[] { new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true } });
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
```

### UO.GetShopList

```csharp
foreach (string row in UO.GetShopList())
    UO.Print(row);
```

[UO.AutoBuy](ES-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](ES-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](ES-UO-Topic-shops-vendors#uoautosell) · [UO.Buy](ES-UO-Topic-shops-vendors#uobuy) · [UO.Sell](ES-UO-Topic-shops-vendors#uosell) · [UO.ClearShopList](ES-UO-Topic-shops-vendors#uoclearshoplist) · [UO.GetShopList](ES-UO-Topic-shops-vendors#uogetshoplist) · [UO.SendShopReply](ES-UO-Topic-shops-vendors#uosendshopreply)
