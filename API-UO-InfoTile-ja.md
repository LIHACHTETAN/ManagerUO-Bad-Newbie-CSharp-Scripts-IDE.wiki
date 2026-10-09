# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

現在のマップの土地/静的オブジェクトに関する情報を表示します。

## 正確な構文

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## パラメーター

- `x` — ワールド座標 X。単一引数形式では、Y がキャラクターから取得されます。
- `y` — ワールド座標 Y。 2 つの引数は X/Y を指定します。このコマンドには、Z または map パラメーターがありません。

## 戻り値

Unit - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

## 動作

- 引数のない対話型コマンドは、ground/static のスコープを開きます。アイテムまたはキャラクターの選択は拒否されました。選択したタイルがウィンドウとジャーナルに表示されます。
- 引数のない通常のスクリプトは、スコープなしで文字の X/Y を読み取ります。座標シェイプは、指定されたセルの地面 (Land) を特に探します。Z の静的レイヤーは選択しません。
- コマンドモードでは、見つかった土地もウィンドウに表示されます。通常のスクリプトではログに情報が出力されます。配列内の静的レコードを読み取るには、GetStaticTileData/GetWorldCell を使用します。
- マップをロードする必要があります。土地がない場合、返されるオブジェクトはありません - メッセージが表示されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

現在のマップの土地/静的オブジェクトに関する情報を表示します。

登録フォーム:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

引数のない対話型コマンドは、ground/static のスコープを開きます。アイテムまたはキャラクターの選択は拒否されました。選択したタイルがウィンドウとジャーナルに表示されます。

テストされたフラグメント C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

引数のない通常のスクリプトは、スコープなしで文字の X/Y を読み取ります。座標フォームは、指定されたセルの地面 (Land) を特に探します。Z の静的レイヤーは選択しません。

テストされたフラグメント C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

コマンドモードでは、見つかった土地もウィンドウに表示されます。通常のスクリプトではログに情報が出力されます。配列内の静的レコードを読み取るには、GetStaticTileData/GetWorldCell を使用します。

テストされたフラグメント C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetTileInfoText`.

#### 4. GetX

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

マップをロードする必要があります。土地がない場合、返されるオブジェクトはありません - メッセージが表示されます。

テストされたフラグメント C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetX`.

#### 5. GetY

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

マップをロードする必要があります。土地がない場合、返されるオブジェクトはありません - メッセージが表示されます。

テストされたフラグメント C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetY`.

Unit - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。


## 使用例

### キャラクターの下の地面

```vb
# キャラクターの下の地面
#
# 現在のマップの土地/静的オブジェクトに関する情報を表示します。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # 引数はありません。手順内の X/Y はキャラクターから取得されます。
    # これは出力される情報であり、Array やレイヤー番号ではありません。

    UO.InfoTile()
END SUB
```

**パラメーターと実行の説明:**

- 引数はありません。手順内の X/Y はキャラクターから取得されます。
- これは出力される情報であり、Array やレイヤー番号ではありません。

### 指定されたセル

```vb
# 指定されたセル
#
# 現在のマップの土地/静的オブジェクトに関する情報を表示します。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # x=1445、y=1690 — 現在のカードのセル。
    # コマンドはこのセルのグランドを記述します。静的オブジェクトの場合は、インタラクティブな選択が必要です。
    # API 静的読み取り。

    UO.InfoTile(1445, 1690)
END SUB
```

**パラメーターと実行の説明:**

- x=1445、y=1690 — 現在のカードのセル。
- コマンドはこのセルのグランドを記述します。静的オブジェクトの場合は、インタラクティブな選択または静的値の API 読み取りが必要です。

### X 沿いの隣接セル

```vb
# X 沿いの隣接セル
#
# 現在のマップの土地/静的オブジェクトに関する情報を表示します。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # x のみが送信されました。 Y はキャラクターの座標のままです。
    # 高さとmapは引数として指定されません。

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**パラメーターと実行の説明:**

- x のみが送信されました。 Y はキャラクターの座標のままです。
- 高さとmapは引数として指定されません。

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
