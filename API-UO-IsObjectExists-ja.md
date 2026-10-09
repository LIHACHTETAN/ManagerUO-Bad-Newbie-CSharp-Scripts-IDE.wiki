# UO.IsObjectExists

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。

## 正確な構文

```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。

## 戻り値

Integer 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 Integer 0 - オブジェクトはクライアントにとって不明であるか、削除されているか、エイリアスが設定されていません。これはオブジェクトの存在に関するサーバー応答ではありません。表示領域外のアイテムがサーバー上に存在し、ここで 0 を与える可能性があります。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。

登録フォーム:
```text
UO.IsObjectExists(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. Exists

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int Exists(int id) => Invoke(() => _world.Get((uint)id) != null ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `Exists`.

Integer 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 Integer 0 - オブジェクトはクライアントにとって不明であるか、削除されているか、エイリアスが設定されていません。これはオブジェクトの存在に関するサーバー応答ではありません。表示領域外のアイテムがサーバー上に存在し、ここで 0 を与える可能性があります。


## 使用例

### バックパックが利用可能かどうかを確認してください

```vb
# バックパックが利用可能かどうかを確認してください
#
# クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
#
# Integer 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 Integer 0 - オブジェクト
# クライアントにとって不明、削除されているか、エイリアスがインストールされていません。これは存在に関するサーバー応答ではありません
# オブジェクト: 表示領域外のオブジェクトはサーバー上に存在することができ、ここでは 0 を与えます。

SUB Main()
    # 引数 backpack は、自分のキャラクターのバックパック serial のエイリアスです。
    # 1 は、バックパックの中身がすでに完全に受け取られたこと、またはバックパックが開封されたことを意味するものではありません。

    VAR present = UO.IsObjectExists('backpack')
    IF present THEN
        UO.Print('Backpack is loaded')
    ELSE
        UO.Print('Backpack is unavailable')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 引数 backpack は、自分のキャラクターのバックパック serial のエイリアスです。
- 1 は、バックパックの中身がすでに完全に受け取られたこと、またはバックパックが開封されたことを意味するものではありません。

### 保存したserialを再確認します

```vb
# 保存したserialを再確認します
#
# クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
#
# Integer 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 Integer 0 - オブジェクト
# クライアントにとって不明、削除されているか、エイリアスがインストールされていません。これは存在に関するサーバー応答ではありません
# オブジェクト: 表示領域外のオブジェクトはサーバー上に存在することができ、ここでは 0 を与えます。

SUB Main()
    # target には、特定の serial が格納されます。新しい値 lasttarget はこれを置き換えません。
    # 500 ミリ秒の一時停止の後、オブジェクトが表示されなくなる可能性があるため、チェックが再度実行されます。

    VAR target = UO.GetSerial('lasttarget')
    WAIT(500)
    IF UO.IsObjectExists(target) THEN
        UO.Print(UO.GetName(target))
    ELSE
        UO.Print('Saved target is no longer loaded')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- target には、特定の serial が格納されます。新しい値 lasttarget はこれを置き換えません。
- 500 ミリ秒の一時停止の後、オブジェクトが表示されなくなる可能性があるため、チェックが再度実行されます。

### ID 書式設定とオブジェクトの存在を区別する

```vb
# ID 書式設定とオブジェクトの存在を区別する
#
# クライアントのローカル環境に削除されていないオブジェクトが存在するかどうかを確認します。
#
# Integer 1 - serial はロードされたアイテムまたは mobile に解決されるようになりました。 Integer 0 - オブジェクト
# クライアントにとって不明、削除されているか、エイリアスがインストールされていません。これは存在に関するサーバー応答ではありません
# オブジェクト: 表示領域外のオブジェクトはサーバー上に存在することができ、ここでは 0 を与えます。

SUB Main()
    # GetSerial は、オブジェクトがない場合でも、数値 1073746484 を 0x40001234 としてフォーマットします。
    # 次のチェックのみが、現在のローカル ワールドにおけるこの serial の存在を報告します。

    VAR serial = UO.GetSerial('1073746484')
    UO.Print('Serial: ' + serial)
    VAR present = UO.IsObjectExists(serial)
    UO.Print('Present 1/0: ' + STR(present))
END SUB
```

**パラメーターと実行の説明:**

- GetSerial は、オブジェクトがない場合でも、数値 1073746484 を 0x40001234 としてフォーマットします。
- 次のチェックのみが、現在のローカル ワールドにおけるこの serial の存在を報告します。

---

[ru](API-UO-IsObjectExists) · [en](API-UO-IsObjectExists-en) · [uk](API-UO-IsObjectExists-uk) · [de](API-UO-IsObjectExists-de) · [fr](API-UO-IsObjectExists-fr) · [it](API-UO-IsObjectExists-it) · [es](API-UO-IsObjectExists-es) · [zh-tw](API-UO-IsObjectExists-zh-tw) · [ja](API-UO-IsObjectExists-ja) · [ko](API-UO-IsObjectExists-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
