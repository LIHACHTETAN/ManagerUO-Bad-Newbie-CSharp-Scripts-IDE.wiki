[Українська](Runtime-API-07-Identification) · [Русский](RU-Runtime-API-07-Identification) · [English](EN-Runtime-API-07-Identification) · [Deutsch](DE-Runtime-API-07-Identification) · [Français](FR-Runtime-API-07-Identification) · [Italiano](IT-Runtime-API-07-Identification) · [Español](ES-Runtime-API-07-Identification) · [繁體中文](ZH-TW-Runtime-API-07-Identification) · [日本語](JA-Runtime-API-07-Identification) · [한국어](KO-Runtime-API-07-Identification)

# ランタイム API — 識別

[家](JA-Home) · [C#](JA-CSharp-Language-Manual) · [IDE](JA-CSharp-IDE) · [UO API](JA-UO-API-by-Topic) · [A–Z](JA-Runtime-API-Alphabetical-Index) · [例](JA-Examples-and-Recipes) · [Languages](JA-Languages)

各チームは、C#-署名、パラメーター、およびいくつかの独立した例を含むカードを開きます。

<a id="api-uo-charactertitle"></a>
### [UO.CharacterTitle](JA-UO-Topic-character#uo-charactertitle)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-charname"></a>
### [UO.CharName](JA-UO-Topic-character#uo-charname)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターの名前を返します。

<a id="api-uo-chartitle"></a>
### [UO.CharTitle](JA-UO-Topic-character#uo-chartitle)

[キャラクター](JA-UO-Topic-character)

Reads the currently loaded ClassicUO map/tile/art asset data using the active client asset loaders.

<a id="api-uo-getrace"></a>
### [UO.GetRace](JA-UO-Topic-character-Part-2#uo-getrace)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-getsex"></a>
### [UO.GetSex](JA-UO-Topic-character-Part-2#uo-getsex)

[キャラクター](JA-UO-Topic-character)

現在のキャラクター/クライアントの状態またはランタイムの登録値を読み取ります。タイプは署名で指定されます。書き込むには、適切な Set メソッドが登録されている場合はそれを使用します。

<a id="api-uo-info"></a>
### [UO.Info](JA-UO-Topic-diagnostics-introspection#uo-info)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

引数を指定しないと、ロードされたアイテムまたはキャラクターを選択するためのローカル ターゲティングが有効になります。選択後、「C# オブジェクト情報」ウィンドウが開き、ログ内の情報が表示されます。 Info(serial) フォームは、ログ内の指定されたオブジェクトに関するテキストをすぐに表示し、インスペクターを開きません。インタラクティブな選択が利用できない場合、引数のないフォームでは lasttarget が使用されます。土地タイルと固定タイルには InfoTile を使用します。

<a id="api-uo-infocolor"></a>
### [UO.InfoColor](JA-UO-Topic-diagnostics-introspection#uo-infocolor)

[診断と内観](JA-UO-Topic-diagnostics-introspection)

オブジェクトの色を 16 進数 0xHHHH で記録します。引数を指定しないと、lasttarget が使用されます。戻り値はありません。

<a id="api-uo-race"></a>
### [UO.Race](JA-UO-Topic-character-Part-3#uo-race)

[キャラクター](JA-UO-Topic-character)

(拡張ステータス情報から) キャラクターの種族を数値で返します。

<a id="api-uo-sex"></a>
### [UO.Sex](JA-UO-Topic-character-Part-4#uo-sex)

[キャラクター](JA-UO-Topic-character)

現在のキャラクターの性別を返します。
