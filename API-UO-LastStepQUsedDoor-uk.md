# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.

## Точний синтаксис

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Параметри

- `value` — Необов'язкове ціле. З аргументом зберігається це число; без аргументу виконується читання.

## Повертає

Integer - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor записує результат TryOpenDoorForStep: 1 при виявленій спробі 0 інакше. Ручна форма припускає й інші числа. Це не serial двері та не підтвердження її відкриття.

## Поведінка

- Перевірка не читає стан дверей із сервера. Резервний виклик OpenDoor не змінює нульову позначку.
- У разі ранньої відмови StepQ через з'єднання/витривалість скидання ще не виконується, тому може залишитися попереднє значення.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.

Зареєстровані форми:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

Перевірка не читає стан дверей із сервера. Резервний виклик OpenDoor не змінює нульову позначку.

Перевірений фрагмент C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Integer - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor записує результат TryOpenDoorForStep: 1 при виявленій спробі 0 інакше. Ручна форма припускає й інші числа. Це не serial двері та не підтвердження її відкриття.


## Приклади

### Прочитати позначку

```vb
# Прочитати позначку
#
# Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.
#
# Integer - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor
# записує результат TryOpenDoorForStep: 1 при виявленій спробі, 0 інакше. Ручна форма
# допускає та інші числа. Це не serial двері та не підтвердження її відкриття.

SUB Main()
    # Без аргументів читається збережене число.
    # Не використовуйте його як ID для UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Пояснення параметрів і виконання:**

- Без аргументів читається збережене число.
- Не використовуйте його як ID для UseObject.

### Скинути перед спробою кроку

```vb
# Скинути перед спробою кроку
#
# Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.
#
# Integer - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor
# записує результат TryOpenDoorForStep: 1 при виявленій спробі, 0 інакше. Ручна форма
# допускає та інші числа. Це не serial двері та не підтвердження її відкриття.

SUB Main()
    # value=0 очищає колишню позначку. direction = 2 - E; run=FALSE.
    # Результат StepQ та позначка дверей мають різні значення.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Пояснення параметрів і виконання:**

- value=0 очищає колишню позначку. direction = 2 - E; run=FALSE.
- Результат StepQ та позначка дверей мають різні значення.

### Зберегти та відновити позначку

```vb
# Зберегти та відновити позначку
#
# Читає або вручну змінює позначку спроби відкриття дверей останньою командою StepQ.
#
# Integer - збережена позначка. Звичайний StepQ скидає її в 0 і при включеному moveOpenDoor
# записує результат TryOpenDoorForStep: 1 при виявленій спробі, 0 інакше. Ручна форма
# допускає та інші числа. Це не serial двері та не підтвердження її відкриття.

SUB Main()
    # previous — збережене значення.
    # Ручне відновлення не виконує жодних дій із дверима.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Пояснення параметрів і виконання:**

- previous — збережене значення.
- Ручне відновлення не виконує жодних дій із дверима.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
