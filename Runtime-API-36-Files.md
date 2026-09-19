# Runtime API — Файлы

**Символов: 10**

[Новые тематические разделы](UO-API-by-Topic) · [Алфавитный указатель](Runtime-API-Alphabetical-Index) · [Правила и сценарии](Runtime-API-Usage)

Для каждой команды доступна отдельная карточка: актуальные перегрузки, параметры, ограничения и несколько примеров.

<a id="api-uo-changeprofile"></a>
### [UO.ChangeProfile](API-UO-ChangeProfile)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Switches the **disconnected** Basic/ClassicUO profile selection to another existing character profile on the current server. Character metadata saved with the profile is used to configure the next login/reconnect. The current profile is saved and unloaded before the new selection is accepted.

<a id="api-uo-extchangeprofile"></a>
### [UO.ExtChangeProfile](API-UO-ExtChangeProfile)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Extended profile selection for a disconnected client. The command validates that the target profile exists beneath the selected server-name folder, saves/unloads the current profile, stores the selected shard in ClassicUO settings and supplies the target character to the real login character-selection flow.

<a id="api-uo-getprofile"></a>
### [UO.GetProfile](API-UO-GetProfile)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-loadhotkeys"></a>
### [UO.LoadHotkeys](API-UO-LoadHotkeys)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Reloads the macro/hotkey definitions for the **current profile** from `macros.xml`. Because profile storage is server-scoped, the file is read from the active server-name profile folder for the current character.

<a id="api-uo-profilename"></a>
### [UO.ProfileName](API-UO-ProfileName)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-profileshardname"></a>
### [UO.ProfileShardName](API-UO-ProfileShardName)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-reqprofile"></a>
### [UO.ReqProfile](API-UO-ReqProfile)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Operates on the active Basic/ClassicUO runtime, network or profile state through the registered implementation route.

<a id="api-uo-resetprofile"></a>
### [UO.ResetProfile](API-UO-ResetProfile)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Resets the **currently loaded ClassicUO/Basic character profile** to `default.json` (or built-in defaults when no default file exists). The profile identity is preserved: account/user name, connected server name and character name are copied back into the reset profile. The result is saved to the current server-specific `profile.json`.

<a id="api-uo-saveconfig"></a>
### [UO.SaveConfig](API-UO-SaveConfig)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Сохраняет текущую конфигурацию.

<a id="api-uo-savehotkeys"></a>
### [UO.SaveHotkeys](API-UO-SaveHotkeys)

[Profiles & Configuration](UO-Topic-profiles-configuration)

Writes the current macro list to the active profile's `macros.xml`. The file is stored under the current server-name/character profile directory.
