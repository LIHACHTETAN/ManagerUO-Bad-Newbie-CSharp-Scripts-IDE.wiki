[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# Estado de ejecución y ajustes del juego — 2

[Home](ES-Home) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings)

[1](ES-UO-Topic-gameplay-settings) · [2](ES-UO-Topic-gameplay-settings-Part-2) · [3](ES-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — retraso de las compras automáticas.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — compra automática.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — listas de reglas de compra.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — reglas de compra.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — bolsa de destino del botín.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — retraso de recogida del botín.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — recogida automática del botín.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — recogida desde el suelo.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — listas de reglas de botín.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — radio de recogida.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — reglas de botín.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — retraso de las ventas automáticas.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — venta automática.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — listas de reglas de venta.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — reglas de venta.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso de las compras automáticas.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso de las compras automáticas. milisegundos. El valor se limita a 0…65535. |

Sin parámetros. → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuydelay-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### Firmas de C#

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — compra automática.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.BackNewbieAutoBuyEnabled();
UO.Print("BackNewbieAutoBuyEnabled: " + current);
```

```csharp
UO.BackNewbieAutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.BackNewbieAutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautobuyenabled-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### Firmas de C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — listas de reglas de compra.

<a name="uo-backnewbieautobuylists-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### Valor devuelto

`GameplayRuleList[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuylists-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="uo-backnewbieautobuylists-fields"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Enabled` / `enabled` | `bool` | `true` activa la política indicada; `false` la desactiva. |


<a name="uo-backnewbieautobuylists-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
foreach (var list in UO.BackNewbieAutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoBuyLists().Length);
```

<a name="uo-backnewbieautobuylists-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### Firmas de C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — reglas de compra.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### Valor devuelto

`GameplayItemRule[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyrules-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="uo-backnewbieautobuyrules-fields"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Graphic` / `graphic` | `ushort` | Gráfico/tipo exacto del objeto, 0…65535, no su serial. |
| `Hue` / `hue` | `ushort` | Color exacto 0…65535 cuando AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true acepta cualquier color. |
| `Amount` / `amount` | `ushort` | 0 significa toda la pila disponible; en otro caso limita la cantidad. Para el vendedor cubre las líneas de esta regla dentro de una oferta. |
| `MaxPrice` / `max_price` | `uint` | Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín. |
| `MatchName` / `match_name` | `string` | Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre. |
| `Enabled` / `enabled` | `bool` | La regla se aplica solo con true y si su lista también tiene Enabled=true. |


<a name="uo-backnewbieautobuyrules-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.BackNewbieAutoBuyRules().Length);
```

<a name="uo-backnewbieautobuyrules-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### Firmas de C#

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — bolsa de destino del botín.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `uint` | Serial de un contenedor cargado; `0` representa la mochila actual. Establecer una bolsa desconocida o inadecuada no la hace accesible. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### Valor devuelto

`uint` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
uint current = UO.BackNewbieAutoLootBagSerial();
UO.Print("BackNewbieAutoLootBagSerial: " + current);
```

```csharp
UO.BackNewbieAutoLootBagSerial(0u);
uint configuredBag = UO.BackNewbieAutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="uo-backnewbieautolootbagserial-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso de recogida del botín.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso de recogida del botín. milisegundos. El valor se limita a 0…10000. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootdelay-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### Firmas de C#

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — recogida automática del botín.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootenabled-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.BackNewbieAutoLootEnabled();
UO.Print("BackNewbieAutoLootEnabled: " + current);
```

```csharp
UO.BackNewbieAutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.BackNewbieAutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautolootenabled-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### Firmas de C#

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — recogida desde el suelo.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootfromground-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.BackNewbieAutoLootFromGround();
UO.Print("BackNewbieAutoLootFromGround: " + current);
```

```csharp
UO.BackNewbieAutoLootFromGround(true);
UO.BackNewbieAutoLootRange(2);
UO.Print("Ground sources: " + UO.BackNewbieAutoLootFromGround());
```

<a name="uo-backnewbieautolootfromground-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### Firmas de C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — listas de reglas de botín.

<a name="uo-backnewbieautolootlists-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### Valor devuelto

`GameplayRuleList[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootlists-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="uo-backnewbieautolootlists-fields"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Enabled` / `enabled` | `bool` | `true` activa la política indicada; `false` la desactiva. |


<a name="uo-backnewbieautolootlists-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
foreach (var list in UO.BackNewbieAutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoLootLists().Length);
```

<a name="uo-backnewbieautolootlists-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — radio de recogida.

<a name="uo-backnewbieautolootrange-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | radio de recogida. casillas del mundo. El valor se limita a 0…30. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrange-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### Firmas de C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — reglas de botín.

<a name="uo-backnewbieautolootrules-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### Valor devuelto

`GameplayItemRule[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrules-behavior"></a>
### Comportamiento real

Un controlador de sesión independiente revisa objetos ya cargados y reglas activadas. Requiere un contenedor/cadáver accesible o recogida del suelo permitida, y una bolsa adecuada. Leer no carga contenido oculto; el servidor confirma el traslado. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="uo-backnewbieautolootrules-fields"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Graphic` / `graphic` | `ushort` | Gráfico/tipo exacto del objeto, 0…65535, no su serial. |
| `Hue` / `hue` | `ushort` | Color exacto 0…65535 cuando AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true acepta cualquier color. |
| `Amount` / `amount` | `ushort` | 0 significa toda la pila disponible; en otro caso limita la cantidad. Para el vendedor cubre las líneas de esta regla dentro de una oferta. |
| `MaxPrice` / `max_price` | `uint` | Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín. |
| `MatchName` / `match_name` | `string` | Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre. |
| `Enabled` / `enabled` | `bool` | La regla se aplica solo con true y si su lista también tiene Enabled=true. |


<a name="uo-backnewbieautolootrules-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.BackNewbieAutoLootRules().Length);
```

<a name="uo-backnewbieautolootrules-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### Firmas de C#

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — retraso de las ventas automáticas.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `int` | retraso de las ventas automáticas. milisegundos. El valor se limita a 0…65535. |

Sin parámetros. → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### Valor devuelto

`int` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselldelay-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### Firmas de C#

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — venta automática.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `bool` | `true` activa la política indicada; `false` la desactiva. |

Sin parámetros. → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### Valor devuelto

`bool` — El valor actual; leerlo no inicia una acción. El setter no devuelve un valor.

Valor inicial: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellenabled-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
bool current = UO.BackNewbieAutoSellEnabled();
UO.Print("BackNewbieAutoSellEnabled: " + current);
```

```csharp
UO.BackNewbieAutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.BackNewbieAutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="uo-backnewbieautosellenabled-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### Firmas de C#

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — listas de reglas de venta.

<a name="uo-backnewbieautoselllists-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### Valor devuelto

`GameplayRuleList[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselllists-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="uo-backnewbieautoselllists-fields"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `Id` / `id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Enabled` / `enabled` | `bool` | `true` activa la política indicada; `false` la desactiva. |


<a name="uo-backnewbieautoselllists-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
foreach (var list in UO.BackNewbieAutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.BackNewbieAutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.BackNewbieAutoSellLists().Length);
```

<a name="uo-backnewbieautoselllists-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### Firmas de C#

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### Finalidad

Leer sin argumentos; cambiar con un argumento — reglas de venta.

<a name="uo-backnewbieautosellrules-parameters"></a>
### Parámetros

| Parámetro | Tipo | Significado |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case. |

Sin parámetros. → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### Valor devuelto

`GameplayItemRule[]` — C# usa un array tipado: la lectura devuelve una copia independiente y la escritura reemplaza todo el array. Modificar solo el objeto devuelto no cambia la automatización. El chat recibe JSON con nombres de campos snake_case.

Valor inicial: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### Ámbito

El ajuste pertenece a la ejecución actual del script. Cada nuevo inicio copia una vez los valores independientes del motor/chat, no el Profile gráfico. Un setter del script no cambia la interfaz ni otros scripts que ya se ejecutan. Los objetos con nombre, tipos, conjuntos de equipo, listas Ignore y valores globales conservan deliberadamente su ámbito compartido documentado.

Una orden aislada del chat cambia el contexto persistente del motor. Las órdenes posteriores leen ese valor y las nuevas ejecuciones lo copian; las ya iniciadas conservan sus valores. La automatización del chat tiene un controlador propio que continúa después de volver de la orden. La automatización gráfica usa ajustes separados.

Consulte [estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellrules-behavior"></a>
### Comportamiento real

El controlador procesa una oferta real del vendedor recibida del servidor, aplica límites de cantidad/precio y envía solicitudes de compra/venta. Leer no abre el comercio. El retraso se programa después de la solicitud, no es Wait ni cambia un plazo existente. La automatización del script termina al finalizar su ejecución o detenerla con Stop. Mantenga la ejecución activa durante las acciones deseadas; un script que solo configura reglas y termina no deja un controlador en segundo plano.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Se procesan las reglas de todas las listas activadas (`Enabled=true`), con independencia de la lista mostrada por el editor gráfico. Se conserva la lista `default`; las referencias huérfanas se recuperan como listas desactivadas.

<a name="uo-backnewbieautosellrules-fields"></a>
### Campos del elemento

| C# / JSON | Tipo | Significado |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID de lista; inicialmente default. |
| `Name` / `name` | `string` | Etiqueta visible, no un filtro de nombre. |
| `Graphic` / `graphic` | `ushort` | Gráfico/tipo exacto del objeto, 0…65535, no su serial. |
| `Hue` / `hue` | `ushort` | Color exacto 0…65535 cuando AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true acepta cualquier color. |
| `Amount` / `amount` | `ushort` | 0 significa toda la pila disponible; en otro caso limita la cantidad. Para el vendedor cubre las líneas de esta regla dentro de una oferta. |
| `MaxPrice` / `max_price` | `uint` | Precio unitario máximo de la oferta del vendedor; 0 es ilimitado. No se usa para botín. |
| `MatchName` / `match_name` | `string` | Fragmento opcional del nombre sin distinguir mayúsculas; vacío acepta cualquier nombre. |
| `Enabled` / `enabled` | `bool` | La regla se aplica solo con true y si su lista también tiene Enabled=true. |


<a name="uo-backnewbieautosellrules-examples"></a>
### Ejemplos independientes

Sustituya los seriales o nombres de demostración antes de ejecutar. Cada bloque es un archivo `.csx` completo e independiente, sin envoltorios ocultos.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.BackNewbieAutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.BackNewbieAutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.BackNewbieAutoSellRules().Length);
```

<a name="uo-backnewbieautosellrules-chat"></a>
### En el chat

Use el prefijo actual del chat, inicialmente `,`. Separe los argumentos con espacios. Leer imprime el valor; escribir no produce salida. Bool acepta `true`/`false` o `1`/`0`. Ponga entre comillas las cadenas con espacios y el argumento JSON completo. C# y chat usan el mismo registro nativo.

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### Órdenes relacionadas

[Estado de ejecución y ajustes del juego](ES-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
