# UO.InfoFindList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Выводит сохранённые определения AddFindList в локальный журнал клиента. Полезна для проверки имени, порядка, type и hue после добавления или удаления правил. Не показывает объекты, найденные в мире.

## Точный синтаксис

```text
UO.InfoFindList() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit: возвращаемого значения нет. Не присваивайте вызов переменной и не проверяйте его на TRUE/1. Состояние определений можно вывести UO.InfoFindList(); сам поиск запускается отдельно через UO.FindList().

## Поведение

- Не принимает аргументов; печатает все наборы текущего runtime одной строкой.
- В записи list|type|color цвет отсутствует, если AddFindList вызывали с двумя аргументами. Между записями используется " | ". Числовые литералы отображаются десятичным текстом; порядок соответствует добавлению.
- Не запускает FindList и не меняет FindItem/FindCount. Для пустого хранилища в канал сообщений передаётся пустая строка; это не явное сообщение "список пуст".
- Определения находятся в состоянии данного скриптового runtime. Самостоятельный другой runtime имеет свой набор; закрытие окна IDE не является очисткой этих правил. Это не файл настроек и не список глобальных объектов игры.
- AddFindList дописывает запись в конец; повторения не удаляются. Для повторной подготовки своего набора сначала вызывайте ClearFindList("имя"). Изменение определений не очищает уже полученные FindItem/FindCount/GetFoundItems.
- Запись хранит текстовые поля. Числовой литерал 0x0EED сохраняется как "3821", строка "0x0EED" — как "0x0EED". Поиск преобразует оба варианта в число, а DeleteFindList сравнивает именно сохранённый текст. Используйте одинаковую форму при добавлении и удалении.
- Неизвестное имя в FindList не является пустым зарегистрированным набором: движок пытается разобрать его как список числовых типов. Нечисловое имя вызывает ошибку преобразования. После удаления последней записи создайте новый набор до поиска по этому имени.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. ExecuteLegacyManualAlias

Соединяет сохранённые строки группы AddFindList через " | ".

Полученный текст передаёт в SystemMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SystemMessage

Отправляет текст через bridge.Print с systemMessageColor.

FontColor используется другой командой, UO.UOAMessage.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SystemMessage`.

Для машинной обработки результатов поиска используйте GetFoundItems, а не разбор текста InfoFindList.


## Примеры

### Проверить созданные правила

```vb
SUB BuildLoot()
    # Очистка только нашего набора предотвращает дубликаты при повторном вызове.
    UO.ClearFindList("loot")
    UO.AddFindList("loot", 0x0EED, -1)
    UO.AddFindList("loot", 0x0F7A, -1)
END SUB

SUB Main()
    BuildLoot()
    UO.InfoFindList()
END SUB
```

**Разбор параметров и выполнения:**

- Для этого набора видна строка loot|3821|-1 | loot|3962|-1: 3821 = 0x0EED, 3962 = 0x0F7A. Это type, а не serial найденной вещи.

### Сравнить определения до и после удаления

```vb
SUB Main()
    UO.ClearFindList("check")
    UO.AddFindList("check", 0x0EED, 0)
    UO.AddFindList("check", 0x0EED, 0x0044)
    UO.Print("Before:")
    # Здесь выводятся определения, даже если таких вещей в мире нет.
    UO.InfoFindList()
    UO.DeleteFindList("check", 0x0EED, 0x0044)
    UO.Print("After:")
    UO.InfoFindList()
END SUB
```

**Разбор параметров и выполнения:**

- Вывод Before/After позволяет увидеть удаление только одной окраски; другие именованные наборы также будут показаны, если существуют.

### Различить правила и фактическое наличие вещей

```vb
SUB Main()
    UO.ClearFindList("stock")
    UO.AddFindList("stock", 0x0EED)
    # Сначала описание правил, затем отдельный поиск в рюкзаке.
    UO.InfoFindList()
    VAR first = UO.FindList("stock", "backpack")
    IF first = "" THEN
        UO.Print("Rule exists, but no matching item is loaded")
    ELSE
        UO.Print("Objects: " + CStr(UO.FindCount()))
        UO.Print("Units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Наличие строки stock|3821 подтверждает правило, но не наличие золота. Количество serial и сумма единиц читаются после успешного поиска.

---

[ru](API-UO-InfoFindList) · [en](API-UO-InfoFindList-en) · [uk](API-UO-InfoFindList-uk) · [de](API-UO-InfoFindList-de) · [fr](API-UO-InfoFindList-fr) · [it](API-UO-InfoFindList-it) · [es](API-UO-InfoFindList-es) · [zh-tw](API-UO-InfoFindList-zh-tw) · [ja](API-UO-InfoFindList-ja) · [ko](API-UO-InfoFindList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
