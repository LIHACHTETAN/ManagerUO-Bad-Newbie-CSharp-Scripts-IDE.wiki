# UO.GetStatus

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定された mobile にサーバー ステータス リクエストを送信します。

## 正確な構文

```text
UO.GetStatus(id:Integer) -> Unit
UO.GetStatus(id:String) -> Unit
```

## パラメーター

- `id` — Serial オブジェクトまたはサポートされている名前 self/backpack/lasttarget/保存されたオブジェクト。 runtime では、数値文字列と 0x 文字列が許可されます。

## 戻り値

Unit - 戻り値はありません。

## 動作

- String-form は、GetObject を通じて名前を解決します。 Integer フォームは serial を直接転送します。 Bridge は GameActions.RequestMobileStatus(world,serial,true) を呼び出します。このコマンドはデータを返さず、応答を待ちません。ワールドアップデート後、GetHP/GetMaxHPとその他のgettersを個別にお読みください。

### 内部関数: パラメータ、状態、および実際の実装

以下は、実際の C# メソッドとこのコマンドの実行可能なブランチです。 BASIC 呼び出しでは、上記のパラメーター コントラクトを使用します。 C# 名は実装を確認するために指定されており、追加の UO コマンドではありません。

#### 1. GetStatus

指定された mobile にサーバー ステータス リクエストを送信します。 String 形式は、GetObject を通じて名前を解決します。 Integer フォームは serial を直接転送します。 Bridge は GameActions.RequestMobileStatus(world,serial,true) を呼び出します。このコマンドはデータを返さず、応答を待ちません。ワールドアップデート後、GetHP/GetMaxHPとその他のgettersを個別にお読みください。

```csharp
public void GetStatus(string id) => GetStatus(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetStatus`.

#### 2. GetStatus

`GetStatus` メソッドは、クライアント実装の次の部分を実行します。その引数と結果のブランチはソース コードに表示されます。この段階で、`GetStatus` が呼び出されます。

```csharp
public void GetStatus(int id) => bridge.GetStatus(id);
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetStatus`.

#### 3. GetStatus

`GetStatus` メソッドは、クライアント実装の次の部分を実行します。その引数と結果の分岐はソース コードに表示されます。

```csharp
public void GetStatus(int id)
        {
            Invoke(() => GameActions.RequestMobileStatus(_world, (uint)id, true));
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetStatus`.

外部コマンドの結果: Unit - 戻り値なし。


## 使用例

### ステータスをリクエストする

```vb
# ステータスをリクエストする
#
# 指定された mobile にサーバー ステータス リクエストを送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # ステータス要求は、応答を待たずに送信されます。

    # ステータス要求は、応答を待たずに送信されます。
    UO.GetStatus('self')
END SUB
```

**パラメーターと実行の説明:**

- ステータス要求は、応答を待たずに送信されます。

### serialのリクエスト

```vb
# serialのリクエスト
#
# 指定された mobile にサーバー ステータス リクエストを送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # Integer フォームは同じリクエストを送信します。

    # Integer フォームは同じリクエストを送信します。
    VAR id = UO.Self()
    UO.GetStatus(id)
END SUB
```

**パラメーターと実行の説明:**

- Integer フォームは同じリクエストを送信します。

### 休憩後の読書

```vb
# 休憩後の読書
#
# 指定された mobile にサーバー ステータス リクエストを送信します。
#
# Unit - 戻り値はありません。

SUB Main()
    # 一時停止しても、新しい答えが得られるとは限りません。 getters は現在のローカル モデルを返します。

    # 一時停止しても、新しい答えが得られるとは限りません。 getters は現在のローカル モデルを返します。
    UO.GetStatus('self')
    WAIT(500)
    UO.Print(STR(UO.GetHP())+'/'+STR(UO.GetMaxHP()))
END SUB
```

**パラメーターと実行の説明:**

- 一時停止しても、新しい答えが得られるとは限りません。 getters は現在のローカル モデルを返します。

---

[ru](API-UO-GetStatus) · [en](API-UO-GetStatus-en) · [uk](API-UO-GetStatus-uk) · [de](API-UO-GetStatus-de) · [fr](API-UO-GetStatus-fr) · [it](API-UO-GetStatus-it) · [es](API-UO-GetStatus-es) · [zh-tw](API-UO-GetStatus-zh-tw) · [ja](API-UO-GetStatus-ja) · [ko](API-UO-GetStatus-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
