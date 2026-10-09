# UO.ClearFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Удаляет определения одного именованного набора поиска или всех наборов AddFindList текущего runtime. Используется перед повторной настройкой фильтров, чтобы правила не накапливались.

## Точный синтаксис

```text
UO.ClearFindList() -> Unit
UO.ClearFindList(list:Any) -> Unit
```

## Параметры

- `list` — Имя набора правил, например "loot". Передавайте строку без |: этот знак используется внутри записи как разделитель. Регистр имени не учитывается. Это не serial контейнера и не массив найденных предметов. Если аргумент отсутствует, удаляются ВСЕ определения AddFindList в этом runtime.

## Возвращает

Unit: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на TRUE/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

## Поведение

- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- Несуществующее имя безопасно: ничего не удаляется. Команда не удаляет игровые предметы, не очищает Ignore и не отменяет движение.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. RegisterLegacyManualAliases

Регистрирует имя и допустимое число аргументов.

Все формы этой команды возвращают Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `RegisterLegacyManualAliases`.

#### 2. ExecuteLegacyManualAlias

Без аргументов выполняет Clear всей группы; с list удаляет строки с совпадающим первым полем.

Работает с группой AddFindList в state.LegacyLists текущего runtime; не отправляет игровые пакеты.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

Примеры ниже показывают реальное использование определений. Внутренние имена C# не вызываются из BASIC.


## Примеры

### Повторная настройка одного набора

```vb
SUB BuildLoot()
    # Очистка только нашего набора предотвращает дубликаты при повторном вызове.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    # Второй вызов заменит те же правила, а не добавит ещё два.
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Разбор параметров и выполнения:**

- Внутри BuildLoot очищается только loot. Другие именованные наборы этого скрипта сохраняются.

### Заменить сезонный набор, сохранить запасной

```vb
SUB Main()
    UO.AddFindList("reserve", 0x0EED)
    UO.AddFindList("season", 0x0F7A)
    # Имя сравнивается без учёта регистра; reserve сохраняется.
    UO.ClearFindList("SEASON")
    UO.AddFindList("season", 0x0EED, 0x0044)
    UO.InfoFindList()
END SUB
```

**Разбор параметров и выполнения:**

- Регистр SEASON не важен. reserve остаётся; в season теперь только новый type/hue. После очистки сначала добавляется запись, затем разрешён поиск по имени.

### Полный сброс перед новым режимом скрипта

```vb
SUB Main()
    UO.AddFindList("old_loot", 0x0EED)
    UO.AddFindList("old_watch", 0x0190)
    UO.AddFindList("old_watch", 0x0191)
    # Без аргумента: намеренно удаляем оба набора.
    UO.ClearFindList()
    UO.AddFindList("current", 0x0F7A, -1)
    VAR found = UO.FindList("current", "backpack")
    IF found <> "" THEN
        UO.AddObject("current_supply", found)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- ClearFindList() действует на все определения текущего runtime, поэтому для библиотечной процедуры обычно лучше форма с собственным именем.

---

[ru](API-UO-ClearFindList) · [en](API-UO-ClearFindList-en) · [uk](API-UO-ClearFindList-uk) · [de](API-UO-ClearFindList-de) · [fr](API-UO-ClearFindList-fr) · [it](API-UO-ClearFindList-it) · [es](API-UO-ClearFindList-es) · [zh-tw](API-UO-ClearFindList-zh-tw) · [ja](API-UO-ClearFindList-ja) · [ko](API-UO-ClearFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
