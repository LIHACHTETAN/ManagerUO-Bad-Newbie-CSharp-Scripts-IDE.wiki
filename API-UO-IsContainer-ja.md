# UO.IsContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

ロードされたアイテムの tiledata グラフィック タイプの Container フラグを確認します。

## 正確な構文

```text
UO.IsContainer(ObjID:Any) -> Integer
```

## パラメーター

- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。

## 戻り値

Integer 1 - 既知のアイテムの graphic データにコンテナ属性があります。 Integer 0 - そのような兆候はありません。オブジェクトは mobile で、不明または削除されています。これはコンテナ内の物の数ではなく、ガンプが開いている兆候でも、中身へのアクセスの確認でもありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

ロードされたアイテムの tiledata グラフィック タイプの Container フラグを確認します。

登録フォーム:
```text
UO.IsContainer(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "iscontainer": return new InjectionValue(bridge.IsContainer(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsContainer

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int IsContainer(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Item)?.ItemData.IsContainer == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsContainer`.

Integer 1 - 既知のアイテムの graphic データにコンテナ属性があります。 Integer 0 - そのような兆候はありません。オブジェクトは mobile で、不明または削除されています。これはコンテナ内の物の数ではなく、ガンプが開いている兆候でも、中身へのアクセスの確認でもありません。


## 使用例

### 最後に使用したアイテムを確認する

```vb
# 最後に使用したアイテムを確認する
#
# ロードされたアイテムの tiledata グラフィック タイプの Container フラグを確認します。
#
# Integer 1 - 既知のアイテムの graphic データにコンテナ属性があります。 Integer 0 —
# そのような兆候はありません。オブジェクトは mobile で、不明または削除されています。入っているものの数ではありません
# 容器が開いていることを示すものではなく、内容物へのアクセスが確認されたものでもありません。

SUB Main()
    # item は、オブジェクト lastobject の serial であり、その type ではありません。
    # このコマンドはコンテナー属性を読み取るだけで、オープンしません。

    VAR item = UO.GetSerial('lastobject')
    IF UO.IsContainer(item) THEN
        UO.Print('Known container: ' + item)
    ELSE
        UO.Print('Not a known container')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- item は、オブジェクト lastobject の serial であり、その type ではありません。
- このコマンドはコンテナー属性を読み取るだけで、オープンしません。

### 検索する前にコンテナを選択してください

```vb
# 検索する前にコンテナを選択してください
#
# ロードされたアイテムの tiledata グラフィック タイプの Container フラグを確認します。
#
# Integer 1 - 既知のアイテムの graphic データにコンテナ属性があります。 Integer 0 —
# そのような兆候はありません。オブジェクトは mobile で、不明または削除されています。入っているものの数ではありません
# 容器が開いていることを示すものではなく、内容物へのアクセスが確認されたものでもありません。

SUB Main()
    # bag は事前に選択する必要があり、その内容がクライアントに知られている必要があります。
    # FindType は、type ゴールド、hue および serial コンテナーを受け取ります。空の結果は証明されません
    # サーバーコンテナが空であること。

    VAR bag = UO.GetSerial('lasttarget')
    IF UO.IsContainer(bag) THEN
        VAR found = UO.FindType(0x0EED, -1, bag)
        UO.Print('Known gold item: ' + found)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- bag は事前に選択する必要があり、その内容がクライアントに知られている必要があります。
- FindType は、type ゴールド、hue および serial コンテナーを受け取ります。結果が空であっても、サーバー コンテナが空であることは証明されません。

### 在庫状況と分類を個別に確認する

```vb
# 在庫状況と分類を個別に確認する
#
# ロードされたアイテムの tiledata グラフィック タイプの Container フラグを確認します。
#
# Integer 1 - 既知のアイテムの graphic データにコンテナ属性があります。 Integer 0 —
# そのような兆候はありません。オブジェクトは mobile で、不明または削除されています。入っているものの数ではありません
# 容器が開いていることを示すものではなく、内容物へのアクセスが確認されたものでもありません。

SUB Main()
    # Exists と IsContainer は、同じ serial に関する異なる質問に答えます。
    # tiledata が不適切であるか、まだ利用できない場合、分類は予想と異なる可能性があります。そうではない
    # 宝箱への権利を確認するためにそれを使用します。

    VAR bag = UO.GetSerial('backpack')
    VAR exists = UO.Exists(bag)
    VAR container = UO.IsContainer(bag)
    UO.Print('Loaded: ' + STR(exists))
    UO.Print('Container flag: ' + STR(container))
END SUB
```

**パラメーターと実行の説明:**

- Exists と IsContainer は、同じ serial に関する異なる質問に答えます。
- tiledata が不適切であるか、まだ利用できない場合、分類は予想と異なる可能性があります。胸の権利を確認するためにそれを使用しないでください。

---

[ru](API-UO-IsContainer) · [en](API-UO-IsContainer-en) · [uk](API-UO-IsContainer-uk) · [de](API-UO-IsContainer-de) · [fr](API-UO-IsContainer-fr) · [it](API-UO-IsContainer-it) · [es](API-UO-IsContainer-es) · [zh-tw](API-UO-IsContainer-zh-tw) · [ja](API-UO-IsContainer-ja) · [ko](API-UO-IsContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
