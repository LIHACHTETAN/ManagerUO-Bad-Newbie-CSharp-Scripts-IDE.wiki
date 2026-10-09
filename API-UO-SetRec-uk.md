# UO.SetRec

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Готує запис наступної команди legacy-UO.

## Точний синтаксис

```text
UO.SetRec() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, крім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.
- Це не запис всіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.
- Запис зберігає види аргументів Integer, Decimal, String, рекурсивний Array та Unit. Інші Object записуються як текст ToString; живий об’єкт/handle при повторі не відновлюється.
- RecordedAction — спільний стан профілю, а recordNextLegacyAction/replayingLegacyAction — private-поля цього InjectionApiUO. Лише цей екземпляр записує свій наступний legacy-виклик. Інший скрипт може очистити чи повторити спільний запис, але не витрачає прапорець очікування цього екземпляра.
- Зареєстровано лише SetRec() строго без аргументів. Вона одразу очищає RecordedAction, тому remain() повертає 0 до запису наступної legacy-дії цим екземпляром; очікування запису саме не створює збереженої дії. remain() лише читає й не витрачає прапорець очікування.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Готує запис наступної команди legacy-UO.

ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, крім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SerializeRecordedLegacyAction

ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, крім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SerializeRecordedLegacyAction`.

#### 3. SerializeRecordedValue

Запис зберігає види аргументів Integer, Decimal, String, рекурсивний Array та Unit. Інші Object записуються як текст ToString; живий об’єкт/handle при повторі не відновлюється.

Запис зберігає види аргументів Integer, Decimal, String, рекурсивний Array та Unit. Інші Object записуються як текст ToString; живий об’єкт/handle при повторі не відновлюється.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SerializeRecordedValue`.

#### 4. RecordedActionRemain

Зареєстровано лише SetRec() строго без аргументів. Вона одразу очищає RecordedAction, тому remain() повертає 0 до запису наступної legacy-дії цим екземпляром; очікування запису саме не створює збереженої дії. remain() лише читає й не витрачає прапорець очікування.

Зареєстровано лише SetRec() строго без аргументів. Вона одразу очищає RecordedAction, тому remain() повертає 0 до запису наступної legacy-дії цим екземпляром; очікування запису саме не створює збереженої дії. remain() лише читає й не витрачає прапорець очікування.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `RecordedActionRemain`.

Це не запис всіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Готує запис наступної команди legacy-UO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Готує запис наступної команди legacy-UO.

    # Готує запис наступної команди legacy-UO.
    UO.SetRec()
    UO.Light(15)
End Sub
```

**Пояснення параметрів і виконання:**

- Готує запис наступної команди legacy-UO.

### Явний варіант

```vb
# Явний варіант
#
# Готує запис наступної команди legacy-UO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true.
    # Наступний виклик того ж legacy-dispatcher, крім SetRec/UseRec, серіалізує ім'я та аргументи до
    # виконання команди, потім знімає прапор.

    # ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, крім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.
    UO.SetRec()
    UO.Sound(0x0040)
    UO.UseRec()
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias очищає state.RecordedAction і задає recordNextLegacyAction=true. Наступний виклик того ж legacy-dispatcher, крім SetRec/UseRec, серіалізує ім'я та аргументи до виконання команди, потім знімає прапор.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Готує запис наступної команди legacy-UO.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Це не запис всіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише
    # одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.

    # Це не запис всіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.
    UO.SetRec()
    UO.TextPrint("This is not a legacy recording route")
    UO.Light(15)
    UO.UseRec()
End Sub
```

**Пояснення параметрів і виконання:**

- Це не запис всіх дій мишею, будь-яких UO getters або серверних подій. Повторює лише одну команду підтримуваного legacy-dispatcher. Старе збереження стирається відразу.

---

[ru](API-UO-SetRec) · [en](API-UO-SetRec-en) · [uk](API-UO-SetRec-uk) · [de](API-UO-SetRec-de) · [fr](API-UO-SetRec-fr) · [it](API-UO-SetRec-it) · [es](API-UO-SetRec-es) · [zh-tw](API-UO-SetRec-zh-tw) · [ja](API-UO-SetRec-ja) · [ko](API-UO-SetRec-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
