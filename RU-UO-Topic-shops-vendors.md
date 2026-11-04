[Українська](UO-Topic-shops-vendors) · [Русский](RU-UO-Topic-shops-vendors) · [English](EN-UO-Topic-shops-vendors) · [Deutsch](DE-UO-Topic-shops-vendors) · [Français](FR-UO-Topic-shops-vendors) · [Italiano](IT-UO-Topic-shops-vendors) · [Español](ES-UO-Topic-shops-vendors) · [繁體中文](ZH-TW-UO-Topic-shops-vendors) · [日本語](JA-UO-Topic-shops-vendors) · [한국어](KO-UO-Topic-shops-vendors)

# Магазины и продавцы

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Покупка, продажа, списки магазина, задержки и цены личного торговца. AllPrice и MassPriceMove используют type предмета там, где это указано в их параметрах.

## Покупка и продажа: порядок действий

[Открыть полный каталог и примеры](RU-Shop-Lists)

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Buy | [UO.Buy](RU-UO-Topic-shops-vendors#uobuy) |
| Sell | [UO.Sell](RU-UO-Topic-shops-vendors#uosell) |
| AutoBuy | [UO.AutoBuy](RU-UO-Topic-shops-vendors#uoautobuy) |
| AutoSell | [UO.AutoSell](RU-UO-Topic-shops-vendors#uoautosell) |
| Shop List | [UO.GetShopList](RU-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](RU-UO-Topic-shops-vendors#uoclearshoplist) · [UO.Shop](RU-UO-Topic-shops-vendors#uoshop) |
| Prices | [UO.GetPrice](RU-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](RU-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](RU-UO-Topic-shops-vendors#uomasspricemove-1) |
| VendorMenu | [UO.VendorMenu](RU-UO-Topic-shops-vendors#uovendormenu) |
| SendShopReply | [UO.SendShopReply](RU-UO-Topic-shops-vendors#uosendshopreply) |

<a id="все-команды-темы"></a>
## Все команды темы

### Покупка/Продажа

[UO.Buy](RU-UO-Topic-shops-vendors#uobuy) · [UO.Sell](RU-UO-Topic-shops-vendors#uosell) · [UO.AutoBuy](RU-UO-Topic-shops-vendors#uoautobuy) · [UO.AutoBuyEx](RU-UO-Topic-shops-vendors#uoautobuyex) · [UO.AutoSell](RU-UO-Topic-shops-vendors#uoautosell) · [UO.Shop](RU-UO-Topic-shops-vendors#uoshop) · [UO.GetShopList](RU-UO-Topic-shops-vendors#uogetshoplist) · [UO.ClearShopList](RU-UO-Topic-shops-vendors#uoclearshoplist) · [UO.VendorMenu](RU-UO-Topic-shops-vendors#uovendormenu) · [UO.SendShopReply](RU-UO-Topic-shops-vendors#uosendshopreply)

### Цены

[UO.GetPrice](RU-UO-Topic-shops-vendors#uogetprice) · [UO.AllPrice](RU-UO-Topic-shops-vendors#uoallprice-1) · [UO.MassPriceMove](RU-UO-Topic-shops-vendors#uomasspricemove-1)

### Задержки

[UO.GetAutoBuyDelay](RU-UO-Topic-shops-vendors#uogetautobuydelay) · [UO.GetAutoSellDelay](RU-UO-Topic-shops-vendors#uogetautoselldelay) · [UO.SetAutoBuyDelay](RU-UO-Topic-shops-vendors#uosetautobuydelay) · [UO.SetAutoSellDelay](RU-UO-Topic-shops-vendors#uosetautoselldelay)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.AllPrice

[Параметры, результат и все сценарии](RU-UO-Topic-shops-vendors#uoallprice-1)

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

### UO.MassPriceMove

[Параметры, результат и все сценарии](RU-UO-Topic-shops-vendors#uomasspricemove-1)

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

## Полное описание команд

---

<a name="uo-allprice"></a>
## UO.AllPrice

[Українська](UO-Topic-shops-vendors#uoallprice-1) · [Русский](RU-UO-Topic-shops-vendors#uoallprice-1) · [English](EN-UO-Topic-shops-vendors#uoallprice-1) · [Deutsch](DE-UO-Topic-shops-vendors#uoallprice-1) · [Français](FR-UO-Topic-shops-vendors#uoallprice-1) · [Italiano](IT-UO-Topic-shops-vendors#uoallprice-1) · [Español](ES-UO-Topic-shops-vendors#uoallprice-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoallprice-1) · [日本語](JA-UO-Topic-shops-vendors#uoallprice-1) · [한국어](KO-UO-Topic-shops-vendors#uoallprice-1)

<a name="uo-allprice-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Включает автоматический ввод цены после помещения предмета в инвентарь своего вендора. Команда сама не переносит предметы. Сначала включите режим, затем перетащите предмет. Цена отправляется только после соответствующего запроса сервера. Второй параметр фильтрует TYPE предмета.

<a name="uo-allprice-параметры"></a>
### Параметры

- `price` — Первый параметр — целая цена за весь выставляемый item/стек, от 0 до 2147483647. 125 означает цену 125. 0 — явно нулевая цена (бесплатно, если разрешено сервером), не выключение. Отрицательное значение выключает режим; рекомендуется UO.AllPrice() без аргументов.
- `type` — Второй необязательный параметр — TYPE/Graphic от 0 до 65535, число либо hex-строка, например 0x0EED. 0 или отсутствие — любые типы. Serial предмета и имя объекта не подходят. Цвет не фильтруется.

<a name="uo-allprice-возвращает"></a>
### Возвращает

void: значения нет. Activate AllPrice сообщает о включении. Строка sent price сообщает об отправленном ответе, не о подтверждённом сервером принятии цены.

<a name="uo-allprice-поведение"></a>
### Поведение

- Режим действует на последующие переносы, пока его не выключат. Запрос цены, который уже висел до включения/переноса, автоматически не заполняется. Не отвечает на запросы переименования вендора/магазина.
- Требуется известная клиенту принадлежность контейнера другому персонажу/NPC. Право управлять вендором и допустимость цены проверяет сервер. Обычный рюкзак персонажа, сундук на земле и земля не получают автоматическую цену.
- Для стандартного вендора распознаётся запрос цены cliloc 1043303 независимо от языка клиента. Также поддержаны системные текстовые приглашения, начинающиеся с Type in a price, Enter a price, Enter the price, Введите цену или Введіть ціну. Неизвестное приглашение оставляется для ручного ответа.
- Поддержаны ASCII и Unicode запросы сервера. Если приглашение не пришло за 10 секунд, отложенный ответ отменяется. При массовом переносе также останавливается очередь. Уже отправленные ответы не отзываются.
- Предмет другого TYPE не получает цену. Если включён MassMove, следующая отправка ждёт обработки запроса цены; неизвестный или неподходящий запрос прекращает очередь, чтобы не перепутать предметы.
- AllPrice() очищает отложенные цены и выключает режим. TerminateAll(), выход, смерть или смена карты также сбрасывают автоматическую цену. Эта команда не меняет цены уже выставленных товаров.

<a name="uo-allprice-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-allprice-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="uo-allprice-1-одна-цена-для-последующих-предметов-любого-типа--прямой-скрипт"></a>
#### 1. Одна цена для последующих предметов любого типа — прямой скрипт

**Параметры и ход выполнения:**

- price=125 — цена каждого item целиком. type отсутствует: подходят любые типы.
- После запуска вручную положите товар в инвентарь своего вендора. На запрос цены клиент ответит 125. Каждый следующий предмет получает такую же цену до выключения.
- Print только напоминает действие; эта процедура сама ничего не переносит.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="uo-allprice-2-автоматическая-цена-только-для-заданного-типа--функция-сценария"></a>
#### 2. Автоматическая цена только для заданного типа — функция сценария

**Параметры и ход выполнения:**

- salePrice передаётся как price=250. itemType передаётся как type=0x0F7A, не serial отдельного товара.
- Цена 250 относится к целой выставляемой стопке. Команда не умножает цену на число единиц внутри неё.
- Другие типы остаются без автоматического ответа. Для них укажите цену вручную или включите AllPrice с другим фильтром.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="uo-allprice-3-явно-выставлять-предметы-бесплатно--класс-сценария"></a>
#### 3. Явно выставлять предметы бесплатно — класс сценария

**Параметры и ход выполнения:**

- price=0 — отправить серверу строку 0 как цену. Это не отмена диалога и не выключение.
- type=0x0F7A ограничивает бесплатную цену этим типом. Поведение бесплатной продажи зависит от правил сервера.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="uo-allprice-4-отключить-автоматическое-назначение-цен--прямой-скрипт"></a>
#### 4. Отключить автоматическое назначение цен — прямой скрипт

**Параметры и ход выполнения:**

- Аргументов нет: выключается режим и удаляются ожидающие ответы.
- Уже установленная сервером цена не меняется. Следующий запрос цены пользователь заполняет сам.

<a name="uo-allprice-shop-lists--списки-покупки-и-продажи"></a>
### Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](RU-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-allprice-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Параметры:** `price` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Параметры:** `price` (Any), `type` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeallprice): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[1])`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-autobuy"></a>
## UO.AutoBuy

[Українська](UO-Topic-shops-vendors#uoautobuy) · [English](EN-UO-Topic-shops-vendors#uoautobuy) · [Русский](RU-UO-Topic-shops-vendors#uoautobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuy) · [Français](FR-UO-Topic-shops-vendors#uoautobuy) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuy) · [Español](ES-UO-Topic-shops-vendors#uoautobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuy) · [日本語](JA-UO-Topic-shops-vendors#uoautobuy) · [한국어](KO-UO-Topic-shops-vendors#uoautobuy)

### C#-сигнатуры

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

### Назначение

Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

### Параметры

- `type` / `itemType` — Точный graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 или 65535 — любой цвет; 0 — неокрашенный предмет; для точного hue используйте 0…65534.
- `quantity` — Положительный предел единиц в одном предложении, максимум 65535. Ноль или отрицательное значение удаляет правило, в отличие от Amount=0 в типизированном DTO. Это не желаемый остаток в рюкзаке.

### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoBuy 0x0E21 -1 10
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)

---

<a name="uo-autobuyex"></a>
## UO.AutoBuyEx

[Українська](UO-Topic-shops-vendors#uoautobuyex) · [English](EN-UO-Topic-shops-vendors#uoautobuyex) · [Русский](RU-UO-Topic-shops-vendors#uoautobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uoautobuyex) · [Français](FR-UO-Topic-shops-vendors#uoautobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uoautobuyex) · [Español](ES-UO-Topic-shops-vendors#uoautobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautobuyex) · [日本語](JA-UO-Topic-shops-vendors#uoautobuyex) · [한국어](KO-UO-Topic-shops-vendors#uoautobuyex)

### C#-сигнатуры

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

### Назначение

Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

### Параметры

- `type` / `itemType` — Точный graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 или 65535 — любой цвет; 0 — неокрашенный предмет; для точного hue используйте 0…65534.
- `quantity` — Положительный предел единиц в одном предложении, максимум 65535. Ноль или отрицательное значение удаляет правило, в отличие от Amount=0 в типизированном DTO. Это не желаемый остаток в рюкзаке.
- `maxPrice` / `price` — Максимальная цена единицы в предложении продавца; 0 — без предела. Для добычи не используется.
- `name` — Необязательный фрагмент названия без учёта регистра; пусто — любое название.

### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)

---

<a name="uo-autosell"></a>
## UO.AutoSell

[Українська](UO-Topic-shops-vendors#uoautosell) · [English](EN-UO-Topic-shops-vendors#uoautosell) · [Русский](RU-UO-Topic-shops-vendors#uoautosell) · [Deutsch](DE-UO-Topic-shops-vendors#uoautosell) · [Français](FR-UO-Topic-shops-vendors#uoautosell) · [Italiano](IT-UO-Topic-shops-vendors#uoautosell) · [Español](ES-UO-Topic-shops-vendors#uoautosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoautosell) · [日本語](JA-UO-Topic-shops-vendors#uoautosell) · [한국어](KO-UO-Topic-shops-vendors#uoautosell)

### C#-сигнатуры

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

### Назначение

Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

### Параметры

- `type` / `itemType` — Точный graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 или 65535 — любой цвет; 0 — неокрашенный предмет; для точного hue используйте 0…65534.
- `quantity` — Положительный предел единиц в одном предложении, максимум 65535. Ноль или отрицательное значение удаляет правило, в отличие от Amount=0 в типизированном DTO. Это не желаемый остаток в рюкзаке.

### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoSell 0x0F51 -1 3
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)

---

<a name="uo-buy"></a>
## UO.Buy

[Українська](UO-Topic-shops-vendors#uobuy) · [English](EN-UO-Topic-shops-vendors#uobuy) · [Русский](RU-UO-Topic-shops-vendors#uobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uobuy) · [Français](FR-UO-Topic-shops-vendors#uobuy) · [Italiano](IT-UO-Topic-shops-vendors#uobuy) · [Español](ES-UO-Topic-shops-vendors#uobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uobuy) · [日本語](JA-UO-Topic-shops-vendors#uobuy) · [한국어](KO-UO-Topic-shops-vendors#uobuy)

### C#-сигнатуры

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

### Назначение

Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

### Параметры

- `type` / `itemType` — Точный graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 или 65535 — любой цвет; 0 — неокрашенный предмет; для точного hue используйте 0…65534.
- `quantity` — Положительный предел единиц в одном предложении, максимум 65535. Ноль или отрицательное значение удаляет правило, в отличие от Amount=0 в типизированном DTO. Это не желаемый остаток в рюкзаке.
- `maxPrice` / `price` — Максимальная цена единицы в предложении продавца; 0 — без предела. Для добычи не используется.
- `name` — Необязательный фрагмент названия без учёта регистра; пусто — любое название.

Начальное значение: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)

---

<a name="uo-clearshoplist"></a>
## UO.ClearShopList

[Українська](UO-Topic-shops-vendors#uoclearshoplist) · [English](EN-UO-Topic-shops-vendors#uoclearshoplist) · [Русский](RU-UO-Topic-shops-vendors#uoclearshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uoclearshoplist) · [Français](FR-UO-Topic-shops-vendors#uoclearshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uoclearshoplist) · [Español](ES-UO-Topic-shops-vendors#uoclearshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoclearshoplist) · [日本語](JA-UO-Topic-shops-vendors#uoclearshoplist) · [한국어](KO-UO-Topic-shops-vendors#uoclearshoplist)

### C#-сигнатуры

```csharp
void UO.ClearShopList();
```

### Назначение

Очищает правила покупки/продажи этого владельца и отключает обе автоматизации. Определения списков и правила добычи остаются. Уже отправленный серверу запрос не отменяется.

### Параметры

Параметров нет.

### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.ClearShopList();
UO.Print("Buy enabled: " + UO.BackNewbieAutoBuyEnabled());
UO.Print("Sell enabled: " + UO.BackNewbieAutoSellEnabled());
```

```csharp
UO.Buy(0x0E21, -1, 10);
UO.Wait(5000);
UO.ClearShopList();
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,ClearShopList
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)

---

<a name="uo-getautobuydelay"></a>
## UO.GetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uogetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uogetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uogetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uogetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautobuydelay)

### C#-сигнатуры

```csharp
dynamic UO.GetAutoBuyDelay();
```

### Назначение

задержка автоматической покупки.

### Параметры

Параметров нет.

### Возвращаемое значение

`dynamic` → CLR `int`.

Начальное значение: `3`.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,GetAutoBuyDelay
```

---

<a name="uo-getautoselldelay"></a>
## UO.GetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uogetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uogetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uogetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uogetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uogetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uogetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uogetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uogetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uogetautoselldelay)

### C#-сигнатуры

```csharp
dynamic UO.GetAutoSellDelay();
```

### Назначение

задержка автоматической продажи.

### Параметры

Параметров нет.

### Возвращаемое значение

`dynamic` → CLR `int`.

Начальное значение: `3`.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,GetAutoSellDelay
```

---

<a name="uo-getprice"></a>
## UO.GetPrice

[Українська](UO-Topic-shops-vendors#uogetprice) · [Русский](RU-UO-Topic-shops-vendors#uogetprice) · [English](EN-UO-Topic-shops-vendors#uogetprice) · [Deutsch](DE-UO-Topic-shops-vendors#uogetprice) · [Français](FR-UO-Topic-shops-vendors#uogetprice) · [Italiano](IT-UO-Topic-shops-vendors#uogetprice) · [Español](ES-UO-Topic-shops-vendors#uogetprice) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetprice) · [日本語](JA-UO-Topic-shops-vendors#uogetprice) · [한국어](KO-UO-Topic-shops-vendors#uogetprice)

<a name="uo-getprice-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetPrice(object? objID);
```

Читает известную клиенту Item.Price для serial предмета.

<a name="uo-getprice-параметры"></a>
### Параметры

- `objID` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="uo-getprice-возвращает"></a>
### Возвращает

int — unchecked-преобразование uint Item.Price в int. Отсутствующий предмет даёт 0; цены выше 2147483647 отображаются как отрицательное int.

<a name="uo-getprice-поведение"></a>
### Поведение

- Команда не запрашивает предложение вендора. Значение зависит от ранее полученных клиентом данных. Ноль может обозначать неизвестную/нулевую цену или отсутствие предмета; для проверки объекта используйте Exists.

<a name="uo-getprice-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getprice-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getprice-1-цена-выбранного-предмета--прямой-скрипт"></a>
#### 1. Цена выбранного предмета — прямой скрипт

**Параметры и ход выполнения:**

- Результат является кэшированным Item.Price.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getprice-2-нулевой-serial--функция-сценария"></a>
#### 2. Нулевой serial — функция сценария

**Параметры и ход выполнения:**

- Отсутствующий предмет даёт 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="uo-getprice-3-снимок-цены--класс-сценария"></a>
#### 3. Снимок цены — класс сценария

**Параметры и ход выполнения:**

- Только новый вызов перечитывает модель; пауза сама не запрашивает цену.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getprice-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegetprice): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getshoplist"></a>
## UO.GetShopList

[Українська](UO-Topic-shops-vendors#uogetshoplist) · [Русский](RU-UO-Topic-shops-vendors#uogetshoplist) · [English](EN-UO-Topic-shops-vendors#uogetshoplist) · [Deutsch](DE-UO-Topic-shops-vendors#uogetshoplist) · [Français](FR-UO-Topic-shops-vendors#uogetshoplist) · [Italiano](IT-UO-Topic-shops-vendors#uogetshoplist) · [Español](ES-UO-Topic-shops-vendors#uogetshoplist) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uogetshoplist) · [日本語](JA-UO-Topic-shops-vendors#uogetshoplist) · [한국어](KO-UO-Topic-shops-vendors#uogetshoplist)

<a name="uo-getshoplist-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetShopList();
```

Читает товары последнего активного предложения NPC-продавца. Позволяет проверить тип, количество и цену перед покупкой или продажей.

<a name="uo-getshoplist-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getshoplist-возвращает"></a>
### Возвращает

Array of string — массив строк, индексы от 0. Каждая строка: serial|graphic|hue|amount|price|name. Serial — ID конкретной позиции, graphic — тип, hue — цвет; первые три поля записаны в 0x-формате. Amount — доступные единицы за вычетом черновика в окне, price — цена одной единицы, name — имя. Это не список serial и не bool. Если предложения нет, массив пуст. Имя может содержать |: первые пять разделителей задают поля, остальное является именем.

<a name="uo-getshoplist-поведение"></a>
### Поведение

- Сначала обычным игровым действием откройте покупку или продажу у нужного NPC и дождитесь предложения сервера. Эти команды сами не ищут продавца, не открывают торговлю, не задают цену личному vendor и не переносят вещи между сундуками. ID продавца параметром не передаётся: при нескольких предложениях используется последнее.
- В менеджере предложение хранится в игровом сеансе. Закрытие графического клиента сохраняет предложение и черновик, открытие восстанавливает окно. Закрытие самого магазина, ответ, закрытие сервером или разрыв соединения убирают предложение. Автопокупка/автопродажа Bad Newbie может обработать его раньше скрипта.
- Чтение не отправляет запросов серверу. Это снимок уже полученного предложения, не гарантия текущего запаса NPC. Поле количества отражает единицы, а не число строк/стопок. ArrayLength(rows) считает позиции. Цены здесь читает GetShopList; SendShopReply не принимает цену.
- Явный список заменяет черновик, не прибавляется к нему. Повтор одного serial суммирует количество; итог ограничен полным количеством позиции в предложении. Неизвестный serial, неверное или неположительное количество отклоняют весь ответ до отправки, сохраняя предложение. При отсутствии предложения SendShopReply сообщает об ошибке. Строка "0" не является командой отмены; используйте "".

<a name="uo-getshoplist-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getshoplist-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetShopList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getshoplist-1-разобрать-первую-позицию--прямой-скрипт"></a>
#### 1. Разобрать первую позицию — прямой скрипт

**Параметры и ход выполнения:**

- GetWord использует индекс от 0: 0 — serial, 1 — graphic, 2 — hue, 3 — количество, 4 — цена. Перед rows[0] проверяется длина массива.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-getshoplist-2-купить-до-десяти-бинтов-по-ограниченной-цене--функция-сценария"></a>
#### 2. Купить до десяти бинтов по ограниченной цене — функция сценария

**Параметры и ход выполнения:**

- Только для заранее открытого предложения ПОКУПКИ. 0x0E21 — бинты, 5 — максимальная цена единицы, 10 — нужное количество. Берётся первая подходящая позиция; точный serial читается из предложения. Код не начинает покупку сам.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-getshoplist-3-посчитать-доступный-запас-выбранного-типа--класс-сценария"></a>
#### 3. Посчитать доступный запас выбранного типа — класс сценария

**Параметры и ход выполнения:**

- Вспомогательная функция приведена полностью: суммирует поле amount всех позиций указанного типа. При пустом предложении возвращает 0; это количество доступных единиц, не число животных или предметов на персонаже.

<a name="uo-getshoplist-shop-lists--списки-покупки-и-продажи"></a>
### Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](RU-Shop-Lists)

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getshoplist-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getshoplist-uogetshoplist--uogetshoplist"></a>
#### `UO.GetShopList()` — `UO.GetShopList()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.GetShopList`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetshoplist).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetShopList()

            => new InjectionValue((bridge.GetShopList() ?? Array.Empty<string>()).Select(item => new InjectionValue(item)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-masspricemove"></a>
## UO.MassPriceMove

[Українська](UO-Topic-shops-vendors#uomasspricemove-1) · [Русский](RU-UO-Topic-shops-vendors#uomasspricemove-1) · [English](EN-UO-Topic-shops-vendors#uomasspricemove-1) · [Deutsch](DE-UO-Topic-shops-vendors#uomasspricemove-1) · [Français](FR-UO-Topic-shops-vendors#uomasspricemove-1) · [Italiano](IT-UO-Topic-shops-vendors#uomasspricemove-1) · [Español](ES-UO-Topic-shops-vendors#uomasspricemove-1) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uomasspricemove-1) · [日本語](JA-UO-Topic-shops-vendors#uomasspricemove-1) · [한국어](KO-UO-Topic-shops-vendors#uomasspricemove-1)

<a name="uo-masspricemove-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Включает массовый перенос предметов одного TYPE с автоматическим назначением цены в инвентаре своего вендора. Источник определяется первым ручным переносом. Каждый стек переносится целиком и считается одним item; после его запроса цены клиент отвечает и только затем продолжает очередь.

<a name="uo-masspricemove-параметры"></a>
### Параметры

- `delay` — Первый параметр — задержка между запросами переноса в миллисекундах, целое число от 0 до 2147483647. 350 означает 0,35 секунды. При 0 отправляется не более одного очередного переноса за игровой кадр. Задержка не добавляется к GrabDelay. Отрицательное значение выключает режим и очищает очередь; для выключения предпочтительна ясная запись UO.MassPriceMove().
- `quantity` — Второй параметр — ОБЩИЙ предел отдельных предметов-объектов (items), включая первый ручной перенос. Один стек/стопка считается одним item независимо от количества внутри. 50 означает до 50 целых стопок либо 50 одиночных предметов. Стек по этому лимиту НЕ разделяется. 0 — все подходящие items. Отрицательные значения недопустимы.
- `type` — Третий параметр — код типа предмета (Graphic/Type), целое 0..65535, например 0x0EED или строка "0x0EED" для золота. Это НЕ serial/ID и НЕ имя AddObject. 0 определяет тип по первому ручному переносу. При явном типе перетаскивание другого типа не активирует очередь; режим продолжает ждать подходящий предмет.
- `price` — Четвёртый обязательный параметр — целая цена 0..2147483647 за каждый полный выставляемый item/стек. 0 означает бесплатно, не выключение. Отрицательная цена отклоняется.
- `destination` — Пятый необязательный параметр — serial или сохранённое имя контейнера в инвентаре вашего вендора. При отсутствии берётся из ручного сброса. Обычный рюкзак, сундук на земле и destination=0 здесь отклоняются: на земле цену назначить невозможно.
- `x` — Шестой параметр — X внутри контейнера вендора: -1 или 65535 для автоматического размещения, иначе 0..65535. Указывается только вместе с Y и Z.
- `y` — Седьмой параметр — Y внутри контейнера вендора: -1/65535 для автоматического размещения, иначе 0..65535. Указывается только вместе с X и Z.
- `z` — Восьмой параметр — высота -128..127, внутри контейнера обычно 0. Без явных X/Y/Z при заданном destination используются -1,-1,0; при ручном назначении берётся место сброса.

<a name="uo-masspricemove-возвращает"></a>
### Возвращает

void: значения нет. Activate MassPriceMove включает ожидание ручного образца. Сообщения о переносе и цене означают отправленные запросы, а не гарантию принятия сервером.

<a name="uo-masspricemove-поведение"></a>
### Поведение

- Формы с 0, 4, 5 или 8 аргументами. Точный порядок: delay, quantity, type, price, destination, x, y, z. Неполные тройки координат не поддерживаются.
- Сначала вызовите команду, затем возьмите и перетащите подходящий предмет целиком. Тип 0 запоминает его TYPE; явный тип пропускает ручные переносы других типов. Источник всегда берётся из первого подходящего предмета.
- Количество включает первый ручной item. 50 означает 50 полных стопок из 100, а не 50 единиц из стопки. 0 — все подходящие прямые предметы. Цвет не фильтруется, вложенные контейнеры не раскрываются.
- Применяются правила распознавания запроса цены AllPrice, включая ASCII/Unicode и 10-секундное ожидание. Пауза delay — минимальный интервал: медленный сервер увеличивает его, чтобы не перепутать цены.
- Общий режим AllPrice включать не требуется. Цена этой операции имеет приоритет над AllPrice. Изменять цену AllPrice или вручную перекладывать дополнительные товары во время очереди не рекомендуется: неизвестный ответ или отказ сервера прерывает очередь.
- MassPriceMove() выключает текущую очередь переноса и отменяет ожидающий ответ цены; общий AllPrice, если он был включён отдельно, сохраняется. TerminateAll() выключает оба режима. Это одна общая очередь с MassMove: новая активация заменяет старую.
- Если запрос цены не распознан, команда оставляет диалог для ручного ввода и прекращает дальнейшие переносы. Серверный отказ, смерть, смена карты и недоступный предмет/контейнер также прекращают работу.
- Повторный корректный вызов этой же команды, пока режим ещё ждёт первого переноса мышью, выключает ожидание: Deactivate MassMove/MassPriceMove появляется прямо в игровом окне. Следующий вызов снова включает режим. После первого переноса для остановки оставшейся очереди используйте форму без аргументов. Уже отправленные запросы не откатываются.

<a name="uo-masspricemove-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-masspricemove-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="uo-masspricemove-1-перенести-50-стопок-с-ценой-определяя-тип-мышью--прямой-скрипт"></a>
#### 1. Перенести 50 стопок с ценой, определяя тип мышью — прямой скрипт

**Параметры и ход выполнения:**

- delay=350 мс; quantity=50 отдельных items, включая первый ручной; type=0 запоминает TYPE образца; price=125 за каждый item целиком.
- destination и координаты отсутствуют: перетащите образец именно в инвентарь своего вендора.
- Если исходных стопок 100, переносятся максимум 50 полных стопок. Каждая получает цену 125 после запроса сервера.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="uo-masspricemove-2-все-предметы-известного-типа-в-выбранную-сумку-вендора--функция-сценария"></a>
#### 2. Все предметы известного типа в выбранную сумку вендора — функция сценария

**Параметры и ход выполнения:**

- AddObject предлагает выбрать сумку вендора и сохраняет её как vendor_bag. Это ID назначения; type остаётся кодом 0x0F7A.
- delay=500, quantity=0 без лимита, type=0x0F7A, price=250, destination=vendor_bag.
- X/Y/Z отсутствуют: -1,-1,0. Для запуска очереди вручную перетащите один предмет соответствующего типа; из него определяется исходная сумка.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="uo-masspricemove-3-указать-все-восемь-параметров-и-место-внутри-сумки--класс-сценария"></a>
#### 3. Указать все восемь параметров и место внутри сумки — класс сценария

**Параметры и ход выполнения:**

- delay=350 мс; quantity=10 полных items; type=itemType=0x0EED; price=1000 за каждый полный стек.
- destination=vendorBag — реальный ID сумки вашего вендора, замените пример. Это пятый параметр, а не четвёртый.
- x=60, y=70 — место внутри этой сумки, z=0. Это не координаты персонажа на карте.
- После вызова вручную перетащите соответствующий образец из источника. Если сервер отклонит размещение, дальнейшие запросы прекращаются.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="uo-masspricemove-4-отменить-очередь-и-ожидающий-ответ-цены--прямой-скрипт"></a>
#### 4. Отменить очередь и ожидающий ответ цены — прямой скрипт

**Параметры и ход выполнения:**

- Без аргументов команда выключает общую очередь массового переноса и очищает её отложенный ответ цены.
- Цены и переносы, уже принятые сервером, не откатываются. Для остановки остальных процедур и отдельно включённого AllPrice используйте UO.TerminateAll().

<a name="uo-masspricemove-shop-lists--списки-покупки-и-продажи"></a>
### Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](RU-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-masspricemove-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Параметры:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgemasspricemove): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoresolvetransferdestination): `ResolveTransferDestination(arguments[4], true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-sell"></a>
## UO.Sell

[Українська](UO-Topic-shops-vendors#uosell) · [English](EN-UO-Topic-shops-vendors#uosell) · [Русский](RU-UO-Topic-shops-vendors#uosell) · [Deutsch](DE-UO-Topic-shops-vendors#uosell) · [Français](FR-UO-Topic-shops-vendors#uosell) · [Italiano](IT-UO-Topic-shops-vendors#uosell) · [Español](ES-UO-Topic-shops-vendors#uosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosell) · [日本語](JA-UO-Topic-shops-vendors#uosell) · [한국어](KO-UO-Topic-shops-vendors#uosell)

### C#-сигнатуры

```csharp
void UO.Sell(object? type);
void UO.Sell(object? type, object? color);
void UO.Sell(object? type, object? color, object? quantity);
```

### Назначение

Создаёт, обновляет или удаляет правило в списке default этого выполнения. Новое правило включено, но выключенный список автоматически не включается. Графический профиль не изменяется.

### Параметры

- `type` / `itemType` — Точный graphic/type предмета 0…65535, не serial.
- `color` / `itemColor` — -1 или 65535 — любой цвет; 0 — неокрашенный предмет; для точного hue используйте 0…65534.
- `quantity` — Положительный предел единиц в одном предложении, максимум 65535. Ноль или отрицательное значение удаляет правило, в отличие от Amount=0 в типизированном DTO. Это не желаемый остаток в рюкзаке.

Начальное значение: `color=-1`, `quantity=1`.

### Возвращаемое значение

`void`. Getter только читает текущее состояние. Setter настраивает следующие соответствующие действия и не подтверждает результат на сервере.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Автоматизация скрипта работает, пока его выполнение активно; завершение или Stop убирает его контроллер. В примере 5000 — ожидание в миллисекундах, в течение которого вручную откройте предложение нужного NPC. Настройка правила сама не открывает магазин и не подтверждает сделку.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.Sell(0x0F51);
UO.Wait(5000);
```

```csharp
UO.Sell(0x0F51, -1, 3);
UO.Wait(5000);
UO.Sell(0x0F51, -1, 0);
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,Sell 0x0F51 -1 3
```

[Покупка и продажа: владельцы правил и предложение продавца](RU-Shop-Lists)

---

<a name="uo-sendshopreply"></a>
## UO.SendShopReply

[Українська](UO-Topic-shops-vendors#uosendshopreply) · [Русский](RU-UO-Topic-shops-vendors#uosendshopreply) · [English](EN-UO-Topic-shops-vendors#uosendshopreply) · [Deutsch](DE-UO-Topic-shops-vendors#uosendshopreply) · [Français](FR-UO-Topic-shops-vendors#uosendshopreply) · [Italiano](IT-UO-Topic-shops-vendors#uosendshopreply) · [Español](ES-UO-Topic-shops-vendors#uosendshopreply) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosendshopreply) · [日本語](JA-UO-Topic-shops-vendors#uosendshopreply) · [한국어](KO-UO-Topic-shops-vendors#uosendshopreply)

<a name="uo-sendshopreply-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SendShopReply(object? reply);
```

Отправляет выбор товаров последнему активному предложению NPC-продавца. Направление сделки определяется предложением: покупка у NPC или продажа ему.

<a name="uo-sendshopreply-параметры"></a>
### Параметры

- `reply` — Строка: "serial:quantity"; несколько позиций разделяются |, ; или запятой. Вместо : допустим =. Serial — ID позиции из GetShopList, десятичный или 0x, не graphic и не ID продавца. Quantity — положительное целое число единиц, не число стопок; без него берётся 1. "accept" без учёта регистра или "1" подтверждает черновик окна; пустая строка отменяет сделку пустым ответом.

<a name="uo-sendshopreply-возвращает"></a>
### Возвращает

void — возвращаемого значения нет: ни true/false, ни сумма, ни подтверждение покупки. Сервер решает, допустима ли сделка. После отправки проверьте обновлённые предметы, золото или сообщение сервера.

<a name="uo-sendshopreply-поведение"></a>
### Поведение

- Сначала обычным игровым действием откройте покупку или продажу у нужного NPC и дождитесь предложения сервера. Эти команды сами не ищут продавца, не открывают торговлю, не задают цену личному vendor и не переносят вещи между сундуками. ID продавца параметром не передаётся: при нескольких предложениях используется последнее.
- В менеджере предложение хранится в игровом сеансе. Закрытие графического клиента сохраняет предложение и черновик, открытие восстанавливает окно. Закрытие самого магазина, ответ, закрытие сервером или разрыв соединения убирают предложение. Автопокупка/автопродажа Bad Newbie может обработать его раньше скрипта.
- Чтение не отправляет запросов серверу. Это снимок уже полученного предложения, не гарантия текущего запаса NPC. Поле количества отражает единицы, а не число строк/стопок. ArrayLength(rows) считает позиции. Цены здесь читает GetShopList; SendShopReply не принимает цену.
- Явный список заменяет черновик, не прибавляется к нему. Повтор одного serial суммирует количество; итог ограничен полным количеством позиции в предложении. Неизвестный serial, неверное или неположительное количество отклоняют весь ответ до отправки, сохраняя предложение. При отсутствии предложения SendShopReply сообщает об ошибке. Строка "0" не является командой отмены; используйте "".

<a name="uo-sendshopreply-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-sendshopreply-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SendShopReply");
UO.SendShopReply("");
```

<a name="uo-sendshopreply-1-выбрать-до-трёх-единиц-первой-позиции--прямой-скрипт"></a>
#### 1. Выбрать до трёх единиц первой позиции — прямой скрипт

**Параметры и ход выполнения:**

- Выбираются до 3 единиц первой позиции; serial не захардкожен. Для предложения покупки это покупка, для предложения продажи — продажа. Проверьте, какое предложение вы открыли.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
if (Truth(amount > 3))
{
    amount = 3;
}
if (Truth(amount > 0))
{
    UO.SendShopReply(ReadField(rows[0], 0, "|") + ":" + Convert.ToString(amount));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

<a name="uo-sendshopreply-2-выбрать-по-одной-позиции-в-пределах-бюджета--функция-сценария"></a>
#### 2. Выбрать по одной позиции в пределах бюджета — функция сценария

**Параметры и ход выполнения:**

- Только для предложения ПОКУПКИ: бюджет 30, тип 0x0E21. Из каждой подходящей позиции выбирается одна единица, если цена положительная и укладывается в оставшийся бюджет. Строка объединяется через |; один SendShopReply отправляет весь выбор.

```csharp
return  RunScenario();
 object? RunScenario()
{
    double budget = 30;
    var reply = "";
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= budget) && Truth(amount > 0))
            {
                if (Truth(reply != ""))
                {
                    reply = reply + "|";
                }

                reply = reply + ReadField(row, 0, "|") + ":1";
                budget = budget - price;
            }
        }
    }

    if (Truth(reply != ""))
    {
        UO.SendShopReply(reply);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

<a name="uo-sendshopreply-3-подтвердить-черновик-окна--класс-сценария"></a>
#### 3. Подтвердить черновик окна — класс сценария

**Параметры и ход выполнения:**

- Предварительно выберите количества в окне магазина. "accept" отправляет именно этот черновик; после закрытия игрового окна он сохраняется. Если ничего не выбрано, отправится пустой ответ. "1" — синоним подтверждения, не serial предмета.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.SendShopReply("accept");
        return null;
    }
}
```

<a name="uo-sendshopreply-4-отменить-предложение--прямой-скрипт"></a>
#### 4. Отменить предложение — прямой скрипт

**Параметры и ход выполнения:**

- Пустая строка отправляет пустой ответ и закрывает активное предложение. Проверка GetShopList избегает вызова при отсутствии товаров, но пустое предложение отдельно от отсутствующего она не различает.

<a name="uo-sendshopreply-shop-lists--списки-покупки-и-продажи"></a>
### Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](RU-Shop-Lists)

```csharp
if (Truth(ArrayLength(UO.GetShopList()) > 0))
{
    UO.SendShopReply("");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-sendshopreply-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-sendshopreply-uosendshopreplyreply--uosendshopreplyany"></a>
#### `UO.SendShopReply(reply)` — `UO.SendShopReply(Any)`

**Параметры:** `reply` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SendShopReply`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuosendshopreply).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SendShopReply`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgesendshopreply): `bridge.SendShopReply(reply.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `reply.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SendShopReply(InjectionValue reply) => bridge.SendShopReply(reply.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setautobuydelay"></a>
## UO.SetAutoBuyDelay

[Українська](UO-Topic-shops-vendors#uosetautobuydelay) · [English](EN-UO-Topic-shops-vendors#uosetautobuydelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautobuydelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautobuydelay) · [Français](FR-UO-Topic-shops-vendors#uosetautobuydelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautobuydelay) · [Español](ES-UO-Topic-shops-vendors#uosetautobuydelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautobuydelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautobuydelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautobuydelay)

### C#-сигнатуры

```csharp
void UO.SetAutoBuyDelay(object? value);
```

### Назначение

задержка автоматической покупки.

### Параметры

`value` — задержка автоматической покупки. миллисекунды. `0…65535`.

### Возвращаемое значение

`void`.

Начальное значение: `3`.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoBuyDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoBuyDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoBuyDelay());
UO.SetAutoBuyDelay(0);
UO.Print("No extra delay: " + UO.GetAutoBuyDelay());
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,SetAutoBuyDelay 0
```

---

<a name="uo-setautoselldelay"></a>
## UO.SetAutoSellDelay

[Українська](UO-Topic-shops-vendors#uosetautoselldelay) · [English](EN-UO-Topic-shops-vendors#uosetautoselldelay) · [Русский](RU-UO-Topic-shops-vendors#uosetautoselldelay) · [Deutsch](DE-UO-Topic-shops-vendors#uosetautoselldelay) · [Français](FR-UO-Topic-shops-vendors#uosetautoselldelay) · [Italiano](IT-UO-Topic-shops-vendors#uosetautoselldelay) · [Español](ES-UO-Topic-shops-vendors#uosetautoselldelay) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uosetautoselldelay) · [日本語](JA-UO-Topic-shops-vendors#uosetautoselldelay) · [한국어](KO-UO-Topic-shops-vendors#uosetautoselldelay)

### C#-сигнатуры

```csharp
void UO.SetAutoSellDelay(object? value);
```

### Назначение

задержка автоматической продажи.

### Параметры

`value` — задержка автоматической продажи. миллисекунды. `0…65535`.

### Возвращаемое значение

`void`.

Начальное значение: `3`.

### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

### Реальное поведение

`owner gameplay settings → BackNewbieAutomationManager per-owner deadline`.

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int delay = Convert.ToInt32(UO.GetAutoSellDelay());
UO.Print("Delay ms: " + delay);
```

```csharp
UO.SetAutoSellDelay(70000);
UO.Print("Clamped ms: " + UO.GetAutoSellDelay());
UO.SetAutoSellDelay(0);
UO.Print("No extra delay: " + UO.GetAutoSellDelay());
```

### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,SetAutoSellDelay 0
```

---

<a name="uo-shop"></a>
## UO.Shop

[Українська](UO-Topic-shops-vendors#uoshop) · [Русский](RU-UO-Topic-shops-vendors#uoshop) · [English](EN-UO-Topic-shops-vendors#uoshop) · [Deutsch](DE-UO-Topic-shops-vendors#uoshop) · [Français](FR-UO-Topic-shops-vendors#uoshop) · [Italiano](IT-UO-Topic-shops-vendors#uoshop) · [Español](ES-UO-Topic-shops-vendors#uoshop) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uoshop) · [日本語](JA-UO-Topic-shops-vendors#uoshop) · [한국어](KO-UO-Topic-shops-vendors#uoshop)

<a name="uo-shop-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Shop();
```

Печатает локальный список торговых строк.

<a name="uo-shop-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-shop-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-shop-поведение"></a>
### Поведение

- ExecuteLegacyManualAlias читает bridge.GetShopList и соединяет строки через " | " для SystemMessage. Меню продавца не открывается, покупка/продажа не выполняется.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-shop-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-shop-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Shop");
UO.Shop();
```

<a name="uo-shop-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Печатает локальный список торговых строк.

```csharp
UO.Shop();
```

<a name="uo-shop-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteLegacyManualAlias читает bridge.GetShopList и соединяет строки через " | " для SystemMessage. Меню продавца не открывается, покупка/продажа не выполняется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Shop();
    UO.Print(UO.GetArrayLength(UO.GetShopList()));
    return null;
}
```

<a name="uo-shop-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.Shop();
        UO.TextOpen();
        UO.TextPrint("Shop list was printed in the journal");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-shop-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-shop-uoshop--uoshop"></a>
#### `UO.Shop()` — `UO.Shop()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-2).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(string.Join(" | ", bridge.GetShopList()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetShopList`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgegetshoplist): `bridge.GetShopList()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "shop": SystemMessage(string.Join(" | ", bridge.GetShopList())); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-vendormenu"></a>
## UO.VendorMenu

[Українська](UO-Topic-shops-vendors#uovendormenu) · [Русский](RU-UO-Topic-shops-vendors#uovendormenu) · [English](EN-UO-Topic-shops-vendors#uovendormenu) · [Deutsch](DE-UO-Topic-shops-vendors#uovendormenu) · [Français](FR-UO-Topic-shops-vendors#uovendormenu) · [Italiano](IT-UO-Topic-shops-vendors#uovendormenu) · [Español](ES-UO-Topic-shops-vendors#uovendormenu) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uovendormenu) · [日本語](JA-UO-Topic-shops-vendors#uovendormenu) · [한국어](KO-UO-Topic-shops-vendors#uovendormenu)

<a name="uo-vendormenu-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.VendorMenu(object? vendor);
void UO.VendorMenu(object? menu, object? choice);
```

Использует продавца либо регистрирует постоянный menu hook.

<a name="uo-vendormenu-параметры"></a>
### Параметры

- `vendor` — Форма с одним аргументом: serial/алиас объекта продавца.
- `menu` — Форма с двумя аргументами: заголовок и элемент menu, оба как текст. Это другая операция; первый аргумент не serial.
- `choice` — Форма с двумя аргументами: заголовок и элемент menu, оба как текст. Это другая операция; первый аргумент не serial.

<a name="uo-vendormenu-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-vendormenu-поведение"></a>
### Поведение

- Один аргумент вызывает bridge.UseObject. Два аргумента вызывают bridge.AddMenuHook(menu,choice,true), где true означает повторяемый hook.
- Не выполняет покупку или продажу автоматически. Открытие и выбор меню определяются сервером; зарегистрированный hook действует на следующие подходящие меню до отмены.
- Для форм menu/choice менеджер выбирает первое меню, заголовок которого содержит prompt без учёта регистра; SessionMenu выбирает первый пункт, имя которого содержит choice так же без учёта регистра. Пустой текст подходит любому; числовой текст — фрагмент имени, не индекс. Успешный выбор отправляет ответ и закрывает локальное меню. Одноразовый hook удаляется только после успешного выбора, постоянный остаётся.

<a name="uo-vendormenu-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-vendormenu-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.VendorMenu");
UO.VendorMenu("lasttarget");
```

<a name="uo-vendormenu-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Использует продавца либо регистрирует постоянный menu hook.

```csharp
if (Truth(UO.Exists("lasttarget")))
{
    UO.VendorMenu("lasttarget");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-vendormenu-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Один аргумент вызывает bridge.UseObject. Два аргумента вызывают bridge.AddMenuHook(menu,choice,true), где true означает повторяемый hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.VendorMenu("Vendor", "Buy");
    return null;
}
```

<a name="uo-vendormenu-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Не выполняет покупку или продажу автоматически. Открытие и выбор меню определяются сервером; зарегистрированный hook действует на следующие подходящие меню до отмены.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.VendorMenu("Vendor", "Buy");
        UO.Print(UO.MenuHookPresent());
        UO.CancelMenu();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-vendormenu-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-vendormenu-uovendormenuvendor--uovendormenuany"></a>
#### `UO.VendorMenu(vendor)` — `UO.VendorMenu(Any)`

**Параметры:** `vendor` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<a name="uo-vendormenu-uovendormenumenu-choice--uovendormenuanyany"></a>
#### `UO.VendorMenu(menu, choice)` — `UO.VendorMenu(Any,Any)`

**Параметры:** `menu` (Any), `choice` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeaddmenuhook): `bridge.AddMenuHook(Text(0), Text(1), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliastext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgeuseobject): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgelasttarget): `bridge.LastTarget`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "vendormenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(Text(0), Text(1), true);

                    else bridge.UseObject(Arg(0, bridge.LastTarget));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
