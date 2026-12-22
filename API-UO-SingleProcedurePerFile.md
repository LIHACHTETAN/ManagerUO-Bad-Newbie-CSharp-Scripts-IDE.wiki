<a name="uo-singleprocedureperfile"></a>
# UO.SingleProcedurePerFile

[Код точки входу](Runtime-Entry-Points#entry-uo-singleprocedureperfile)

[Українська](UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [English](EN-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Русский](RU-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Français](FR-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Italiano](IT-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [Español](ES-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [日本語](JA-UO-Topic-gameplay-settings#uo-singleprocedureperfile) · [한국어](KO-UO-Topic-gameplay-settings#uo-singleprocedureperfile)

<a name="uo-singleprocedureperfile-signatures"></a>
## C#-сигнатури

```csharp
bool UO.SingleProcedurePerFile();
void UO.SingleProcedurePerFile(bool value);
```

<a name="uo-singleprocedureperfile-purpose"></a>
## Призначення

Без параметрів читає; один параметр змінює — послідовні процедури одного файлу.

<a name="uo-singleprocedureperfile-parameters"></a>
## Параметри

| Параметр | Тип | Значення |
| --- | --- | --- |
| `value` | `bool` | `true` вмикає зазначену політику; `false` вимикає її. |

Немає параметрів. → getter.

<a name="uo-singleprocedureperfile-returns"></a>
## Повернене значення

`bool` — Поточне значення; читання не запускає дію. Setter не повертає значення.

Початкове значення: `false`.

<a name="uo-singleprocedureperfile-ownership"></a>
## Область дії

Налаштування належить поточному виконанню скрипта. Новий запуск один раз копіює власні engine/chat defaults, а не графічний Profile. Setter скрипта не змінює GUI або інші вже запущені скрипти. Іменовані об’єкти, типи, набори спорядження, списки Ignore та globals навмисно залишаються спільними у своїй задокументованій області.

Окрема команда чату змінює постійний контекст рушія: значення доступне наступним командам і копіюється новим запускам. Уже запущені скрипти зберігають свої значення. Автоматизація чату має власний контролер і продовжує працювати після повернення команди; GUI-автоматизація має окремі налаштування.

Докладніше: [стан виконання та ігрові налаштування](Script-Gameplay-Settings).

Ці параметри API належать контексту виконання скрипта. Три прапорці інтерфейсу мають окремі [правила запуску AutoLoad](AutoLoad-and-Macros#autoload-launch-rules).

<a name="uo-singleprocedureperfile-behavior"></a>
## Реальна поведінка

Керовані процедури одного файлу використовують скасовану токеном чергу допуску. Очікування не блокує ігровий потік. Звичайні прямі виклики C#-методів залишаються звичайними викликами.

`ClassicUOInjectionApiBridge.AcquireProcedureAsync → CSharpProcedureGate`.

<a name="uo-singleprocedureperfile-examples"></a>
## Самостійні приклади

Перед запуском замініть демонстраційні serial або назви власними. Кожен блок — повний окремий `.csx` без прихованої обгортки.

```csharp
bool current = UO.SingleProcedurePerFile();
UO.Print("SingleProcedurePerFile: " + current);
```

```csharp
UO.SingleProcedurePerFile(true);
bool serialWorkers = UO.SingleProcedurePerFile();
UO.Print("Managed file procedures are serial: " + serialWorkers);
```

<a name="uo-singleprocedureperfile-chat"></a>
## Через чат

Використовуйте чинний префікс чату (початково `,`). Параметри відокремлюються пробілами. Без аргументу друкується поточне значення; setter не друкує результату. `true`/`false` та `1`/`0` приймаються для bool. Рядок із пробілами або весь JSON беріть у лапки. C# та чат проходять через той самий native registry.

```text
,SingleProcedurePerFile
,SingleProcedurePerFile true
```

<a name="uo-singleprocedureperfile-related"></a>
## Пов’язані команди

[Стан виконання та ігрові налаштування](Script-Gameplay-Settings)
