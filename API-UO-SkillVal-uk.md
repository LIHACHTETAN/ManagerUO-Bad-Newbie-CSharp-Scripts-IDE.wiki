# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає legacy-значення навички або його режим/приріст.

## Точний синтаксис

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Параметри

- `variant` — Необов'язковий Integer: 0 – ефективне значення (за замовчуванням), 1 – базове значення, 2 – приріст базового значення від першого читання цієї навички у runtime, 3 – режим блокування.
- `skillName` — Ім’я зі словника runtime skillNameToSkillId, наприклад "Mining". Регістр не важливий, але пробіли не обрізаються й _ не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім’я дає повідомлення та 0.
- `skill` — Ім’я зі словника runtime skillNameToSkillId, наприклад "Mining". Регістр не важливий, але пробіли не обрізаються й _ не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім’я дає повідомлення та 0.

## Повертає

Integer: варіанти 0/1/2 — десяті бала навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема без Player при base=0. Це не Boolean.

## Поведінка

- Перед вибором variant береться SkillBaseVal і, якщо звичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.
- Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SkillVal

Читає legacy-значення навички або його режим/приріст.

Перед вибором variant береться SkillBaseVal і, якщо звичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SkillVal`.

#### 2. ConvertSkillName

Перед вибором variant береться SkillBaseVal і, якщо звичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.

Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ConvertSkillName`.

#### 3. SkillVal

Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.

Integer: варіанти 0/1/2 — десяті бала навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема без Player при base=0. Це не Boolean.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SkillVal`.

#### 4. SkillBaseVal

Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.

Integer: варіанти 0/1/2 — десяті бала навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема без Player при base=0. Це не Boolean.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SkillBaseVal`.

#### 5. SkillLockVal

Ім’я зі словника runtime skillNameToSkillId, наприклад "Mining". Регістр не важливий, але пробіли не обрізаються й _ не замінюється. Числовий текст у цій legacy-функції не є індексом; невідоме ім’я дає повідомлення та 0.

Integer: варіанти 0/1/2 — десяті бала навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема без Player при base=0. Це не Boolean.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SkillLockVal`.

Integer: варіанти 0/1/2 — десяті бала навички (951 = 95.1); варіант 3 — режим 0/1/2 або -1, якщо немає Player/навички. Невідоме ім’я/варіант дає 0. Варіант 2 може бути від’ємним, якщо base нижче збереженого baseline runtime, зокрема без Player при base=0. Це не Boolean.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Читає legacy-значення навички або його режим/приріст.
#
# Integer: варіанти 0/1/2 - цілі десяті очки навички (951 означає 95.1); варіант 3 - 0/1/2
# (Зростання/зниження/блокування). Невідома навичка/варіант дає 0, тому це не Boolean.

Sub Main()
    # Читає legacy-значення навички або його режим/приріст.

    # Читає legacy-значення навички або його режим/приріст.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Пояснення параметрів і виконання:**

- Читає legacy-значення навички або його режим/приріст.

### Явний варіант

```vb
# Явний варіант
#
# Читає legacy-значення навички або його режим/приріст.
#
# Integer: варіанти 0/1/2 - цілі десяті очки навички (951 означає 95.1); варіант 3 - 0/1/2
# (Зростання/зниження/блокування). Невідома навичка/варіант дає 0, тому це не Boolean.

Sub Main()
    # Перед вибором variant береться SkillBaseVal і, якщо навичка вперше читається, зберігається
    # baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту
    # variant=2.

    # Перед вибором variant береться SkillBaseVal і, якщо звичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Пояснення параметрів і виконання:**

- Перед вибором variant береться SkillBaseVal і, якщо звичка вперше читається, зберігається baseline. Тому навіть читання variant=0/1/3 встановлює початкову точку майбутнього приросту variant=2.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Читає legacy-значення навички або його режим/приріст.
#
# Integer: варіанти 0/1/2 - цілі десяті очки навички (951 означає 95.1); варіант 3 - 0/1/2
# (Зростання/зниження/блокування). Невідома навичка/варіант дає 0, тому це не Boolean.

Sub Main()
    # Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення
    # GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.

    # Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Некоректний variant виводить повідомлення та дає 0, але baseline вже міг бути створений. Значення GetSkillValue/GetSkillCurrentValue вимірюються окулярами Decimal та мають інший масштаб.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
