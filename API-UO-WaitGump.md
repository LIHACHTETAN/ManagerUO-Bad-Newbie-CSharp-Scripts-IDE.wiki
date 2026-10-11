# UO.WaitGump

[Home](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [API](Runtime-API-Alphabetical-Index) · [Примеры](Examples-and-Recipes)

## C#-сигнатуры

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Регистрирует последовательность одноразовых ответов на кнопки. Скрипт продолжает работу сразу; отсутствие окна не вызывает 30-секундную задержку.

## Параметры

- `triggerId` — Integer ButtonID или числовая String. Одна строка может содержать последовательность через | или запятую. Формы с 2..16 аргументами принимают последовательность; в них также допустимы массивы и вложенные последовательности. Все ID разбираются до регистрации. Пустая последовательность, более 256 ожидающих кнопок клиента или вложенность более 32 уровней вызывают ошибку без частичной регистрации.
- `Value` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger1` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger2` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger3` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger4` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger5` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger6` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger7` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger8` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger9` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger10` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger11` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger12` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger13` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger14` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger15` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.
- `trigger16` — Элемент последовательности: Integer ButtonID, числовая String, строка с |/запятой или Array таких элементов. Порядок — слева направо. Применяются общие границы и правила triggerId. Value — имя единственного параметра формы Any, также принимающей массив.

## Возвращает

void — ничего не возвращает: ни успех, ни новое значение, ни подтверждение сервера.

## Поведение

- Ищет реальную кнопку Activate с нужным ButtonID; кнопки переключения страницы и окна без нужной кнопки пропускаются. Последующие ID не обходят первый ожидающий. На одну доставку разметки — не больше одного ответа в одно окно. Обновлённая разметка может использовать тот же объект окна.
- Следующий WaitGump того же скрипта дополняет его ожидающую последовательность. Поиск не ограничен GumpID: для точного выбора используйте NumGumpButton или SendGumpSelect. ButtonID=0 сработает только при существующей кнопке Activate с ID 0; это не универсальное закрытие.
- Обычное завершение процедуры сохраняет ожидание. Отмена владельца или Terminate с его именем удаляет его ожидания; TerminateAll удаляет все, включая оставшиеся после завершения процедур. Смена мира очищает очередь. Ожидания не сохраняются в профиль.

[Примеры C#](Examples-and-Recipes). Допустимые игровые значения проверяются командой; сигнатура с `object` не определяет её числовые границы.
