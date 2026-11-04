[Українська](UO-Topic-gameplay-settings-Part-2) · [English](EN-UO-Topic-gameplay-settings-Part-2) · [Русский](RU-UO-Topic-gameplay-settings-Part-2) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2) · [Français](FR-UO-Topic-gameplay-settings-Part-2) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2) · [Español](ES-UO-Topic-gameplay-settings-Part-2) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2) · [日本語](JA-UO-Topic-gameplay-settings-Part-2) · [한국어](KO-UO-Topic-gameplay-settings-Part-2)

# Состояние выполнения и игровые настройки — 2

[Home](RU-Home) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

[1](RU-UO-Topic-gameplay-settings) · [2](RU-UO-Topic-gameplay-settings-Part-2) · [3](RU-UO-Topic-gameplay-settings-Part-3)

- [UO.BackNewbieAutoBuyDelay](#uobacknewbieautobuydelay) — задержка автоматической покупки.
- [UO.BackNewbieAutoBuyEnabled](#uobacknewbieautobuyenabled) — автоматическая покупка.
- [UO.BackNewbieAutoBuyLists](#uobacknewbieautobuylists) — списки правил покупки.
- [UO.BackNewbieAutoBuyRules](#uobacknewbieautobuyrules) — правила покупки.
- [UO.BackNewbieAutoLootBagSerial](#uobacknewbieautolootbagserial) — сумка для добычи.
- [UO.BackNewbieAutoLootDelay](#uobacknewbieautolootdelay) — задержка сбора добычи.
- [UO.BackNewbieAutoLootEnabled](#uobacknewbieautolootenabled) — автоматический сбор добычи.
- [UO.BackNewbieAutoLootFromGround](#uobacknewbieautolootfromground) — сбор с земли.
- [UO.BackNewbieAutoLootLists](#uobacknewbieautolootlists) — списки правил добычи.
- [UO.BackNewbieAutoLootRange](#uobacknewbieautolootrange) — радиус сбора добычи.
- [UO.BackNewbieAutoLootRules](#uobacknewbieautolootrules) — правила добычи.
- [UO.BackNewbieAutoSellDelay](#uobacknewbieautoselldelay) — задержка автоматической продажи.
- [UO.BackNewbieAutoSellEnabled](#uobacknewbieautosellenabled) — автоматическая продажа.
- [UO.BackNewbieAutoSellLists](#uobacknewbieautoselllists) — списки правил продажи.
- [UO.BackNewbieAutoSellRules](#uobacknewbieautosellrules) — правила продажи.

---

<a name="uo-backnewbieautobuydelay"></a>
## UO.BackNewbieAutoBuyDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay)

<a name="uo-backnewbieautobuydelay-signatures"></a>
### C#-сигнатуры

```csharp
int UO.BackNewbieAutoBuyDelay();
void UO.BackNewbieAutoBuyDelay(int value);
```

<a name="uo-backnewbieautobuydelay-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — задержка автоматической покупки.

<a name="uo-backnewbieautobuydelay-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | задержка автоматической покупки. миллисекунды. Значение ограничивается диапазоном 0…65535. |

Параметров нет. → getter.

<a name="uo-backnewbieautobuydelay-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `3`.

<a name="uo-backnewbieautobuydelay-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuydelay-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautobuydelay-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.BackNewbieAutoBuyDelay();
UO.Print("BackNewbieAutoBuyDelay: " + current);
```

```csharp
UO.BackNewbieAutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="uo-backnewbieautobuydelay-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoBuyDelay
,BackNewbieAutoBuyDelay 250
```

<a name="uo-backnewbieautobuydelay-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuyenabled"></a>
## UO.BackNewbieAutoBuyEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled)

<a name="uo-backnewbieautobuyenabled-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.BackNewbieAutoBuyEnabled();
void UO.BackNewbieAutoBuyEnabled(bool value);
```

<a name="uo-backnewbieautobuyenabled-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — автоматическая покупка.

<a name="uo-backnewbieautobuyenabled-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-backnewbieautobuyenabled-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-backnewbieautobuyenabled-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyenabled-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="uo-backnewbieautobuyenabled-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoBuyEnabled
,BackNewbieAutoBuyEnabled true
```

<a name="uo-backnewbieautobuyenabled-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [UO.BackNewbieAutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautobuylists"></a>
## UO.BackNewbieAutoBuyLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

<a name="uo-backnewbieautobuylists-signatures"></a>
### C#-сигнатуры

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoBuyLists();
void UO.BackNewbieAutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautobuylists-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — списки правил покупки.

<a name="uo-backnewbieautobuylists-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case. |

Параметров нет. → getter.

<a name="uo-backnewbieautobuylists-returns"></a>
### Возвращаемое значение

`GameplayRuleList[]` — В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Начальное значение: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautobuylists-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuylists-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

<a name="uo-backnewbieautobuylists-fields"></a>
### Поля элемента

| C# / JSON | Тип | Значение |
| --- | --- | --- |
| `Id` / `id` | `string` | ID списка; изначально default. |
| `Name` / `name` | `string` | Подпись правила, не фильтр имени. |
| `Enabled` / `enabled` | `bool` | `true` включает указанную политику; `false` отключает её. |


<a name="uo-backnewbieautobuylists-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoBuyLists
,BackNewbieAutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautobuylists-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautobuyrules"></a>
## UO.BackNewbieAutoBuyRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

<a name="uo-backnewbieautobuyrules-signatures"></a>
### C#-сигнатуры

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoBuyRules();
void UO.BackNewbieAutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautobuyrules-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — правила покупки.

<a name="uo-backnewbieautobuyrules-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case. |

Параметров нет. → getter.

<a name="uo-backnewbieautobuyrules-returns"></a>
### Возвращаемое значение

`GameplayItemRule[]` — В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Начальное значение: `[]`.

<a name="uo-backnewbieautobuyrules-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautobuyrules-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

<a name="uo-backnewbieautobuyrules-fields"></a>
### Поля элемента

| C# / JSON | Тип | Значение |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID списка; изначально default. |
| `Name` / `name` | `string` | Подпись правила, не фильтр имени. |
| `Graphic` / `graphic` | `ushort` | Точный graphic/type предмета 0…65535, не serial. |
| `Hue` / `hue` | `ushort` | Точный цвет 0…65535 при AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true принимает любой цвет. |
| `Amount` / `amount` | `ushort` | 0 — весь доступный стос; иначе предел количества. У продавца предел общий для строк этого правила в одном предложении. |
| `MaxPrice` / `max_price` | `uint` | Максимальная цена единицы в предложении продавца; 0 — без предела. Для добычи не используется. |
| `MatchName` / `match_name` | `string` | Необязательный фрагмент названия без учёта регистра; пусто — любое название. |
| `Enabled` / `enabled` | `bool` | Правило действует только при true и Enabled=true у соответствующего списка. |


<a name="uo-backnewbieautobuyrules-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoBuyRules
,BackNewbieAutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautobuyrules-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuylists)

---

<a name="uo-backnewbieautolootbagserial"></a>
## UO.BackNewbieAutoLootBagSerial

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootbagserial)

<a name="uo-backnewbieautolootbagserial-signatures"></a>
### C#-сигнатуры

```csharp
uint UO.BackNewbieAutoLootBagSerial();
void UO.BackNewbieAutoLootBagSerial(uint value);
```

<a name="uo-backnewbieautolootbagserial-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — сумка для добычи.

<a name="uo-backnewbieautolootbagserial-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `uint` | Загруженный serial контейнера; `0` означает текущий рюкзак. Неизвестная или неподходящая сумка не становится доступной через setter. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootbagserial-returns"></a>
### Возвращаемое значение

`uint` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `0`.

<a name="uo-backnewbieautolootbagserial-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootbagserial-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="uo-backnewbieautolootbagserial-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootBagSerial
,BackNewbieAutoLootBagSerial 0u
```

<a name="uo-backnewbieautolootbagserial-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootdelay"></a>
## UO.BackNewbieAutoLootDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay)

<a name="uo-backnewbieautolootdelay-signatures"></a>
### C#-сигнатуры

```csharp
int UO.BackNewbieAutoLootDelay();
void UO.BackNewbieAutoLootDelay(int value);
```

<a name="uo-backnewbieautolootdelay-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — задержка сбора добычи.

<a name="uo-backnewbieautolootdelay-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | задержка сбора добычи. миллисекунды. Значение ограничивается диапазоном 0…10000. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootdelay-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `600`.

<a name="uo-backnewbieautolootdelay-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootdelay-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautolootdelay-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.BackNewbieAutoLootDelay();
UO.Print("BackNewbieAutoLootDelay: " + current);
```

```csharp
UO.BackNewbieAutoLootDelay(750);
UO.Print("Applied: " + UO.BackNewbieAutoLootDelay());
```

<a name="uo-backnewbieautolootdelay-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootDelay
,BackNewbieAutoLootDelay 750
```

<a name="uo-backnewbieautolootdelay-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootenabled"></a>
## UO.BackNewbieAutoLootEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled)

<a name="uo-backnewbieautolootenabled-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.BackNewbieAutoLootEnabled();
void UO.BackNewbieAutoLootEnabled(bool value);
```

<a name="uo-backnewbieautolootenabled-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — автоматический сбор добычи.

<a name="uo-backnewbieautolootenabled-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootenabled-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-backnewbieautolootenabled-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootenabled-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`YokoGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="uo-backnewbieautolootenabled-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootEnabled
,BackNewbieAutoLootEnabled true
```

<a name="uo-backnewbieautolootenabled-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [UO.BackNewbieAutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautolootfromground"></a>
## UO.BackNewbieAutoLootFromGround

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootfromground)

<a name="uo-backnewbieautolootfromground-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.BackNewbieAutoLootFromGround();
void UO.BackNewbieAutoLootFromGround(bool value);
```

<a name="uo-backnewbieautolootfromground-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — сбор с земли.

<a name="uo-backnewbieautolootfromground-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootfromground-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-backnewbieautolootfromground-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootfromground-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootfromground-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootFromGround
,BackNewbieAutoLootFromGround true
```

<a name="uo-backnewbieautolootfromground-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootlists"></a>
## UO.BackNewbieAutoLootLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

<a name="uo-backnewbieautolootlists-signatures"></a>
### C#-сигнатуры

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoLootLists();
void UO.BackNewbieAutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautolootlists-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — списки правил добычи.

<a name="uo-backnewbieautolootlists-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootlists-returns"></a>
### Возвращаемое значение

`GameplayRuleList[]` — В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Начальное значение: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautolootlists-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootlists-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

<a name="uo-backnewbieautolootlists-fields"></a>
### Поля элемента

| C# / JSON | Тип | Значение |
| --- | --- | --- |
| `Id` / `id` | `string` | ID списка; изначально default. |
| `Name` / `name` | `string` | Подпись правила, не фильтр имени. |
| `Enabled` / `enabled` | `bool` | `true` включает указанную политику; `false` отключает её. |


<a name="uo-backnewbieautolootlists-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootLists
,BackNewbieAutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautolootlists-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrange"></a>
## UO.BackNewbieAutoLootRange

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrange)

<a name="uo-backnewbieautolootrange-signatures"></a>
### C#-сигнатуры

```csharp
int UO.BackNewbieAutoLootRange();
void UO.BackNewbieAutoLootRange(int value);
```

<a name="uo-backnewbieautolootrange-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — радиус сбора добычи.

<a name="uo-backnewbieautolootrange-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | радиус сбора добычи. клетки мира. Значение ограничивается диапазоном 0…30. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootrange-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `2`.

<a name="uo-backnewbieautolootrange-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrange-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="uo-backnewbieautolootrange-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.BackNewbieAutoLootRange();
UO.Print("BackNewbieAutoLootRange: " + current);
```

```csharp
UO.BackNewbieAutoLootRange(3);
UO.Print("Applied: " + UO.BackNewbieAutoLootRange());
```

<a name="uo-backnewbieautolootrange-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootRange
,BackNewbieAutoLootRange 3
```

<a name="uo-backnewbieautolootrange-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

---

<a name="uo-backnewbieautolootrules"></a>
## UO.BackNewbieAutoLootRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootrules)

<a name="uo-backnewbieautolootrules-signatures"></a>
### C#-сигнатуры

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoLootRules();
void UO.BackNewbieAutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautolootrules-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — правила добычи.

<a name="uo-backnewbieautolootrules-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case. |

Параметров нет. → getter.

<a name="uo-backnewbieautolootrules-returns"></a>
### Возвращаемое значение

`GameplayItemRule[]` — В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Начальное значение: `[]`.

<a name="uo-backnewbieautolootrules-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautolootrules-behavior"></a>
### Реальное поведение

Отдельный контроллер на тактах сессии проверяет уже загруженные предметы и включённые правила. Нужен доступный контейнер/труп либо разрешённый сбор с земли и подходящий рюкзак. Getter не загружает скрытое содержимое; перенос подтверждает сервер. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

<a name="uo-backnewbieautolootrules-fields"></a>
### Поля элемента

| C# / JSON | Тип | Значение |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID списка; изначально default. |
| `Name` / `name` | `string` | Подпись правила, не фильтр имени. |
| `Graphic` / `graphic` | `ushort` | Точный graphic/type предмета 0…65535, не serial. |
| `Hue` / `hue` | `ushort` | Точный цвет 0…65535 при AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true принимает любой цвет. |
| `Amount` / `amount` | `ushort` | 0 — весь доступный стос; иначе предел количества. У продавца предел общий для строк этого правила в одном предложении. |
| `MaxPrice` / `max_price` | `uint` | Максимальная цена единицы в предложении продавца; 0 — без предела. Для добычи не используется. |
| `MatchName` / `match_name` | `string` | Необязательный фрагмент названия без учёта регистра; пусто — любое название. |
| `Enabled` / `enabled` | `bool` | Правило действует только при true и Enabled=true у соответствующего списка. |


<a name="uo-backnewbieautolootrules-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoLootRules
,BackNewbieAutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautolootrules-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoLootEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootenabled) · [UO.BackNewbieAutoLootDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootdelay) · [UO.BackNewbieAutoLootLists](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautolootlists)

---

<a name="uo-backnewbieautoselldelay"></a>
## UO.BackNewbieAutoSellDelay

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselldelay)

<a name="uo-backnewbieautoselldelay-signatures"></a>
### C#-сигнатуры

```csharp
int UO.BackNewbieAutoSellDelay();
void UO.BackNewbieAutoSellDelay(int value);
```

<a name="uo-backnewbieautoselldelay-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — задержка автоматической продажи.

<a name="uo-backnewbieautoselldelay-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `int` | задержка автоматической продажи. миллисекунды. Значение ограничивается диапазоном 0…65535. |

Параметров нет. → getter.

<a name="uo-backnewbieautoselldelay-returns"></a>
### Возвращаемое значение

`int` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `3`.

<a name="uo-backnewbieautoselldelay-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselldelay-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="uo-backnewbieautoselldelay-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
int current = UO.BackNewbieAutoSellDelay();
UO.Print("BackNewbieAutoSellDelay: " + current);
```

```csharp
UO.BackNewbieAutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="uo-backnewbieautoselldelay-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoSellDelay
,BackNewbieAutoSellDelay 250
```

<a name="uo-backnewbieautoselldelay-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellenabled"></a>
## UO.BackNewbieAutoSellEnabled

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellenabled)

<a name="uo-backnewbieautosellenabled-signatures"></a>
### C#-сигнатуры

```csharp
bool UO.BackNewbieAutoSellEnabled();
void UO.BackNewbieAutoSellEnabled(bool value);
```

<a name="uo-backnewbieautosellenabled-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — автоматическая продажа.

<a name="uo-backnewbieautosellenabled-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `bool` | `true` включает указанную политику; `false` отключает её. |

Параметров нет. → getter.

<a name="uo-backnewbieautosellenabled-returns"></a>
### Возвращаемое значение

`bool` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `false`.

<a name="uo-backnewbieautosellenabled-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellenabled-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`YokoGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="uo-backnewbieautosellenabled-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoSellEnabled
,BackNewbieAutoSellEnabled true
```

<a name="uo-backnewbieautosellenabled-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautoselllists"></a>
## UO.BackNewbieAutoSellLists

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautoselllists)

<a name="uo-backnewbieautoselllists-signatures"></a>
### C#-сигнатуры

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.BackNewbieAutoSellLists();
void UO.BackNewbieAutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="uo-backnewbieautoselllists-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — списки правил продажи.

<a name="uo-backnewbieautoselllists-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case. |

Параметров нет. → getter.

<a name="uo-backnewbieautoselllists-returns"></a>
### Возвращаемое значение

`GameplayRuleList[]` — В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Начальное значение: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="uo-backnewbieautoselllists-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautoselllists-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

<a name="uo-backnewbieautoselllists-fields"></a>
### Поля элемента

| C# / JSON | Тип | Значение |
| --- | --- | --- |
| `Id` / `id` | `string` | ID списка; изначально default. |
| `Name` / `name` | `string` | Подпись правила, не фильтр имени. |
| `Enabled` / `enabled` | `bool` | `true` включает указанную политику; `false` отключает её. |


<a name="uo-backnewbieautoselllists-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoSellLists
,BackNewbieAutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="uo-backnewbieautoselllists-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)

---

<a name="uo-backnewbieautosellrules"></a>
## UO.BackNewbieAutoSellRules

[Українська](UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uobacknewbieautosellrules)

<a name="uo-backnewbieautosellrules-signatures"></a>
### C#-сигнатуры

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.BackNewbieAutoSellRules();
void UO.BackNewbieAutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="uo-backnewbieautosellrules-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — правила продажи.

<a name="uo-backnewbieautosellrules-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case. |

Параметров нет. → getter.

<a name="uo-backnewbieautosellrules-returns"></a>
### Возвращаемое значение

`GameplayItemRule[]` — В C# используется типизированный массив: getter возвращает отдельную копию, setter заменяет весь массив. Изменение полученного объекта само по себе не меняет автоматизацию. В чате передаётся JSON с именами полей snake_case.

Начальное значение: `[]`.

<a name="uo-backnewbieautosellrules-ownership"></a>
### Область действия

Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область.

Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-backnewbieautosellrules-behavior"></a>
### Реальное поведение

Контроллер обрабатывает фактическое предложение продавца от сервера, применяет пределы количества/цены и отправляет запрос покупки/продажи. Getter не открывает торговлю. Задержка назначается после запроса, не является Wait и не переносит уже назначенное время. Автоматизация скрипта прекращается после завершения его выполнения или Stop. Оставляйте выполнение активным на время нужных действий; скрипт, который только задаёт правила и возвращается, не оставляет фоновый контроллер.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Исполняются правила всех включённых списков (`Enabled=true`), независимо от списка, открытого в GUI-редакторе. Список `default` сохраняется; потерянные ссылки восстанавливаются как выключенные списки.

<a name="uo-backnewbieautosellrules-fields"></a>
### Поля элемента

| C# / JSON | Тип | Значение |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | ID списка; изначально default. |
| `Name` / `name` | `string` | Подпись правила, не фильтр имени. |
| `Graphic` / `graphic` | `ushort` | Точный graphic/type предмета 0…65535, не serial. |
| `Hue` / `hue` | `ushort` | Точный цвет 0…65535 при AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true принимает любой цвет. |
| `Amount` / `amount` | `ushort` | 0 — весь доступный стос; иначе предел количества. У продавца предел общий для строк этого правила в одном предложении. |
| `MaxPrice` / `max_price` | `uint` | Максимальная цена единицы в предложении продавца; 0 — без предела. Для добычи не используется. |
| `MatchName` / `match_name` | `string` | Необязательный фрагмент названия без учёта регистра; пусто — любое название. |
| `Enabled` / `enabled` | `bool` | Правило действует только при true и Enabled=true у соответствующего списка. |


<a name="uo-backnewbieautosellrules-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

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
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,BackNewbieAutoSellRules
,BackNewbieAutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="uo-backnewbieautosellrules-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.BackNewbieAutoBuyEnabled](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyenabled) · [UO.BackNewbieAutoBuyDelay](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuydelay) · [UO.BackNewbieAutoBuyRules](RU-UO-Topic-gameplay-settings-Part-2#uobacknewbieautobuyrules)
