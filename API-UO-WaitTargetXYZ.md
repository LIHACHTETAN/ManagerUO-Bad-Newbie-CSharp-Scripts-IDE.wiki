# UO.WaitTargetXYZ

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Готовит координатную цель с graphic=0 для следующего серверного прицела.

## Точный синтаксис

```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

## Параметры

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

#### 1. ExecuteClientApiCompatibility

Готовит координатную цель с graphic=0 для следующего серверного прицела.

Зарегистрированные формы:
```text
UO.WaitTargetXYZ(X:Any, Y:Any, Z:Any) -> Unit
```

Команда только готовит ответ: сама не применяет предмет, навык или заклинание. Следующий серверный прицел получает подготовленную цель при обработке кадра клиента.

Проверенный фрагмент C#:
```csharp
case "waittargetxyz": WaitTargetTile(new InjectionValue(0), arguments[0], arguments[1], arguments[2]); return InjectionValue.Unit;
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Последовательные вызовы образуют общую очередь клиента. Объекты и координатные цели обрабатываются по одному прицелу; локальные окна выбора ClientRequest*/Info/контейнера её не потребляют.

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

#### 3. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

CancelWaitTarget очищает очередь. TerminateAll очищает её целиком; остановка ещё работающей процедуры также делает недействительными её собственные отложенные ответы. Обычное завершение короткой процедуры не отменяет подготовленную цель.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue x, InjectionValue y, InjectionValue z)
            => WaitTargetTile(new InjectionValue(0), x, y, z);
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetTile`.

#### 4. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(InjectionValue type, InjectionValue x, InjectionValue y, InjectionValue z)
        {
            bridge.WaitTargetTile(ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z));
            ticksTarget = Timer();
        }
```

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetTile`.

#### 5. LastTile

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

#### 6. CancelNextTarget

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

Проверенный фрагмент C#:
```csharp
public void CancelNextTarget() => Invoke(() => _manager.CancelNextServerTarget(_cancellationToken));
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CancelNextTarget`.

#### 7. WaitTargetTile

Входные значения и вызовы берутся из предыдущего этапа. Конкретный метод читает/меняет только показанные ниже данные.

Отправка ответа не гарантирует действие на сервере: тот проверяет дальность, доступность объекта, видимость и правила действия. Для контроля используйте игровой результат и журнал.

Проверенный фрагмент C#:
```csharp
public void WaitTargetTile(int type, int x, int y, int z) => _manager.QueueTargetTile((ushort)type, (ushort)x, (ushort)y, (short)z, _cancellationToken);
```

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetTile`.

Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false, serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.


## Примеры

### Указать точку мира

```vb
# Указать точку мира
#
# Готовит координатную цель с graphic=0 для следующего серверного прицела.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false,
# serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

SUB Main()
    # X=1445, Y=1690, Z=0. Graphic равен 0.
    # Ответ будет отправлен при появлении серверного координатного прицела.

    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Разбор параметров и выполнения:**

- X=1445, Y=1690, Z=0. Graphic равен 0.
- Ответ будет отправлен при появлении серверного координатного прицела.

### Использовать точку под персонажем

```vb
# Использовать точку под персонажем
#
# Готовит координатную цель с graphic=0 для следующего серверного прицела.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false,
# serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

SUB Main()
    # X/Y/Z считываются с собственного персонажа.
    # Это координатная цель, а не object target на serial персонажа. Для последнего нужна
    # WaitTargetSelf.

    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.WaitTargetXYZ(x, y, z)
END SUB
```

**Разбор параметров и выполнения:**

- X/Y/Z считываются с собственного персонажа.
- Это координатная цель, а не object target на serial персонажа. Для последнего нужна WaitTargetSelf.

### Подготовить точку для инструмента

```vb
# Подготовить точку для инструмента
#
# Готовит координатную цель с graphic=0 для следующего серверного прицела.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой; не используйте как true/false,
# serial или type. Метадата Any у совместимых форм не меняет фактический результат Unit.

SUB Main()
    # Координаты замените точкой добычи. UseType ищет лопату type=0x0F39 любого цвета в рюкзаке.
    # Если подходящего инструмента нет, уберите подготовку через CancelWaitTarget, прежде чем
    # переходить к другому действию.

    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
    UO.UseType(0x0F39, -1)
END SUB
```

**Разбор параметров и выполнения:**

- Координаты замените точкой добычи. UseType ищет лопату type=0x0F39 любого цвета в рюкзаке.
- Если подходящего инструмента нет, уберите подготовку через CancelWaitTarget, прежде чем переходить к другому действию.

---

[ru](API-UO-WaitTargetXYZ) · [en](API-UO-WaitTargetXYZ-en) · [uk](API-UO-WaitTargetXYZ-uk) · [de](API-UO-WaitTargetXYZ-de) · [fr](API-UO-WaitTargetXYZ-fr) · [it](API-UO-WaitTargetXYZ-it) · [es](API-UO-WaitTargetXYZ-es) · [zh-tw](API-UO-WaitTargetXYZ-zh-tw) · [ja](API-UO-WaitTargetXYZ-ja) · [ko](API-UO-WaitTargetXYZ-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
