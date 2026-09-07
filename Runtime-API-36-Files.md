# Runtime API — Файлы

**Версия 51.0.1 · Символов: 13**

[Оглавление](Runtime-API-Manual) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-file"></a>
### [File](API-File)

Создаёт объект доступа к файлу, но не открывает его автоматически. Доступные методы: Open(), Create(), Close(), WriteLn(value), ReadNumber(). Open открывает чтение; Create открывает запись с начала и НЕ обрезает существующий более длинный файл. WriteLn записывает строку, ReadNumber читает строку как десятичный Integer, иначе даёт 0. Полный контракт — в разделе файловых объектов.

<a id="api-getprofile"></a>
### [GetProfile](API-GetProfile)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-memorystream"></a>
### [MemoryStream](API-MemoryStream)

Создаёт пустой двоичный поток в памяти. Методы: Clear(), Length(), Position(), Rewind(), ReadByte(), ToArray(), SaveToFile(path). ReadByte возвращает -1 в конце. Поток можно передать в HTTP_Get; отдельного метода WriteByte в данной реализации нет.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](API-UO-ChangeProfile)

Switches the **disconnected** Yoko/ClassicUO profile selection to another existing character profile on the current server. Character metadata saved with the profile is used to configure the next login/reconnect. The current profile is saved and unloaded before the new selection is accepted.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](API-UO-ExtChangeProfile)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](API-UO-GetProfile)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](API-UO-LoadHotkeys)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](API-UO-ProfileName)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](API-UO-ProfileShardName)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](API-UO-ReqProfile)

Operates on the active Yoko/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](API-UO-ResetProfile)

Resets the **currently loaded ClassicUO/Yoko character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](API-UO-SaveConfig)

Сохраняет текущую конфигурацию.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](API-UO-SaveHotkeys)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
