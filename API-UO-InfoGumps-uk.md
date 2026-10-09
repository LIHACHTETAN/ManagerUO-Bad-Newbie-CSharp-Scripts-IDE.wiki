# UO.InfoGumps

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Без аргументу відкриває список активних серверних гампів; з аргументом – докладний інспектор обраного гампа.

## Точний синтаксис

```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

## Параметри

- `gump` — Необов'язковий селектор вікна. Integer або числовий рядок: спочатку шукається точний збіг GumpID/serial, потім індекс з 0. -1 – вибраний цим скриптом гамп, а якщо його немає – останній у поточному списку. Інші негативні Integer зберігають 32-бітний ID. Це селектор, на відміну від суворого GumpIndex в NumGump*.

## Повертає

Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера чи Boolean.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.
- Інспектор показує serial/GumpID, положення, розміри, сторінки, кнопки та їх ButtonID, перемикачі, поля введення та дерево контролів. Текст можна виділяти та копіювати.
- InfoGump без аргументів використовує вибране/останнє вікно. InfoGumps без аргументів показує таблицю індексів та ID всіх вікон. Аргумент обох команд відкриває докладний інспектор одного вікна.
- Відкриття докладного інспектора робить досліджуваний гамп обраним SendGumpSelect(buttonId). За відсутності вікна виводиться повідомлення; це не повертає Boolean.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. InfoGumps

Без аргументу відкриває список активних серверних гампів; з аргументом – докладний інспектор обраного гампа.

Зареєстровані форми:
```text
UO.InfoGumps() -> Unit
UO.InfoGumps(gump:Any) -> Unit
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
public void InfoGumps()
        {
            bridge.ShowGumpListInspector();
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InfoGumps`.

#### 2. InfoGumps

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Інспектор показує serial/GumpID, положення, розміри, сторінки, кнопки та їх ButtonID, перемикачі, поля введення та дерево контролів. Текст можна виділяти та копіювати.

Перевірений фрагмент C#:
```csharp
public void InfoGumps(InjectionValue gump)
        {
            InfoGump(gump);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InfoGumps`.

#### 3. ShowGumpListInspector

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

InfoGump без аргументів використовує вибране/останнє вікно. InfoGumps без аргументів показує таблицю індексів та ID всіх вікон. Аргумент обох команд відкриває докладний інспектор одного вікна.

Перевірений фрагмент C#:
```csharp
public int ShowGumpListInspector() => Invoke(() =>
        {
            List<Gump> gumps = ServerGumpsUnsafe();
            var document = new StringBuilder();
            document.AppendLine("_____ Active Server Gumps _____");
            document.AppendLine($"Count={gumps.Count}");
            document.AppendLine();

            for (int index = 0; index < gumps.Count; index++)
            {
                Gump gump = gumps[index];
                document.AppendLine($"[{index}] GumpID=0x{gump.ServerSerial:X8} Serial=0x{gump.LocalSerial:X8} "
                    + $"X={gump.X} Y={gump.Y} Size={gump.Width}x{gump.Height} Page={gump.ActivePage} "
                    + $"Controls={Descendants(gump).Count()}");
            }

            // InfoGumps is likewise an explicit UI command and must open from
            // scripts/AutoLoad as well as chat/macro interactive runtimes.
            _infoGumpOpener(_world, "Basic Active Gumps", document.ToString());
            return gumps.Count;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ShowGumpListInspector`.

Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера чи Boolean.


## Приклади

### Відкрити інспектор

```vb
# Відкрити інспектор
#
# Без аргументу відкриває список активних серверних гампів; з аргументом - докладний інспектор
# вибраного гампа.
#
# Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера або
# Boolean.

SUB Main()
    # Аргументів немає: InfoGump показує вибране/останнє вікно, InfoGumps — список вікон.

    UO.InfoGumps()
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає: InfoGump показує вибране/останнє вікно, InfoGumps — список вікон.

### Дослідити конкретний ID

```vb
# Дослідити конкретний ID
#
# Без аргументу відкриває список активних серверних гампів; з аргументом - докладний інспектор
# вибраного гампа.
#
# Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера або
# Boolean.

SUB Main()
    # 0x87654321 - приклад ID зі старшим бітом. Він порівнюється точно, а чи не замінюється останнім
    # вікном.

    UO.InfoGumps(0x87654321)
END SUB
```

**Пояснення параметрів і виконання:**

- 0x87654321 - приклад ID зі старшим бітом. Він порівнюється точно, а чи не замінюється останнім вікном.

### Переглянути список, а потім конкретне вікно

```vb
# Переглянути список, а потім конкретне вікно
#
# Без аргументу відкриває список активних серверних гампів; з аргументом - докладний інспектор
# вибраного гампа.
#
# Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера або
# Boolean.

SUB Main()
    # Перший дзвінок показує список. Потім читається GumpID першого вікна та відкривається докладний
    # інспектор; при однакових ID буде обрано перший збіг.

    UO.InfoGumps()
    IF UO.GetGumpsCount() > 0 THEN
        VAR id = UO.GetGumpID(0)
        UO.InfoGump(id)
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Перший дзвінок показує список. Потім читається GumpID першого вікна та відкривається докладний інспектор; при однакових ID буде обрано перший збіг.

---

[ru](API-UO-InfoGumps) · [en](API-UO-InfoGumps-en) · [uk](API-UO-InfoGumps-uk) · [de](API-UO-InfoGumps-de) · [fr](API-UO-InfoGumps-fr) · [it](API-UO-InfoGumps-it) · [es](API-UO-InfoGumps-es) · [zh-tw](API-UO-InfoGumps-zh-tw) · [ja](API-UO-InfoGumps-ja) · [ko](API-UO-InfoGumps-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
