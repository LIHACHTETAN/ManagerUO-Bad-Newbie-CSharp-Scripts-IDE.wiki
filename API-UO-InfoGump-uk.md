# UO.InfoGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відкриває докладний інспектор серверного гампа.

## Точний синтаксис

```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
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

#### 1. InfoGump

Відкриває докладний інспектор серверного гампа.

Зареєстровані форми:
```text
UO.InfoGump() -> Unit
UO.InfoGump(gump:Any) -> Unit
```

Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні виклики можуть бачити різні стани списку.

Перевірений фрагмент C#:
```csharp
public void InfoGump()
        {
            // Action command: no active server gump is a normal no-op/error-report case,
            // not a runtime exception. The ClassicUO bridge reports the condition.
            bridge.ShowGumpInspector(-1);
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InfoGump`.

#### 2. InfoGump

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Інспектор показує serial/GumpID, положення, розміри, сторінки, кнопки та їх ButtonID, перемикачі, поля введення та дерево контролів. Текст можна виділяти та копіювати.

Перевірений фрагмент C#:
```csharp
public void InfoGump(InjectionValue gump)
        {
            bridge.ShowGumpInspector(NumberConversions.ToInt(gump));
        }
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InfoGump`.

#### 3. ShowGumpInspector

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

InfoGump без аргументів використовує вибране/останнє вікно. InfoGumps без аргументів показує таблицю індексів та ID всіх вікон. Аргумент обох команд відкриває докладний інспектор одного вікна.

Перевірений фрагмент C#:
```csharp
public int ShowGumpInspector(int gumpId) => Invoke(() =>
        {
            Gump gump = ResolveGumpUnsafe(gumpId);
            if (gump == null)
            {
                Error($"UO.InfoGump: gump {gumpId} was not found");
                return 0;
            }

            _selectedServerGump = gump;
            List<Gump> gumps = ServerGumpsUnsafe();
            int index = gumps.IndexOf(gump);
            List<Control> controls = Descendants(gump).ToList();
            var document = new StringBuilder();
            document.AppendLine("_____ Basic InfoGump _____");
            document.AppendLine($"Index={index}");
            document.AppendLine($"Serial=0x{gump.LocalSerial:X8}");
            document.AppendLine($"GumpID=0x{gump.ServerSerial:X8}");
            document.AppendLine($"X={gump.X} Y={gump.Y} Width={gump.Width} Height={gump.Height}");
            document.AppendLine($"ActivePage={gump.ActivePage}");
            document.AppendLine($"CanClose={gump.CanCloseWithRightClick}");
            document.AppendLine($"Controls={controls.Count}");
            document.AppendLine();
            document.AppendLine("Buttons:");
            foreach (Control button in controls.Where(IsButtonControl))
                document.AppendLine(DescribeControl(button));
            document.AppendLine();
            document.AppendLine("Checks / Radios:");
            foreach (Control checkbox in controls.Where(c => c is Checkbox || c is SessionGumpControl { Kind: "checkbox" or "radio" }))
                document.AppendLine(DescribeControl(checkbox));
            document.AppendLine();
            document.AppendLine("Text / Entries / HTML:");
            foreach (Control control in controls.Where(control => GetControlText(control) != null))
                document.AppendLine(DescribeControl(control));
            document.AppendLine();
            document.AppendLine("All controls:");
            for (int controlIndex = 0; controlIndex < controls.Count; controlIndex++)
                document.AppendLine($"{controlIndex}] {DescribeControl(controls[controlIndex])}");

            // InfoGump is an explicit request to open the inspector. Do not gate it
            // behind the generic interactiveCommands flag used by target-style helpers.
            _infoGumpOpener(_world, $"Basic Gump Inspector [{index}]", document.ToString());
            return 1;
        });
```

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `ShowGumpInspector`.

Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера чи Boolean.


## Приклади

### Відкрити інспектор

```vb
# Відкрити інспектор
#
# Відкриває докладний інспектор серверного гампа.
#
# Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера або
# Boolean.

SUB Main()
    # Аргументів немає: InfoGump показує вибране/останнє вікно, InfoGumps — список вікон.

    UO.InfoGump()
END SUB
```

**Пояснення параметрів і виконання:**

- Аргументів немає: InfoGump показує вибране/останнє вікно, InfoGumps — список вікон.

### Дослідити конкретний ID

```vb
# Дослідити конкретний ID
#
# Відкриває докладний інспектор серверного гампа.
#
# Unit – нічого не повертає. Не можна інтерпретувати результат як підтвердження сервера або
# Boolean.

SUB Main()
    # 0x87654321 - приклад ID зі старшим бітом. Він порівнюється точно, а чи не замінюється останнім
    # вікном.

    UO.InfoGump(0x87654321)
END SUB
```

**Пояснення параметрів і виконання:**

- 0x87654321 - приклад ID зі старшим бітом. Він порівнюється точно, а чи не замінюється останнім вікном.

### Переглянути список, а потім конкретне вікно

```vb
# Переглянути список, а потім конкретне вікно
#
# Відкриває докладний інспектор серверного гампа.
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

[ru](API-UO-InfoGump) · [en](API-UO-InfoGump-en) · [uk](API-UO-InfoGump-uk) · [de](API-UO-InfoGump-de) · [fr](API-UO-InfoGump-fr) · [it](API-UO-InfoGump-it) · [es](API-UO-InfoGump-es) · [zh-tw](API-UO-InfoGump-zh-tw) · [ja](API-UO-InfoGump-ja) · [ko](API-UO-InfoGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
