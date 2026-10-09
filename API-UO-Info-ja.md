# UO.Info

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ロードされたアイテムまたはキャラクターに関する情報を表示します: serial、graphic/type、色、座標、オブジェクトのプロパティ。

## 正確な構文

```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

## パラメーター

- `object` — 特定の項目/文字の Serial: 数字、hex/10 進数文字列、self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus、または保存された名前 AddObject。これはtypeではありません。オブジェクトはロードされている必要があります。続行する前に、Exists を確認してください。引数のない形式では、通常のプロシージャは lasttarget を使用します。対話型コマンドでは、マウスでオブジェクトを選択するように求められます。

## 戻り値

Unit - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

## 動作

- コマンド ライン/コマンド マクロで、info は引数なしで十字線を開き、次に Basic Object Information ウィンドウとメッセージを開きます。 info serial は、視界がなくてもすぐにウィンドウが開き、情報が表示されます。
- AutoLoad を含む通常の SUB/FUNCTION では、Info はテキストをログに出力し、ウィンドウや手動照準器を作成しません。プログラムで個々の値を読み取るには、GetSerial/GetGraphic/GetX/GetQuantity およびその他の getters を使用します。
- オブジェクト タイプによって追加フィールドが決まります。オブジェクトには Container、Layer、Amount があります。キャラクターには HP/Mana/Stamina、notoriety などの状態があります。アクセスできないオブジェクトは、別のオブジェクトに関する情報ではなく、メッセージを提供します。
- Info refers to objects; InfoGump/InfoGumps - サーバー ウィンドウへ、InfoTile - グランド/静的。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteLegacyManualAlias

ロードされたアイテムまたはキャラクターに関する情報を表示します: serial、graphic/type、色、座標、オブジェクトのプロパティ。

登録フォーム:
```text
UO.Info() -> Unit
UO.Info(object:Any) -> Unit
```

コマンド ライン/コマンド マクロで、info を引数なしで十字線を開くと、Basic Object Information ウィンドウとメッセージが開きます。 info serial は、視界がなくてもすぐにウィンドウが開き、情報が表示されます。

テストされたフラグメント C#:
```csharp
case "info":
                {
                    if (arguments.Length == 0 && bridge.RequestInteractiveObjectInfoTarget() != 0)
                        break;
                    int id = Arg(0, bridge.LastTarget);
                    SystemMessage(bridge.GetObjectInfoText(id));
                    break;
                }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveObjectInfoTarget

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

AutoLoad を含む通常の SUB/FUNCTION では、Info はテキストをログに出力し、ウィンドウや手動照準器を作成しません。プログラムで個々の値を読み取るには、GetSerial/GetGraphic/GetX/GetQuantity およびその他の getters を使用します。

テストされたフラグメント C#:
```csharp
public int RequestInteractiveObjectInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected is Entity;
                    string result = valid
                        ? FormatObjectInfo((Entity)selected)
                        : "UO.Info: select an item or mobile; the selected target is not an object.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Object Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.Info: target an item or mobile.");
                return 1;
            });
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `RequestInteractiveObjectInfoTarget`.

#### 3. GetObjectInfoText

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

オブジェクト タイプによって追加フィールドが決まります。オブジェクトには Container、Layer、Amount があります。キャラクターには HP/Mana/Stamina、notoriety などの状態があります。アクセスできないオブジェクトは、別のオブジェクトに関する情報ではなく、メッセージを提供します。

テストされたフラグメント C#:
```csharp
public string GetObjectInfoText(int id) => Invoke(() =>
        {
            uint serial = unchecked((uint)id);
            if (_world.Get(serial) is not Entity entity || entity.IsDestroyed)
                return $"UO.Info: object is unavailable: 0x{serial:X8}";

            string result = FormatObjectInfo(entity);
            OpenInteractiveInfoGump("Basic Object Information", result);
            return result;
        });
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetObjectInfoText`.

Unit - 戻り値はありません。結果を serial、graphic/type、数量、または true/false として割り当てることはできません。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。


## 使用例

### Information about yourself from the script

```vb
# Information about yourself from the script
#
# ロードされたアイテムまたはキャラクターに関する情報を表示します: serial、graphic/type、色、
# オブジェクトの座標とプロパティ。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # object=self - own character.
    # The text is output to the journal. Info does not have a return string.

    UO.Info('self')
END SUB
```

**パラメーターと実行の説明:**

- object=self - own character.
- The text is output to the journal. Info does not have a return string.

### 名前付きオブジェクトを確認する

```vb
# 名前付きオブジェクトを確認する
#
# ロードされたアイテムまたはキャラクターに関する情報を表示します: serial、graphic/type、色、
# オブジェクトの座標とプロパティ。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # chest must be specified via AddObject; this is serial of the chest.
    # Exists は、不足しているオブジェクトに関する情報の要求を防ぎます。

    IF UO.Exists('chest') THEN
        UO.Info('chest')
    ELSE
        UO.Print('Chest is not loaded')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- chest must be specified via AddObject; this is serial of the chest.
- Exists は、不足しているオブジェクトに関する情報の要求を防ぎます。

### Last target and separate reading type

```vb
# Last target and separate reading type
#
# ロードされたアイテムまたはキャラクターに関する情報を表示します: serial、graphic/type、色、
# オブジェクトの座標とプロパティ。
#
# Unit - 戻り値はありません。結果を serial、graphic/type、
# 数量または true/false。情報はスクリプトに返されるのではなく、インターフェイス/ログに出力されます。

SUB Main()
    # Info() in this procedure selects lasttarget.
    # GetGraphic は、数値 graphic/type を個別に返します。 Info itself does not return anything.

    IF UO.Exists('lasttarget') THEN
        UO.Info()
        VAR graphic = UO.GetGraphic('lasttarget')
        UO.Print(UO.Int2Hex(graphic))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Info() in this procedure selects lasttarget.
- GetGraphic は、数値 graphic/type を個別に返します。 Info itself does not return anything.

---

[ru](API-UO-Info) · [en](API-UO-Info-en) · [uk](API-UO-Info-uk) · [de](API-UO-Info-de) · [fr](API-UO-Info-fr) · [it](API-UO-Info-it) · [es](API-UO-Info-es) · [zh-tw](API-UO-Info-zh-tw) · [ja](API-UO-Info-ja) · [ko](API-UO-Info-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
