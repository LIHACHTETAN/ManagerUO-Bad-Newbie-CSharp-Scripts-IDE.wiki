# UO.Attack

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Направляет запрос атаки на конкретный serial. Подходит, когда цель уже выбрана пользователем или найдена другой командой; самостоятельного поиска по одежде/дистанции здесь нет.

## Точный синтаксис

```text
UO.Attack(ObjID:Any) -> Unit
UO.Attack(id:Integer) -> Unit
UO.Attack(id:String) -> Unit
```

## Параметры

- `id` — Serial mobile: Integer, десятичная/hex-строка либо разрешаемое имя объекта (например lasttarget или имя AddObject). Не graphic/type и не название класса. Обязательный аргумент; 0 не является командой остановки боя. Для выбора цели без её ID используйте поиск или игровой target.
- `ObjID` — Serial mobile: Integer, десятичная/hex-строка либо разрешаемое имя объекта (например lasttarget или имя AddObject). Не graphic/type и не название класса. Обязательный аргумент; 0 не является командой остановки боя. Для выбора цели без её ID используйте поиск или игровой target.

## Возвращает

Unit — значения нет. Пишите UO.Attack(enemy) отдельной строкой, не VAR result=UO.Attack(...). Завершение вызова не подтверждает попадание, урон или согласие сервера.

## Поведение

- Сам по себе вызов не отбрасывает мёртвых, далёких, self, союзников, пустой serial или предметы. Проверяйте выбранную цель; предпочтительнее отфильтрованный mobile из GetMobiles/FindMan.
- Используется штатный GameActions.Attack: возможен вопрос о криминальной атаке при EnabledCriminalActionQuery. При обычном ходе обновляются LastAttack/NewTargetSystemSerial и отправляется пакет запроса атаки.
- Команда не включает WarMode отдельно, не выполняет двойной клик мышью, не прокладывает маршрут, не запускает цикл повторных атак. Обработка боевого режима и дальнейшего боя зависит от сервера.
- Для строки неизвестного объектного имени возможна ошибка разрешения. Проверка Exists доказывает наличие объекта, но не то, что это mobile; GetMobiles выдаёт именно mobiles.

### Внутренние функции: последовательность выполнения

Ниже описана реализация этого движка. Имена внутренних методов не являются дополнительными командами BASIC.

#### 1. Attack

Строковая форма разрешает имя в serial; числовая передаёт ID клиенту.

Возвращаемого значения нет.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Attack`.

#### 2. Attack

На игровом потоке вызывает GameActions.Attack.

Применяются штатное подтверждение криминального действия и отправка запроса.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Attack`.

Прицел пользователя, сортировка и подбор экипировки не являются частью этой команды.


## Примеры

### Атаковать последнюю выбранную живую цель после проверки

```vb
SUB Main()
    VAR selected = UO.LastTarget()
    # LastTarget returns an Integer, matching the IDs in the array below.
    # Ищем этот ID среди живых видимых mobiles, разрешённых по notoriety.
    VAR allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(allowed)
        IF allowed[i] = selected THEN
            UO.Attack(selected)
            RETURN
        END IF
        i += 1
    WEND
    UO.Print("Selected target does not pass the filters")
END SUB
```

**Разбор параметров и выполнения:**

- lasttarget может быть предметом или дружественным персонажем. Список allowed исключает эти случаи; Attack вызывается максимум один раз.

### Сначала найти Enemy, затем атаковать при доступной высоте

```vb
SUB Main()
    # FindMan: статус=5, радиус=6, nearest=true, maxZ=4, любой body/hue.
    VAR enemy = UO.FindMan(5, 6, true, 4, -1, -1, false)
    IF enemy = 0 THEN
        RETURN
    END IF
    IF UO.IsDead(enemy) = 0 THEN
        UO.AddObject("enemy", enemy)
        UO.Attack(enemy)
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- FindMan возвращает serial и не атакует. Проверка IsDead добавлена отдельно, потому что у FindMan нет aliveOnly.

### Ближайшая цель с отдельной проверкой геометрии

```vb
SUB Main()
    VAR targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true)
    VAR i = 0
    WHILE i < GetArrayLength(targets)
        VAR enemy = targets[i]
        # Все семь аргументов CheckLOS: откуда, куда, номер карты.
        IF UO.CheckLOS(UO.GetX(self), UO.GetY(self), UO.GetZ(self), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum()) THEN
            UO.Attack(enemy)
            RETURN
        END IF
        i += 1
    WEND
END SUB
```

**Разбор параметров и выполнения:**

- GetMobiles уже упорядочен nearest=true. Если перед первой целью стена, проверяется следующая; наличие visibleOnly само по себе не заменяет CheckLOS. Серверная проверка может отличаться.

---

[ru](API-UO-Attack) · [en](API-UO-Attack-en) · [uk](API-UO-Attack-uk) · [de](API-UO-Attack-de) · [fr](API-UO-Attack-fr) · [it](API-UO-Attack-it) · [es](API-UO-Attack-es) · [zh-tw](API-UO-Attack-zh-tw) · [ja](API-UO-Attack-ja) · [ko](API-UO-Attack-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
