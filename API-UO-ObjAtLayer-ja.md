# UO.ObjAtLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。

## 正確な構文

```text
UO.ObjAtLayer(LayerType:Any) -> Integer
UO.ObjAtLayer(layer:String) -> Any
```

## パラメーター

- `layer` — 1 つの必須引数: レイヤー番号 1..29 または以下のリストの文字列名。番号 0 と名前 Invalid により、0 が得られます。名前の大文字と小文字と末尾のスペースは無視されます。不明な文字列名はスクリプト エラーの原因となります。数値文字列 "1" は数値 1 を置き換えません。
- `LayerType` — 1 つの必須引数: レイヤー番号 1..29 または以下のリストの文字列名。番号 0 と名前 Invalid により、0 が得られます。名前の大文字と小文字と末尾のスペースは無視されます。不明な文字列名はスクリプト エラーの原因となります。数値文字列 "1" は数値 1 を置き換えません。

## 戻り値

数値形式は、項目の場合は Integer ～ serial を返し、空または無効なレイヤーの場合は 0 を返します。文字列形式は、項目が見つかった場合は "0x40001001" 形式の String を返し、それ以外の場合は Integer 0 を返します。これはアイテムの ID であり、レイヤー番号、graphic/type、数量ではありません。 Any 文字列フォームのメタデータは、2 つの可能な結果タイプを反映しています。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- selfの機器データをチェック中です。チームはバッグを開けたり、アイテムを装着したり、検査リクエストを送ったりすることはありません。
- 1..29 の外側の数値は、モジュロ変換なしで 0 を 256 に与えます。たとえば、257 は右手を選択できません。
- サポートされているすべての数値レイヤーと文字列名:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ObjAtLayer

自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。

登録フォーム:
```text
UO.ObjAtLayer(layer:String) -> Any
UO.ObjAtLayer(LayerType:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
public InjectionValue ObjAtLayer(string layer)
        {
            var id = bridge.ObjAtLayer(ConvertLayer(layer));
            if (id == 0)
                return InjectionValue.Zero;

            return new InjectionValue("0x" + id.ToString("X8"));
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ObjAtLayer`.

