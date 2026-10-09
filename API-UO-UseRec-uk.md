# UO.UseRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Повторює збережену команду legacy-UO.

## Точний синтаксис

```text
UO.UseRec() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.
- Прапор replayingLegacyAction захищає повтор від запису себе і скидається finally, навіть при помилці. Запис не видаляється після повтору: UseRec можна знову викликати. Імена/serial дозволяються відповідно до збережених типів та поточного світу.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.
- Запис зберігає види аргументів Integer, Decimal, String, рекурсивний Array та Unit. Інші Object записуються як текст ToString; живий об’єкт/handle при повторі не відновлюється.
- RecordedAction — спільний стан профілю, а recordNextLegacyAction/replayingLegacyAction — private-поля цього InjectionApiUO. Лише цей екземпляр записує свій наступний legacy-виклик. Інший скрипт може очистити чи повторити спільний запис, але не витрачає прапорець очікування цього екземпляра.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Повторює збережену команду legacy-UO.

TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. TryDeserializeRecordedLegacyAction

TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `TryDeserializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Запис зберігає види аргументів Integer, Decimal, String, рекурсивний Array та Unit. Інші Object записуються як текст ToString; живий об’єкт/handle при повторі не відновлюється.

Запис зберігає види аргументів Integer, Decimal, String, рекурсивний Array та Unit. Інші Object записуються як текст ToString; живий об’єкт/handle при повторі не відновлюється.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SerializeRecordedValue`.

Прапор replayingLegacyAction захищає повтор від запису себе і скидається finally, навіть при помилці. Запис не видаляється після повтору: UseRec можна знову викликати. Імена/serial дозволяються відповідно до збережених типів та поточного світу.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Повторює збережену команду legacy-UO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Повторює збережену команду legacy-UO.

    # Повторює збережену команду legacy-UO.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Пояснення параметрів і виконання:**

- Повторює збережену команду legacy-UO.

### Явний варіант

```vb
# Явний варіант
#
# Повторює збережену команду legacy-UO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірна
    # запис – локальне повідомлення, дії немає. Допустимий запис викликає
    # ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.

    # TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Пояснення параметрів і виконання:**

- TryDeserializeRecordedLegacyAction перевіряє префікс YOKOREC1 та typed-аргументи. Ні/невірний запис – локальне повідомлення, дії немає. Допустимий запис викликає ExecuteLegacyManualAlias із збереженим ім'ям та аргументами.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Повторює збережену команду legacy-UO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Прапор replayingLegacyAction захищає повтор від запису самого себе та скидається finally, навіть
    # при помилці. Запис не видаляється після повтору: UseRec можна знову викликати. Імена/serial
    # дозволяються відповідно до збережених типів та поточного світу.

    # Прапор replayingLegacyAction захищає повтор від запису себе і скидається finally, навіть при помилці. Запис не видаляється після повтору: UseRec можна знову викликати. Імена/serial дозволяються відповідно до збережених типів та поточного світу.
    UO.SetRec()
    UO.Light(15)
    UO.UseRec()
    UO.Wait(250)
    UO.UseRec()
End Sub
```

**Пояснення параметрів і виконання:**

- Прапор replayingLegacyAction захищає повтор від запису себе і скидається finally, навіть при помилці. Запис не видаляється після повтору: UseRec можна знову викликати. Імена/serial дозволяються відповідно до збережених типів та поточного світу.

---

[ru](API-UO-UseRec) · [en](API-UO-UseRec-en) · [uk](API-UO-UseRec-uk) · [de](API-UO-UseRec-de) · [fr](API-UO-UseRec-fr) · [it](API-UO-UseRec-it) · [es](API-UO-UseRec-es) · [zh-tw](API-UO-UseRec-zh-tw) · [ja](API-UO-UseRec-ja) · [ko](API-UO-UseRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
