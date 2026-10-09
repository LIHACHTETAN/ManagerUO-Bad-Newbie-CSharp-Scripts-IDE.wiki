# UO.TargetByResource

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。

## 正確な構文

```text
UO.TargetByResource(ObjID:Any, Resource:Any) -> Unit
```

## パラメーター

- `ObjID` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `Resource` — Graphic/type 項目を検索します。ResolveType は許可されます。これは、Pascal API のフィールド番号 resource ではありません。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- この実装では、FindType(ResolveType(Resource), -1, 0, -1, true) でアイテムを検索します。 found != 0 の場合、最初に bridge.WaitTargetObject(ObjID)、次に bridge.UseObject(found) となります。
- 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。

この実装では、FindType(ResolveType(Resource), -1, 0, -1, true) でアイテムを検索します。 found != 0 の場合、最初に bridge.WaitTargetObject(ObjID)、次に bridge.UseObject(found) となります。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. FindType

この実装では、FindType(ResolveType(Resource), -1, 0, -1, true) でアイテムを検索します。 found != 0 の場合、最初に bridge.WaitTargetObject(ObjID)、次に bridge.UseObject(found) となります。

何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindType`.

#### 3. WaitTargetObject

何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。

何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

#### 4. UseObject

何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。


## 使用例

### 直接電話

```vb
# 直接電話
#
# graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。

    # graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。
    UO.TargetByResource("self", "0x0E21")
End Sub
```

**パラメーターと実行の説明:**

- graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # この実装では、FindType(ResolveType(Resource), -1, 0, -1, true) でアイテムを検索します。 found !=の場合
    # 0、最初は bridge.WaitTargetObject(ObjID)、次に bridge.UseObject(found)。

    # この実装では、FindType(ResolveType(Resource), -1, 0, -1, true) でアイテムを検索します。 found != 0 の場合、最初に bridge.WaitTargetObject(ObjID)、次に bridge.UseObject(found) となります。
    If UO.Exists("lasttarget") Then
        UO.TargetByResource("lasttarget", "0x0E21")
    End If
End Sub
```

**パラメーターと実行の説明:**

- この実装では、FindType(ResolveType(Resource), -1, 0, -1, true) でアイテムを検索します。 found != 0 の場合、最初に bridge.WaitTargetObject(ObjID)、次に bridge.UseObject(found) となります。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# graphic でアイテムを検索し、指定されたターゲットを準備して、見つかったアイテムを使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは別個のメッセージを送信しません。
    # resource-target-パッケージ; scope=0 は、RootContainer=Player.Serial を持つ項目を選択します。
    # 在庫の内容/装備。 recursive=true は bridge によって送信されますが、このブランチは scope0 自体です
    # RootContainerを使用します。

    # 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。
    UO.TargetByResource("self", "0x0E21")
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**パラメーターと実行の説明:**

- 何も見つかりませんでした。何もインストールまたは使用されていません。このコマンドは、個別の resource-target パケットを送信しません。 scope=0 は、インベントリの内容/装備を含む、RootContainer=Player.Serial のアイテムを選択します。 recursive=true は bridge によって送信されますが、このブランチ scope0 自体は RootContainer を使用します。

---

[ru](API-UO-TargetByResource) · [en](API-UO-TargetByResource-en) · [uk](API-UO-TargetByResource-uk) · [de](API-UO-TargetByResource-de) · [fr](API-UO-TargetByResource-fr) · [it](API-UO-TargetByResource-it) · [es](API-UO-TargetByResource-es) · [zh-tw](API-UO-TargetByResource-zh-tw) · [ja](API-UO-TargetByResource-ja) · [ko](API-UO-TargetByResource-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