#### 2. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
case "objatlayer":
                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String
                        ? GetObject(ObjAtLayer(Text(0))) : bridge.ObjAtLayer(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 3. GetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

selfの機器データをチェック中です。チームはバッグを開けたり、アイテムを装着したり、検査リクエストを送ったりすることはありません。

テストされたフラグメント C#:
```csharp
private int GetObject(InjectionValue name)
        {
            if (TryGetObject(name, out int id))
                return id;
            return -1;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetObject`.

#### 4. GetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

1..29 の外側の数値は、モジュロ変換なしで 0 を 256 に与えます。たとえば、257 は右手を選択できません。

テストされたフラグメント C#:
```csharp
public int GetObject(string name)
        {
            if (!TryGetObject(name, out int id))
                return 0;

            return id;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetObject`.

#### 5. GetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

サポートされているすべての数値レイヤーと文字列名:

テストされたフラグメント C#:
```csharp
return GetObject(id);
        }

        private int ConvertClientSearchContainer(InjectionValue value)
        {
            int container;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetObject`.

#### 6. GetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck。

テストされたフラグメント C#:
```csharp
public int GetObject(string id)
        {
            if (Objects.TryGet(id, out var value))
                return value;

            if (NumberConversions.TryStr2Int(id, out value))
                return value;

            return 0;
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionRuntime.cs`; 機能 `GetObject`.

#### 7. ObjAtLayer

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak。

テストされたフラグメント C#:
```csharp
public int ObjAtLayer(int layer) => Invoke(() =>
            layer > (int)Layer.Invalid && layer <= (int)Layer.Bank
                ? (int)(_world.Player?.FindItemByLayer((Layer)layer)?.Serial ?? 0)
                : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ObjAtLayer`.

数値形式は、項目の場合は Integer ～ serial を返し、空または無効なレイヤーの場合は 0 を返します。文字列形式は、項目が見つかった場合は "0x40001001" 形式の String を返し、それ以外の場合は Integer 0 を返します。これはアイテムの ID であり、レイヤー番号、graphic/type、数量ではありません。 Any 文字列フォームのメタデータは、2 つの可能な結果タイプを反映しています。


## 使用例

### レイヤー名ごとに右側のアイテム

```vb
# レイヤー名ごとに右側のアイテム
#
# 自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。
#
# 数値形式は、項目の場合は Integer ～ serial を返し、空または無効なレイヤーの場合は 0 を返します。
# 文字列形式は、項目が見つかった場合は "0x40001001" 形式の String を返し、それ以外の場合は Integer 0 を返します。これ
# レイヤー番号、graphic/type、または数量ではなく、アイテムの ID。メタデータ Any 文字列形式
# 考えられる 2 種類の結果を反映します。

SUB Main()
    # Rhand はレイヤー 1 を選択します。成功した場合、hand — hex-string;存在しない場合は、番号 0。
    # STR を使用すると、可能な両方のタイプを表示できます。結果は graphic 武器と間違えられません。

    VAR hand = UO.ObjAtLayer('Rhand')
    IF hand <> 0 THEN
        UO.Print('Right hand serial: ' + STR(hand))
    ELSE
        UO.Print('Right hand is empty or unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- Rhand はレイヤー 1 を選択します。成功した場合、hand — hex-string;存在しない場合は、番号 0。
- STR を使用すると、可能な両方のタイプを表示できます。結果は graphic 武器と間違えられません。

### 番号レイヤーとアイテムのプロパティ

```vb
# 番号レイヤーとアイテムのプロパティ
#
# 自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。
#
# 数値形式は、項目の場合は Integer ～ serial を返し、空または無効なレイヤーの場合は 0 を返します。
# 文字列形式は、項目が見つかった場合は "0x40001001" 形式の String を返し、それ以外の場合は Integer 0 を返します。これ
# レイヤー番号、graphic/type、または数量ではなく、アイテムの ID。メタデータ Any 文字列形式
# 考えられる 2 種類の結果を反映します。

SUB Main()
    # 番号 2 は TwoHanded を選択します。このフォームは常に Integer を返します。
    # Exists は、項目のプロパティが読み取れるかどうかをチェックします。 GetGraphic は別の
    # type.

    VAR item = UO.ObjAtLayer(2)
    IF UO.Exists(item) THEN
        UO.Print('Two-handed layer serial: ' + STR(item))
        UO.Print('Graphic: ' + UO.GetGraphic(item))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 番号 2 は TwoHanded を選択します。このフォームは常に Integer を返します。
- Exists は、項目のプロパティが読み取れるかどうかをチェックします。 GetGraphic は別の type を返します。

### バックパックを取得し、無効なレイヤーを確認してください

```vb
# バックパックを取得し、無効なレイヤーを確認してください
#
# 自分のキャラクターの装備の指定されたレイヤーにあるアイテムを検索します。
#
# 数値形式は、項目の場合は Integer ～ serial を返し、空または無効なレイヤーの場合は 0 を返します。
# 文字列形式は、項目が見つかった場合は "0x40001001" 形式の String を返し、それ以外の場合は Integer 0 を返します。これ
# レイヤー番号、graphic/type、または数量ではなく、アイテムの ID。メタデータ Any 文字列形式
# 考えられる 2 種類の結果を反映します。

SUB Main()
    # 21 - レイヤー Backpack;結果、装備をロードする前に0が可能です。
    # 257 はリストの外にあり、常に 0 を与えます。これは、1 レイヤーの代替指定ではありません。

    VAR bag = UO.ObjAtLayer(21)
    VAR invalid = UO.ObjAtLayer(257)
    UO.Print('Backpack serial: ' + STR(bag))
    UO.Print('Invalid layer: ' + STR(invalid))
END SUB
```

**パラメーターと実行の説明:**

- 21 - レイヤー Backpack;結果、装備をロードする前に0が可能です。
- 257 はリストの外にあり、常に 0 を与えます。これは、1 レイヤーの代替指定ではありません。

---

[ru](API-UO-ObjAtLayer) · [en](API-UO-ObjAtLayer-en) · [uk](API-UO-ObjAtLayer-uk) · [de](API-UO-ObjAtLayer-de) · [fr](API-UO-ObjAtLayer-fr) · [it](API-UO-ObjAtLayer-it) · [es](API-UO-ObjAtLayer-es) · [zh-tw](API-UO-ObjAtLayer-zh-tw) · [ja](API-UO-ObjAtLayer-ja) · [ko](API-UO-ObjAtLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
