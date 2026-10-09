# UO.UseAbility

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает способность, доступную текущему оружию.

## Точный синтаксис

```text
UO.UseAbility(abilityId:Integer) -> Integer
UO.UseAbility(abilityName:String) -> Integer
```

## Параметры

- `abilityName` — Имя способности либо Integer ID 1..AbilityData.Abilities.Length. Имена нормализуются: сохраняются только буквы/цифры и сравниваются в верхнем регистре. Числовой текст означает ID.
- `abilityId` — Имя способности либо Integer ID 1..AbilityData.Abilities.Length. Имена нормализуются: сохраняются только буквы/цифры и сравниваются в верхнем регистре. Числовой текст означает ID.

## Возвращает

Integer Boolean: 1 — ID совпал с основной/дополнительной способностью текущего Player и соответствующий GameActions вызван; 0 — нет Player, неизвестный ID/имя либо способность не принадлежит текущему оружию.

## Поведение

- Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.
- Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.
- GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. UseAbility

Запрашивает способность, доступную текущему оружию.

Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseAbility`.

#### 2. ResolveClassicUOAbilityId

Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.

Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ResolveClassicUOAbilityId`.

#### 3. UseAbility

Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.

Integer Boolean: 1 — ID совпал с основной/дополнительной способностью текущего Player и соответствующий GameActions вызван; 0 — нет Player, неизвестный ID/имя либо способность не принадлежит текущему оружию.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseAbility`.

#### 4. UsePrimaryAbility

GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

Исходник проекта: `src/ClassicUO.Client/Game/GameActions.cs`; функция `UsePrimaryAbility`.

#### 5. UseSecondaryAbility

GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

GameActions переключает бит выбора способности 0x80. Уже выбранная способность посылает ID 0 и снимает выбор; иначе очищаются оба бита выбора, посылается выбранный ID, затем локально ставится его бит. Поэтому повторный вызов может выключить способность. Локальное изменение не означает успешный удар или подтверждение сервера.

Исходник проекта: `src/ClassicUO.Client/Game/GameActions.cs`; функция `UseSecondaryAbility`.

Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает способность, доступную текущему оружию.
#
# Integer Boolean: 1 — ID совпал с основной/дополнительной способностью текущего Player и
# соответствующий GameActions вызван; 0 — нет Player, неизвестный ID/имя либо способность не
# принадлежит текущему оружию.

Sub Main()
    # Запрашивает способность, доступную текущему оружию.

    # Запрашивает способность, доступную текущему оружию.
    UO.Print(UO.UseAbility("Armor Ignore"))
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает способность, доступную текущему оружию.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает способность, доступную текущему оружию.
#
# Integer Boolean: 1 — ID совпал с основной/дополнительной способностью текущего Player и
# соответствующий GameActions вызван; 0 — нет Player, неизвестный ID/имя либо способность не
# принадлежит текущему оружию.

Sub Main()
    # Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует
    # 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или
    # UseSecondaryAbility.

    # Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.UseAbility(abilities[0]))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Строковая форма использует ResolveAbility; числовая сразу bridge.UseAbility. Bridge маскирует 0x80 у двух текущих способностей и сопоставляет ID, затем вызывает UsePrimaryAbility или UseSecondaryAbility.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает способность, доступную текущему оружию.
#
# Integer Boolean: 1 — ID совпал с основной/дополнительной способностью текущего Player и
# соответствующий GameActions вызван; 0 — нет Player, неизвестный ID/имя либо способность не
# принадлежит текущему оружию.

Sub Main()
    # Это принятие локального запроса, не подтверждение попадания, расхода mana или активации
    # сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.

    # Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.
    Dim id = UO.GetAbilityID("Armor Ignore")
    If id > 0 Then
        Dim accepted = UO.UseAbility(id)
        UO.Print(accepted)
        UO.Print(UO.GetActiveAbility())
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Это принятие локального запроса, не подтверждение попадания, расхода mana или активации сервером. Доступные ID читаются GetWeaponAbilities, активное имя — GetActiveAbility.

---

[ru](API-UO-UseAbility) · [en](API-UO-UseAbility-en) · [uk](API-UO-UseAbility-uk) · [de](API-UO-UseAbility-de) · [fr](API-UO-UseAbility-fr) · [it](API-UO-UseAbility-it) · [es](API-UO-UseAbility-es) · [zh-tw](API-UO-UseAbility-zh-tw) · [ja](API-UO-UseAbility-ja) · [ko](API-UO-UseAbility-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
