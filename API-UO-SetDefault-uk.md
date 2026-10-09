# UO.SetDefault

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Зберігає названий alias serial у стані runtime.

## Точний синтаксис

```text
UO.SetDefault(name:Any, object:Any) -> Unit
```

## Параметри

- `name` — Ім'я alias як текст, регістр обробляє Objects-словник.
- `object` — Serial/аліас через Arg/GetObject. Ім'я та serial йдуть у цьому порядку.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.
- Це запис імені об'єкта, не скидання профілю та зміна всіх налаштувань на defaults. За наступних дзвінків alias дозволяється заново.
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Зберігає названий alias serial у стані runtime.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Це запис імені об'єкта, не скидання профілю та зміна всіх налаштувань на defaults. За наступних дзвінків alias дозволяється заново.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Зберігає названий alias serial у стані runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Зберігає названий alias serial у стані runtime.

    # Зберігає названий alias serial у стані runtime.
    UO.SetDefault("manualObject", UO.Self())
End Sub
```

**Пояснення параметрів і виконання:**

- Зберігає названий alias serial у стані runtime.

### Явний варіант

```vb
# Явний варіант
#
# Зберігає названий alias serial у стані runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивний вибір
    # ні; існування serial не перевіряється.

    # ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.
    UO.SetDefault("manualBag", UO.Backpack())
    UO.Print(UO.GetSerial("manualBag"))
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias викликає state.Objects.Set(Text(0),Arg(1)). Інтерактивного вибору немає; існування serial не перевіряється.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Зберігає названий alias serial у стані runtime.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Це запис імені об'єкта, не скидання профілю та зміна всіх налаштувань на defaults. При
    # наступні дзвінки alias дозволяється заново.

    # Це запис імені об'єкта, не скидання профілю та зміна всіх налаштувань на defaults. За наступних дзвінків alias дозволяється заново.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.SetDefault("manualTarget", id)
        UO.Print(UO.GetName("manualTarget"))
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Це запис імені об'єкта, не скидання профілю та зміна всіх налаштувань на defaults. За наступних дзвінків alias дозволяється заново.

---

[ru](API-UO-SetDefault) · [en](API-UO-SetDefault-en) · [uk](API-UO-SetDefault-uk) · [de](API-UO-SetDefault-de) · [fr](API-UO-SetDefault-fr) · [it](API-UO-SetDefault-it) · [es](API-UO-SetDefault-es) · [zh-tw](API-UO-SetDefault-zh-tw) · [ja](API-UO-SetDefault-ja) · [ko](API-UO-SetDefault-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
