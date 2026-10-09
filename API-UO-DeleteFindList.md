# UO.DeleteFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет все определения, совпадающие с указанным префиксом list, list/type или list/type/color. Позволяет убрать один вид предметов или конкретный hue, сохранив остальные правила набора.

## Точный синтаксис

```text
UO.DeleteFindList(list:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any) -> Unit
UO.DeleteFindList(list:Any, type:Any, color:Any) -> Unit
```

## Параметры

- `list` — Имя набора правил, например "loot". Передавайте строку без |: этот знак используется внутри записи как разделитель. Регистр имени не учитывается. Это не serial контейнера и не массив найденных предметов.
- `type` — Graphic/type предмета либо body mobile, а не его serial. Обычно Integer 0..65535, включая 0x0EED; -1 или 0xFFFF означают любой type при поиске. Указывайте одно значение на запись. Несколько типов добавляются отдельными вызовами. Для удаления сравнивается текст поля; пропуск удаляет все записи имени.
- `color` — Hue предмета/тела, не RGB. Integer 0..65535; 0 — обычный hue 0, -1 или 0xFFFF — любой. В AddFindList пропуск color означает любой hue при поиске. Для удаления это буквальное поле, не wildcard: -1 удаляет только записи с явно сохранённым -1. Пропуск color удаляет все записи list/type независимо от hue.

## Возвращает

Unit: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на TRUE/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

## Поведение

- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- DeleteFindList(list,type,-1) не удаляет двухпараметрическую запись AddFindList(list,type): у неё нет третьего поля. Совпавшие дубликаты удаляются все; несуществующее совпадение ничего не меняет.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. ExecuteLegacyManualAlias

В ветви deletefindlist вызывает RemoveAll для группы AddFindList.

Не трогает результаты последнего поиска.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. LegacyListEntryMatches

Разбивает сохранённую запись по | и сравнивает столько первых полей, сколько передано аргументов.

Сравнение строк без учёта регистра; числовые представления не нормализуются.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `LegacyListEntryMatches`.

Удаляются правила, а не найденные объекты; для перемещения предметов нужен отдельный вызов.


## Примеры

### Исключить все окраски одного типа

```vb
SUB Main()
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0EED, 0x0044)
    UO.AddFindList("loot", 0x0F7A)
    UO.DeleteFindList("loot", 0x0EED)
    # В loot остаётся 0x0F7A; поиск по имени всё ещё допустим.
    VAR found = UO.FindList("loot", "backpack")
    IF found <> "" THEN
        UO.AddObject("remaining_supply", found)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Два аргумента удаляют обе записи золота: и любой hue, и hue 0x0044.

### Убрать только один hue

```vb
SUB Main()
    UO.ClearFindList("colors")
    UO.AddFindList("colors", 0x0EED, 0)
    UO.AddFindList("colors", 0x0EED, 0x0044)
    # Удаляем только правило hue 0x0044, оставляем правило hue 0.
    UO.DeleteFindList("colors", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Разбор параметров и выполнения:**

- Три аргумента: colors, graphic золота, конкретный hue. Остаётся только hue 0. В других наборах такой graphic не удаляется.

### Удалить набор целиком и создать замену

```vb
SUB Main()
    UO.AddFindList("old", 0x0190)
    UO.AddFindList("old", 0x0191)
    UO.DeleteFindList("OLD")
    # Больше не вызываем FindList("old"): это уже неизвестное имя.
    UO.AddFindList("new_watch", 0x0190, -1)
    UO.AddFindList("new_watch", 0x0191, -1)
    UO.InfoFindList()
END SUB
```

**Разбор параметров и выполнения:**

- Один аргумент удаляет все записи old. Если правила задавались строкой "0x0190", удаляйте той же строкой либо удалите набор по имени.

---

[ru](API-UO-DeleteFindList) · [en](API-UO-DeleteFindList-en) · [uk](API-UO-DeleteFindList-uk) · [de](API-UO-DeleteFindList-de) · [fr](API-UO-DeleteFindList-fr) · [it](API-UO-DeleteFindList-it) · [es](API-UO-DeleteFindList-es) · [zh-tw](API-UO-DeleteFindList-zh-tw) · [ja](API-UO-DeleteFindList-ja) · [ko](API-UO-DeleteFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
