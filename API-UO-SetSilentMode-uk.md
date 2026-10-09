# UO.SetSilentMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює локальний прапор SilentMode runtime.

## Точний синтаксис

```text
UO.SetSilentMode(Value:Any) -> Unit
```

## Параметри

- `Value` — 0 вимикає; будь-яке ненульове ціле включає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Змінює локальний прапор SilentMode runtime.

Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. GumpLinesResult

Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.

Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `GumpLinesResult`.

Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.


## Приклади

### Прямий виклик

```vb

Sub Main()
    # Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове
    # вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші
    # Print, звуки та повідомлення сервера не пригнічуються.

    UO.SetSilentMode(1)
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.

### Явний варіант

```vb

Sub Main()
    # Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове
    # вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші
    # Print, звуки та повідомлення сервера не пригнічуються.

    UO.SetSilentMode(0)
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.

### Повна допоміжна функція

```vb

Sub Main()
    # Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати
    # GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове
    # вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші
    # Print, звуки та повідомлення сервера не пригнічуються.

    ApplyValue(1)
End Sub

Sub ApplyValue(value)
    UO.SetSilentMode(value)
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає SilentMode як 0/1. GumpLinesResult читає прапорець: при 0 непорожні результати GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription додатково друкуються в текстове вікно та відкривають його; при 1 цей показ вимкнено. Масив результату не змінюється. Інші Print, звуки та повідомлення сервера не пригнічуються.

---

[ru](API-UO-SetSilentMode) · [en](API-UO-SetSilentMode-en) · [uk](API-UO-SetSilentMode-uk) · [de](API-UO-SetSilentMode-de) · [fr](API-UO-SetSilentMode-fr) · [it](API-UO-SetSilentMode-it) · [es](API-UO-SetSilentMode-es) · [zh-tw](API-UO-SetSilentMode-zh-tw) · [ja](API-UO-SetSilentMode-ja) · [ko](API-UO-SetSilentMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
