# UO.IsFemale

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

女性の性別 mobile のサインを確認します。

## 正確な構文

```text
UO.IsFemale(ObjID:Any) -> Integer
```

## パラメーター

- `id` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `ObjID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。
- `MobID` — 特定のオブジェクトの必須 serial/ID: Integer、hex 文字列またはエイリアス self、backpack、lasttarget、lastobject、lastcontainer、laststatus、finditem、lastcorpse または名前AddObject。これはgraphic/typeではありません。指定されていない名前は 0 に解決されます。このコマンドは新しい target を開きません。引数は必須です。あなた自身のために、self を渡してください。

## 戻り値

Integer 1 - ロードされた mobile には IsFemale 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。オブジェクトの所有者の人種、名前、年齢、タイプは特定されません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。
- 結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。
- オブジェクトの所有者の人種、名前、年齢、タイプは特定されません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

女性の性別特性 mobile をチェックします。

登録フォーム:
```text
UO.IsFemale(ObjID:Any) -> Integer
```

ローカル クライアント モデルが読み取られます。サーバーへのリクエストはなく、待機や移動もありません。

テストされたフラグメント C#:
```csharp
case "isfemale": return new InjectionValue(bridge.IsFemale(Arg(0, bridge.Self)));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. IsFemale

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

結果は読書の瞬間を指します。 WAIT または別のアクションの後、オブジェクトとそのフラグが変更される場合があります。

テストされたフラグメント C#:
```csharp
public int IsFemale(int id) => Invoke(() => (_world.Get(unchecked((uint)id)) as Mobile)?.IsFemale == true ? 1 : 0);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `IsFemale`.

Integer 1 - ロードされた mobile には IsFemale 属性があります。 Integer 0 - 属性がありません。オブジェクトは mobile ではありません。不明または削除されています。オブジェクトの所有者の人種、名前、年齢、タイプは特定されません。


## 使用例

### 自分の状態をチェックする

```vb
# 自分の状態をチェックする
#
# 女性の性別 mobile のサインを確認します。
#
# Integer 1 - ロードされた mobile には IsFemale 属性があります。 Integer 0 - 標識なし、オブジェクト
# mobile ではありません。不明または削除されました。所有者の人種、名前、年齢、種類を特定するものではありません
# オブジェクト。

SUB Main()
    # self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
    # オブジェクトの所有者の人種、名前、年齢、タイプは特定されません。

    VAR state = UO.IsFemale('self')
    IF state THEN
        UO.Print('Female flag is set')
    ELSE
        UO.Print('Female flag is not set')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- self 引数は明らかにその性格を選択します。 state - 1/0 のみ。
- オブジェクトの所有者の人種、名前、年齢、タイプは特定されません。

### 選択したmobileを確認してください

```vb
# 選択したmobileを確認してください
#
# 女性の性別 mobile のサインを確認します。
#
# Integer 1 - ロードされた mobile には IsFemale 属性があります。 Integer 0 - 標識なし、オブジェクト
# mobile ではありません。不明または削除されました。所有者の人種、名前、年齢、種類を特定するものではありません
# オブジェクト。

SUB Main()
    # IsNpc はアイテムと不明なオブジェクトを除外します。 target はライブ リンクではなく 1 つの serial を保存します
    # 変化するlasttargetへ。
    # 結果はフィールド IsFemale を参照します。データは受信後にのみ更新されます
    # クライアントによる対応する状態。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR state = UO.IsFemale(target)
        UO.Print('Selected mobile state 1/0: ' + STR(state))
    ELSE
        UO.Print('No loaded mobile selected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- IsNpc はアイテムと不明なオブジェクトを除外します。 target は、変化する lasttarget へのライブ リンクではなく、1 つの serial を保存します。
- 結果はフィールド IsFemale を参照します。データは、クライアントが適切な状態を受け取った後にのみ更新されます。

### 一時停止前後の状態を比較する

```vb
# 一時停止前後の状態を比較する
#
# 女性の性別 mobile のサインを確認します。
#
# Integer 1 - ロードされた mobile には IsFemale 属性があります。 Integer 0 - 標識なし、オブジェクト
# mobile ではありません。不明または削除されました。所有者の人種、名前、年齢、種類を特定するものではありません
# オブジェクト。

SUB Main()
    # WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
    # 2枚の写真を比較してみます。中間の変化が見逃される可能性があり、連続的ではありません
    # サーバーイベントへのサブスクリプション。

    VAR target = UO.GetSerial('lasttarget')
    IF UO.IsNpc(target) THEN
        VAR before = UO.IsFemale(target)
        WAIT(500)
        IF UO.IsNpc(target) THEN
            VAR after = UO.IsFemale(target)
            IF before <> after THEN
                UO.Print('Flag changed: ' + STR(before) + ' -> ' + STR(after))
            END IF
        ELSE
            UO.Print('Mobile left the local world')
        END IF
    END IF
END SUB
```

**パラメーターと実行の説明:**

- WAIT(500) — ミリ秒単位で一時停止します。その後、mobile がまだ存在するかどうかが別途確認されます。
- 2枚の写真を比較してみます。中間の変更は見逃される可能性があり、これはサーバー イベントへの継続的なサブスクリプションではありません。

---

[ru](API-UO-IsFemale) · [en](API-UO-IsFemale-en) · [uk](API-UO-IsFemale-uk) · [de](API-UO-IsFemale-de) · [fr](API-UO-IsFemale-fr) · [it](API-UO-IsFemale-it) · [es](API-UO-IsFemale-es) · [zh-tw](API-UO-IsFemale-zh-tw) · [ja](API-UO-IsFemale-ja) · [ko](API-UO-IsFemale-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
