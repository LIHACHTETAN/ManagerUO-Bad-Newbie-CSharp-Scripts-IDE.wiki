# UO.WaitTargetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Готовит координатную цель с необязательной графикой тайла.

## Точный синтаксис

```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
```

## Параметры

- `selector` — Только в форме с одним аргументом: строка "lasttile", повторяющая сохранённую точку.
- `type` — Graphic/type тайла, 0..65535, не serial. Ноль обозначает координатную цель без указанной графики. Присутствует в форме с четырьмя аргументами; в форме x/y/z равен 0.
- `X` — Мировая координата X на текущей карте, 0..65535. Это не пиксель экрана или координата гампа.
- `x` — Мировая координата X на текущей карте, 0..65535. Это не пиксель экрана или координата гампа.
- `Y` — Мировая координата Y на текущей карте, 0..65535.
- `y` — Мировая координата Y на текущей карте, 0..65535.
- `Z` — Высота игровой точки, для сетевого target используйте -128..127. Это не этаж и не слой экипировки.
- `z` — Высота игровой точки, для сетевого target используйте -128..127. Это не этаж и не слой экипировки.

## Возвращает

Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

## Поведение

- Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.
- Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.
- CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.
- Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. WaitTargetTile

Готовит координатную цель с необязательной графикой тайла.

Зарегистрированные формы:
```text
UO.WaitTargetTile(selector:Any) -> Unit
UO.WaitTargetTile(x:Any, y:Any, z:Any) -> Unit
UO.WaitTargetTile(type:Any, x:Any, y:Any, z:Any) -> Unit
```

Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue selector)
        {
            string name = selector.Kind == InjectionValueKind.String
                ? (selector.String ?? string.Empty).Trim()
                : string.Empty;
            if (!name.Equals("lasttile", StringComparison.OrdinalIgnoreCase))
                throw new NativeSubrutineException("UO.WaitTargetTile(one argument) accepts only 'lasttile'.");

            int[] tile = bridge.LastTile() ?? Array.Empty<int>();
            if (tile.Length < 4)
            {
                SystemMessage("UO.WaitTargetTile: lasttile is unavailable; next target request canceled.");
                bridge.CancelNextTarget();
                return;
            }
            bridge.WaitTargetTile(tile[0], tile[1], tile[2], tile[3]);
            ticksTarget = Timer();
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetTile`.

#### 2. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetTile`.

#### 3. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetTile`.

#### 4. LastTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

Проверенный фрагмент C#:
```csharp
public int[] LastTile() => Invoke(() =>
        {
            LastTargetInfo info = _world.TargetManager.LastTargetInfo;
            return new[] { (int)info.Graphic, (int)info.X, (int)info.Y, (int)info.Z };
        });
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `LastTile`.

#### 5. CancelNextTarget

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

Проверенный фрагмент C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CancelNextTarget`.

#### 6. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetTile`.

Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.


## Примеры

### Координаты без graphic

```vb
# Координаты без graphic
#
# Готовит координатную цель с необязательной графикой тайла.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false,
# serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

SUB Main()
    # x=1445, y=1690, z=0; отсутствующий type равен 0.
    # Это точка мира. Команда не перемещает персонажа и не кладёт предмет в гамп.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(1445, 1690, 0)
END SUB
```

**Разбор параметров и выполнения:**

- x=1445, y=1690, z=0; отсутствующий type равен 0.
- Это точка мира. Команда не перемещает персонажа и не кладёт предмет в гамп.

### Явно указать graphic тайла

```vb
# Явно указать graphic тайла
#
# Готовит координатную цель с необязательной графикой тайла.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false,
# serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

SUB Main()
    # type=0x0CCA — пример графики; используйте реальный type выбранного тайла. x/y/z — его мировая
    # позиция.
    # Graphic и координаты должны описывать нужный объект карты; сервер проверяет допустимость цели.

    UO.CancelWaitTarget()
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0)
END SUB
```

**Разбор параметров и выполнения:**

- type=0x0CCA — пример графики; используйте реальный type выбранного тайла. x/y/z — его мировая позиция.
- Graphic и координаты должны описывать нужный объект карты; сервер проверяет допустимость цели.

### Повторить сохранённую точку последнего target

```vb
# Повторить сохранённую точку последнего target
#
# Готовит координатную цель с необязательной графикой тайла.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false,
# serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

SUB Main()
    # selector допускает только строку lasttile без учёта регистра. Другая строка или число в
    # одноаргументной форме вызывают ошибку.
    # Используются последние поля тайла в TargetManager. До первого выбора они могут быть нулевыми:
    # сначала выберите нужную точку в игре. Три или четыре аргумента позволяют задать её явно.

    UO.WaitTargetTile('lasttile')
END SUB
```

**Разбор параметров и выполнения:**

- selector допускает только строку lasttile без учёта регистра. Другая строка или число в одноаргументной форме вызывают ошибку.
- Используются последние поля тайла в TargetManager. До первого выбора они могут быть нулевыми: сначала выберите нужную точку в игре. Три или четыре аргумента позволяют задать её явно.

---

[ru](API-UO-WaitTargetTile) · [en](API-UO-WaitTargetTile-en) · [uk](API-UO-WaitTargetTile-uk) · [de](API-UO-WaitTargetTile-de) · [fr](API-UO-WaitTargetTile-fr) · [it](API-UO-WaitTargetTile-it) · [es](API-UO-WaitTargetTile-es) · [zh-tw](API-UO-WaitTargetTile-zh-tw) · [ja](API-UO-WaitTargetTile-ja) · [ko](API-UO-WaitTargetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
