# UO.InJournalBetweenTimes

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.

## Точний синтаксис

```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

## Параметри

- `pattern` — Шуканий підрядок або кілька альтернатив через |, наприклад success|failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `text` — Шуканий підрядок або кілька альтернатив через |, наприклад success|failed. Прогалини з обох боків кожної альтернативи видаляються, порожні альтернативи пропускаються. Це звичайний текст, не регулярний вираз. Використовуйте непустий шаблон.
- `startTime` — Обов'язкова мітка Now(): Integer мілісекунд від початку runtime. 0 - початок виконання. Це не вік запису та не дробова дата LineTime.
- `endTime` — Необов'язкова кінцева мітка Now(). Якщо опущена або непозитивна, використовується поточний час. Позитивні межі можна передати у зворотному порядку; майбутній кордон обмежується поточним часом.
- `limit` — Необов'язковий четвертий аргумент: -1 - без ліміту та без урахування регістру; позитивне число - максимум рядків в інтервалі з урахуванням регістру; 0 та негативні значення крім -1 – не перевіряти рядки.
- `maxLinesOrIgnoreCase` — Інше ім'я четвертого аргументу limit у сумісній реєстрації: -1 відключає ліміт та облік регістру, інакше невід'ємний ліміт рядків.

## Повертає

Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1 - найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевірте result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

## Поведінка

- Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.
- У формах із двох або трьох аргументів регістр враховується. Кордони включаються. Обчислення інтервалу не зупиняє скрипт.
- Тут передавайте цілі позначки Now(). LineTime повертає іншу одиницю. Первинний довідник:  .

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. InJournalBetweenTimes

Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.

Зареєстровані форми:
```text
UO.InJournalBetweenTimes(pattern:String, startTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any) -> Any
UO.InJournalBetweenTimes(pattern:String, startTime:Integer, endTime:Integer, limit:Integer) -> Integer
UO.InJournalBetweenTimes(text:Any, startTime:Any, endTime:Any, maxLinesOrIgnoreCase:Any) -> Any
```

Пошук та Journal/GetJournal/LastJournalMessage зберігають текст і поля одного запису в поточному скрипті. Нові повідомлення не підміняють ці поля. Якщо запис витіснено з обмеженого журналу, збережені поля залишаються, але LineIndex/GetFoundedTextIndex повертають -1. Наступний пошук чи читання вибирає інший запис; невдалий пошук, неправильний індекс та очищення через цей скрипт скидають вибір.

Перевірений фрагмент C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime)
            => InJournalBetweenTimesCore(pattern, startTime, CurrentJournalTime(), -1, ignoreCase: false);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InJournalBetweenTimes`.

#### 2. InJournalBetweenTimes

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

У формах із двох або трьох аргументів регістр враховується. Кордони включаються. Обчислення інтервалу не зупиняє скрипт.

Перевірений фрагмент C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime)
            => InJournalBetweenTimesCore(pattern, startTime, endTime, -1, ignoreCase: false);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InJournalBetweenTimes`.

#### 3. InJournalBetweenTimes

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Тут передавайте цілі позначки Now(). LineTime повертає іншу одиницю. Первинний довідник:  .

Перевірений фрагмент C#:
```csharp
public int InJournalBetweenTimes(string pattern, int startTime, int endTime, int limit)
            => InJournalBetweenTimesCore(pattern, startTime, endTime,
                limit == -1 ? -1 : Math.Max(0, limit), ignoreCase: limit == -1);
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `InJournalBetweenTimes`.

#### 4. ExecuteClientApiCompatibility

Вхідні значення та дзвінки беруться з попереднього етапу. Конкретний метод читає/змінює лише наведені нижче дані.

Тут передавайте цілі позначки Now(). LineTime повертає іншу одиницю. Первинний довідник:  .

Перевірений фрагмент C#:
```csharp
case "injournalbetweentimes":
                    if (arguments.Length > 3)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2), Arg(3)));
                    if (arguments.Length > 2)
                        return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1), Arg(2)));
                    return new InjectionValue(InJournalBetweenTimes(Text(0), Arg(1)));
```

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1 - найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевірте result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.


## Приклади

### Перевірити повідомлення після дії

```vb
# Перевірити повідомлення після дії
#
# Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # started зберігається до UseSkill. endTime опущено - до поточного часу; hidden - приклад
    # серверного тексту.
    # Регістр враховується. Повідомлення не доводить поточного статусу; UO.Hidden() читає стан
    # персонажа.

    VAR started = Now()
    UO.UseSkill('Hiding')
    UO.Wait(500)
    IF UO.InJournalBetweenTimes('hidden', started) > 0 THEN
        UO.Print(UO.GetFoundedText())
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- started зберігається до UseSkill. endTime опущено - до поточного часу; hidden – приклад серверного тексту.
- Регістр враховується. Повідомлення не доводить поточного статусу; UO.Hidden() читає стан персонажа.

### Зафіксований інтервал від початку

```vb
# Зафіксований інтервал від початку
#
# Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # startTime = 0 - початок виконання; ended - збережена кінцева мітка в мілісекундах.
    # Нові повідомлення після ended не включаються. Старі записи до запуску runtime також поза
    # інтервалу.

    VAR ended = Now()
    VAR found = UO.InJournalBetweenTimes('notice', 0, ended)
    UO.Print('Search result: ' + STR(found))
END SUB
```

**Пояснення параметрів і виконання:**

- startTime = 0 - початок виконання; ended - збережена кінцева мітка в мілісекундах.
- Нові повідомлення після ended не включаються. Старі записи до запуску runtime також поза інтервалом.

### Інтервал та альтернативи без урахування регістру

```vb
# Інтервал та альтернативи без урахування регістру
#
# Шукає рядок між двома мітками часу виконання та зберігає найновіший відповідний запис.
#
# Integer - 0, якщо збігу немає; інакше поточний індекс найновішого відповідного рядка плюс 1 (1
# - Найновіший запис, 2 - попередній). Це не кількість збігів та не serial. Перевіряйте
# result > 0. Для тексту використовуйте GetFoundedText(), для кількості – LineCount(). У цьому
# BASIC API використовується індекс плюс 1; нуль означає відсутність збігу.

SUB Main()
    # Останній -1 знімає обмеження рядків та відключає регістр. Третій аргумент - кінцева мітка,
    # не затримка.
    # Результат ID: 0 для success, 1 для failed. Перевірка found > 0 є обов'язковою.

    VAR started = Now()
    UO.Wait(350)
    VAR found = UO.InJournalBetweenTimes('success|failed', started, Now(), -1)
    IF found > 0 THEN
        UO.Print(STR(UO.GetFoundedTextID()))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Останній -1 знімає обмеження рядків та відключає регістр. Третій аргумент – кінцева мітка, не затримка.
- Результат ID: 0 для success, 1 для failed. Перевірка found > 0 є обов'язковою.

---

[ru](API-UO-InJournalBetweenTimes) · [en](API-UO-InJournalBetweenTimes-en) · [uk](API-UO-InJournalBetweenTimes-uk) · [de](API-UO-InJournalBetweenTimes-de) · [fr](API-UO-InJournalBetweenTimes-fr) · [it](API-UO-InJournalBetweenTimes-it) · [es](API-UO-InJournalBetweenTimes-es) · [zh-tw](API-UO-InJournalBetweenTimes-zh-tw) · [ja](API-UO-InJournalBetweenTimes-ja) · [ko](API-UO-InJournalBetweenTimes-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
