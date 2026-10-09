# UO.IsNpc

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

オブジェクトが mobile: NPC、モンスター、または self を含むプレイヤー キャラクターであるかどうかを確認します。

## 正確な構文

```text
UO.IsNpc() -> Integer
UO.IsNpc(ObjID:Any) -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。 IsNpc のみ、引数のないフォームも登録されています。self が使用されます。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。 IsNpc のみ、引数のないフォームも登録されています。self が使用されます。

## 戻り値

Integer 1 - ロードされていますが、削除されていません mobile。 Integer 0 は、serial またはリモート オブジェクトにとって不明なアイテムです。 IsNPC という名前は「ノンプレイヤー キャラクターのみ」という意味ではなく、自分のキャラクターや他のプレイヤーも 1 を付けます。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- IsNpc と IsNPC は同じ名前であり、大文字と小文字は区別されません。この結果では、プレイヤーを NPC と確実に区別することはできません。この区別のルールはサーバーによって異なります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. IsNpc

オブジェクトが mobile: NPC、モンスター、または self を含むプレイヤー キャラクターであるかどうかを確認します。

登録フォーム:
```text
UO.IsNpc() -> Integer
UO.IsNpc(id:Integer) -> Integer
UO.IsNpc(id:String) -> Integer
UO.IsNPC(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
public int IsNpc() => IsNpc(bridge.Self);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IsNpc`.

#### 2. IsNpc

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int IsNpc(string id) => IsNpc(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IsNpc`.

#### 3. IsNpc

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

IsNpc と IsNPC は同じ名前であり、大文字と小文字は区別されません。この結果では、プレーヤーを NPC と確実に区別することはできません。この区別のルールはサーバーによって異なります。

テストされたフラグメント C#:
```csharp
public int IsNpc(int id) => bridge.IsNpc(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `IsNpc`.

#### 4. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

IsNpc と IsNPC は同じ名前であり、大文字と小文字は区別されません。この結果では、プレーヤーを NPC と確実に区別することはできません。この区別のルールはサーバーによって異なります。

テストされたフラグメント C#:
```csharp
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 5. IsNpc

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

IsNpc と IsNPC は同じ名前であり、大文字と小文字は区別されません。この結果では、プレーヤーを NPC と確実に区別することはできません。この区別のルールはサーバーによって異なります。

テストされたフラグメント C#:
```csharp
public int IsNpc(int id) => Invoke(() =>
            _world.Mobiles.Get(unchecked((uint)id)) is Mobile mobile && !mobile.IsDestroyed ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsNpc`.

Integer 1 - ロードされていますが、削除されていません mobile。 Integer 0 は、serial またはリモート オブジェクトにとって不明なアイテムです。 IsNPC という名前は「ノンプレイヤー キャラクターのみ」という意味ではなく、自分のキャラクターや他のプレイヤーも 1 を付けます。


## 使用例

### 自分の性格をチェックしてみよう

```vb
# 自分の性格をチェックしてみよう
#
# オブジェクトが mobile: NPC、モンスター、または self を含むプレイヤー キャラクターであるかどうかを確認します。
#
# Integer 1 - ロードされていますが、削除されていません mobile。 Integer 0 - serial にとって不明なアイテム、または
# リモートオブジェクト。 IsNPCという名前は「ノンプレイヤーキャラクターのみ」という意味ではありません：自分のキャラクター
# 他のプレイヤーも 1 を与えます。

SUB Main()
    # 空の括弧は、self を選択します。 mobile は serial 文字ではなく、1/0 です。
    # このチームはその個性を排除しません。

    VAR mobile = UO.IsNpc()
    IF mobile THEN
        UO.Print('Self is a loaded mobile')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 空の括弧は、self を選択します。 mobile は serial 文字ではなく、1/0 です。
- このチームはその個性を排除しません。

### mobile、オブジェクトと未知のターゲットを区別する

```vb
# mobile、オブジェクトと未知のターゲットを区別する
#
# オブジェクトが mobile: NPC、モンスター、または self を含むプレイヤー キャラクターであるかどうかを確認します。
#
# Integer 1 - ロードされていますが、削除されていません mobile。 Integer 0 - serial にとって不明なアイテム、または
# リモートオブジェクト。 IsNPCという名前は「ノンプレイヤーキャラクターのみ」という意味ではありません：自分のキャラクター
# 他のプレイヤーも 1 を与えます。

SUB Main()
    # lasttarget を事前に選択する必要があります。 Exists は、まず未知のオブジェクトを分離します。
    # 2 番目のチェックは serial target を取得します。プレイヤーを敵として分類しません。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.Exists(target) = 0 THEN
        UO.Print('Target is not loaded')
    ELSE
        IF UO.IsNPC(target) THEN
            UO.Print('Mobile: NPC or player')
        ELSE
            UO.Print('Loaded item')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- lasttarget を事前に選択する必要があります。 Exists は、まず未知のオブジェクトを分離します。
- 2 番目のチェックは serial target を取得します。プレイヤーを敵として分類しません。

### mobile からのみヒットを読み取ります

```vb
# mobile からのみヒットを読み取ります
#
# オブジェクトが mobile: NPC、モンスター、または self を含むプレイヤー キャラクターであるかどうかを確認します。
#
# Integer 1 - ロードされていますが、削除されていません mobile。 Integer 0 - serial にとって不明なアイテム、または
# リモートオブジェクト。 IsNPCという名前は「ノンプレイヤーキャラクターのみ」という意味ではありません：自分のキャラクター
# 他のプレイヤーも 1 を与えます。

SUB Main()
    # まず、オブジェクト タイプがチェックされ、次にクライアントに認識されているフィールド HP が読み取られます。
    # 他の人のヒットはサーバーによって正規化できます。 IsNpc は完全なステータスを要求しません。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR hits = UO.GetHP(target)
        VAR maximum = UO.GetMaxHP(target)
        UO.Print('Known hits: ' + STR(hits) + '/' + STR(maximum))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- まず、オブジェクト タイプがチェックされ、次にクライアントに認識されているフィールド HP が読み取られます。
- 他の人のヒットはサーバーによって正規化できます。 IsNpc は完全なステータスを要求しません。

---

[ru](API-UO-IsNpc) · [en](API-UO-IsNpc-en) · [uk](API-UO-IsNpc-uk) · [de](API-UO-IsNpc-de) · [fr](API-UO-IsNpc-fr) · [it](API-UO-IsNpc-it) · [es](API-UO-IsNpc-es) · [zh-tw](API-UO-IsNpc-zh-tw) · [ja](API-UO-IsNpc-ja) · [ko](API-UO-IsNpc-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
