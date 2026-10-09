# UO.LOSOptions

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає або зберігає локальну маску параметрів LOS runtime.

## Точний синтаксис

```text
UO.LOSOptions() -> Any
UO.LOSOptions(value:Any) -> Any
```

## Параметри

- `value` — Необов'язковий Integer; без аргументу лише читання. У цій гілці діапазон та окремі біти не перевіряються. Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.

## Повертає

Integer - state.LosOptions після можливого запису. Це код/маска параметрів не Boolean і не результат перевірки видимості.

## Поведінка

- ExecuteClientApiCompatibility присвоює state.LosOptions за наявності аргументу і повертає це поле. Виклик не здійснює CheckLOS і не перевіряє стіни.
- Налаштування належить runtime. Вона не гарантує серверну видимість і не є способом переміщення через перешкоди.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.
- Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.
- Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.
- CheckLosCell обходить завантажені Land/Static/Multi/Item клітинки. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапорці Static/Multi/Item діють лише в tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск — 20.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає або зберігає локальну маску параметрів LOS runtime.

Integer - state.LosOptions після можливого запису. Це код/маска параметрів не Boolean і не результат перевірки видимості.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. CheckPortableLineOfSight

Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.

Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `CheckPortableLineOfSight`.

#### 3. CheckWorldStep

Промінь ненульової довжини читає лише поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується й не запитується; немає карти/персонажа/pathfinder або крок недоступний — 0. Однакові X/Y пропускають весь цикл: при X/Y у 0..65535, WorldNum у 0..255 та abs(Zfrom-Zto)<=20 повертається 1 навіть без карти або з іншим її номером. Це не доказ геометрії чи досяжності. Результат локальний, не рішення LOS сервера.

CheckLosCell обходить завантажені Land/Static/Multi/Item клітинки. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапорці Static/Multi/Item діють лише в tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск — 20.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CheckWorldStep`.

#### 4. CheckLosCell

Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші його значення в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall і Impassable, 3 також NoShoot, а 4 вмикає NoShoot лише з 0x200 та пропускає перешкоди Window лише з 0x400. Біт 0x100 додатково перевіряє обидві бічні клітинки кожного діагонального кроку променя для будь-якого алгоритму. value=0 вимикає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорцями; setter зберігає початковий Integer, не нормалізований алгоритм.

CheckLosCell обходить завантажені Land/Static/Multi/Item клітинки. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапорці Static/Multi/Item діють лише в tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск — 20.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `CheckLosCell`.

Налаштування належить runtime. Вона не гарантує серверну видимість і не є способом переміщення через перешкоди.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає або зберігає локальну маску параметрів LOS runtime.
#
# Integer - state.LosOptions після можливого запису. Це код/маска параметрів, не Boolean і не
# результат перевірки видимості.

Sub Main()
    # Читає або зберігає локальну маску параметрів LOS runtime.

    # Читає або зберігає локальну маску параметрів LOS runtime.
    UO.Print(UO.LOSOptions())
End Sub
```

**Пояснення параметрів і виконання:**

- Читає або зберігає локальну маску параметрів LOS runtime.

### Явний варіант

```vb
# Явний варіант
#
# Читає або зберігає локальну маску параметрів LOS runtime.
#
# Integer - state.LosOptions після можливого запису. Це код/маска параметрів, не Boolean і не
# результат перевірки видимості.

Sub Main()
    # ExecuteClientApiCompatibility надає state.LosOptions за наявності аргументу і повертає
    # це ж поле. Виклик не здійснює CheckLOS і не перевіряє стіни.

    # ExecuteClientApiCompatibility присвоює state.LosOptions за наявності аргументу і повертає це поле. Виклик не здійснює CheckLOS і не перевіряє стіни.
    Dim before = UO.LOSOptions()
    UO.Print(UO.LOSOptions(0))
    UO.LOSOptions(before)
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility присвоює state.LosOptions за наявності аргументу і повертає це поле. Виклик не здійснює CheckLOS і не перевіряє стіни.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає або зберігає локальну маску параметрів LOS runtime.
#
# Integer - state.LosOptions після можливого запису. Це код/маска параметрів, не Boolean і не
# результат перевірки видимості.

Sub Main()
    # Налаштування належить runtime. Вона не гарантує серверну видимість і не є способом
    # переміщення через перешкоди.

    # Налаштування належить runtime. Вона не гарантує серверну видимість і не є способом переміщення через перешкоди.
    Dim original = UO.LOSOptions()
    UO.LOSOptions(original)
    UO.Print(UO.LOSOptions() = original)
End Sub
```

**Пояснення параметрів і виконання:**

- Налаштування належить runtime. Вона не гарантує серверну видимість і не є способом переміщення через перешкоди.

---

[ru](API-UO-LOSOptions) · [en](API-UO-LOSOptions-en) · [uk](API-UO-LOSOptions-uk) · [de](API-UO-LOSOptions-de) · [fr](API-UO-LOSOptions-fr) · [it](API-UO-LOSOptions-it) · [es](API-UO-LOSOptions-es) · [zh-tw](API-UO-LOSOptions-zh-tw) · [ja](API-UO-LOSOptions-ja) · [ko](API-UO-LOSOptions-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
