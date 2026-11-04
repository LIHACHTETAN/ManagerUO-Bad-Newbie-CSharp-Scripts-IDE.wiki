[Українська](UO-Topic-gameplay-settings-Part-3) · [English](EN-UO-Topic-gameplay-settings-Part-3) · [Русский](RU-UO-Topic-gameplay-settings-Part-3) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3) · [Français](FR-UO-Topic-gameplay-settings-Part-3) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3) · [Español](ES-UO-Topic-gameplay-settings-Part-3) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3) · [日本語](JA-UO-Topic-gameplay-settings-Part-3) · [한국어](KO-UO-Topic-gameplay-settings-Part-3)

# Состояние выполнения и игровые настройки — 3

[Home](RU-Home) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

[1](RU-UO-Topic-gameplay-settings) · [2](RU-UO-Topic-gameplay-settings-Part-2) · [3](RU-UO-Topic-gameplay-settings-Part-3)

- [UO.AutoloadFile](#uoautoloadfile) — выбор стартового файла.
- [UO.KeepGumpOpen](#uokeepgumpopen) — удержание игрового окна открытым.
- [UO.YokoAutoloadFile](#uoyokoautoloadfile) — выбор стартового файла.
- [UO.YokoCommandPrefix](#uoyokocommandprefix) — префикс команд чата.

---

<a name="uo-autoloadfile"></a>
## UO.AutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

<a name="uo-autoloadfile-signatures"></a>
### C#-сигнатуры

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="uo-autoloadfile-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — выбор стартового файла.

<a name="uo-autoloadfile-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `path` | `string` | Имя существующего поддерживаемого файла в каталоге Autoload текущей сессии; проверку и сохранение выполняет существующий селектор менеджера. Выбор ничего не запускает и не перезапускает. |

Параметров нет. → getter.

<a name="uo-autoloadfile-returns"></a>
### Возвращаемое значение

`string` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `"autoload.csx"`.

<a name="uo-autoloadfile-ownership"></a>
### Область действия

Это общая настройка host текущего персонажа/сессии. Она является явным исключением из локальных настроек выполнения; setter скрипта и команда чата изменяют одну проверенную конфигурацию host.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-autoloadfile-behavior"></a>
### Реальное поведение

Поддерживаются существующие `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` в пространстве Autoload менеджера. Выбор сохраняет стартовую конфигурацию и не перезапускает текущие выполнения. Отсутствующий файл вызывает ошибку.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-autoloadfile-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="uo-autoloadfile-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="uo-autoloadfile-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.YokoAutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

---

<a name="uo-keepgumpopen"></a>
## UO.KeepGumpOpen

[Українська](UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uokeepgumpopen)

<a name="uo-keepgumpopen-signatures"></a>
### C#-сигнатуры

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="uo-keepgumpopen-purpose"></a>
### Назначение

удержание игрового окна открытым.

<a name="uo-keepgumpopen-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `selector` | `object` | `"last"` — последний серверный гамп либо последний логический контейнер, если гампа нет; `"all"` — все соответствующие окна; ненулевое число — ID гампа или serial контейнера. Неизвестное окно вызывает ошибку. |
| `enabled` | `bool` | `true` отключает только клиентское автозакрытие по расстоянию; `false` возвращает его. Без этого аргумента используется `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="uo-keepgumpopen-returns"></a>
### Возвращаемое значение

`void`.

<a name="uo-keepgumpopen-ownership"></a>
### Область действия

Политика принадлежит игровой сессии и конкретным серверным окнам, а не графическому Profile. Она сохраняется после завершения скрипта и отсоединения UI; снимается соответствующей командой, закрытием окна или очисткой мира.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-keepgumpopen-behavior"></a>
### Реальное поведение

Логическая политика окон сессии управляет реальными клиентскими проверками закрытия по расстоянию. `all` действует и на следующие соответствующие окна; false для одного окна может быть исключением из all.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Серверное закрытие, удаление объекта и явное закрытие пользователем остаются действительными. Сохранённое окно не даёт доступа к серверным действиям или свежему содержимому вопреки правилам сервера.

<a name="uo-keepgumpopen-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="uo-keepgumpopen-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="uo-keepgumpopen-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)

---

<a name="uo-yokoautoloadfile"></a>
## UO.YokoAutoloadFile

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokoautoloadfile)

<a name="uo-yokoautoloadfile-signatures"></a>
### C#-сигнатуры

```csharp
string UO.YokoAutoloadFile();
void UO.YokoAutoloadFile(string path);
```

<a name="uo-yokoautoloadfile-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — выбор стартового файла.

<a name="uo-yokoautoloadfile-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `path` | `string` | Имя существующего поддерживаемого файла в каталоге Autoload текущей сессии; проверку и сохранение выполняет существующий селектор менеджера. Выбор ничего не запускает и не перезапускает. |

Параметров нет. → getter.

<a name="uo-yokoautoloadfile-returns"></a>
### Возвращаемое значение

`string` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `"autoload.csx"`.

<a name="uo-yokoautoloadfile-ownership"></a>
### Область действия

Это общая настройка host текущего персонажа/сессии. Она является явным исключением из локальных настроек выполнения; setter скрипта и команда чата изменяют одну проверенную конфигурацию host.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-yokoautoloadfile-behavior"></a>
### Реальное поведение

Поддерживаются существующие `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` в пространстве Autoload менеджера. Выбор сохраняет стартовую конфигурацию и не перезапускает текущие выполнения. Отсутствующий файл вызывает ошибку.

`YokoInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="uo-yokoautoloadfile-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
string selected = UO.YokoAutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.YokoAutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.YokoAutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.YokoAutoloadFile());
}
```

<a name="uo-yokoautoloadfile-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,YokoAutoloadFile
,YokoAutoloadFile "Autoload.csx"
```

<a name="uo-yokoautoloadfile-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings) · [UO.AutoloadFile](RU-UO-Topic-gameplay-settings-Part-3#uoautoloadfile)

---

<a name="uo-yokocommandprefix"></a>
## UO.YokoCommandPrefix

[Українська](UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uoyokocommandprefix)

<a name="uo-yokocommandprefix-signatures"></a>
### C#-сигнатуры

```csharp
string UO.YokoCommandPrefix();
void UO.YokoCommandPrefix(string value);
```

<a name="uo-yokocommandprefix-purpose"></a>
### Назначение

Без параметров читает; один параметр изменяет — префикс команд чата.

<a name="uo-yokocommandprefix-parameters"></a>
### Параметры

| Параметр | Тип | Значение |
| --- | --- | --- |
| `value` | `string` | 1–8 символов, не только пробелы, без CR/LF/TAB. Новый префикс действует для следующего ввода в чат. |

Параметров нет. → getter.

<a name="uo-yokocommandprefix-returns"></a>
### Возвращаемое значение

`string` — Текущее значение; чтение не запускает действие. Setter ничего не возвращает.

Начальное значение: `","`.

<a name="uo-yokocommandprefix-ownership"></a>
### Область действия

Это общая настройка host текущего персонажа/сессии. Она является явным исключением из локальных настроек выполнения; setter скрипта и команда чата изменяют одну проверенную конфигурацию host.

Подробнее: [состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings).

<a name="uo-yokocommandprefix-behavior"></a>
### Реальное поведение

Префикс выбирает существующий разбор команд чата. Его смена не отправляет речь на игровой сервер и не превращает обычный текст в код C#.

`Profile.YokoCommandPrefix → YokoInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="uo-yokocommandprefix-examples"></a>
### Самостоятельные примеры

Перед запуском замените демонстрационные serial или имена своими. Каждый блок — полный отдельный `.csx` без скрытой обёртки.

```csharp
string prefix = UO.YokoCommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.YokoCommandPrefix();
try
{
    UO.YokoCommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.YokoCommandPrefix());
}
finally
{
    UO.YokoCommandPrefix(previous);
}
```

<a name="uo-yokocommandprefix-chat"></a>
### Через чат

Используйте действующий префикс чата (изначально `,`). Параметры разделяются пробелами. Getter печатает значение, setter не печатает результата. Для bool допустимы `true`/`false` и `1`/`0`. Строки с пробелами и весь JSON заключайте в кавычки. C# и чат используют один native registry.

```text
,YokoCommandPrefix
,YokoCommandPrefix "!"
```

<a name="uo-yokocommandprefix-related"></a>
### Связанные команды

[Состояние выполнения и игровые настройки](RU-Script-Gameplay-Settings)
