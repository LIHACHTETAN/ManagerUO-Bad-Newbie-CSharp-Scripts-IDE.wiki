# UO.WaitTargetObjectType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。

## 正確な構文

```text
UO.WaitTargetObjectType(id:Any, type:Any) -> Unit
UO.WaitTargetObjectType(id:Any, type:Any, color:Any) -> Unit
```

## パラメーター

- `id` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `type` — 2 番目のアイテムの Graphic/type、Integer/hex/type という名前。
- `color` — オプションの hue 2 番目の主題。 -1 はデフォルトでは any です。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- 最初の serial から GetObject を許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。
- 少なくとも 1 つの目標 (メッセージと CancelNextTarget) が欠落しているか非ポジティブである場合、両方の目標は設定されません。ブランチは TicksTarget を更新せず、アイテムを使用しません。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitTargetObjectType

指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。

最初の serial から GetObject を許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObjectType`.

#### 2. FindType

最初の serial から GetObject を許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。

少なくとも 1 つの目標 (メッセージと CancelNextTarget) が欠落しているか非ポジティブである場合、両方の目標は設定されません。ブランチは TicksTarget を更新せず、アイテムを使用しません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `FindType`.

#### 3. WaitTargetObject

少なくとも 1 つの目標 (メッセージと CancelNextTarget) が欠落しているか非ポジティブである場合、両方の目標は設定されません。ブランチは TicksTarget を更新せず、アイテムを使用しません。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

少なくとも 1 つの目標 (メッセージと CancelNextTarget) が欠落しているか非ポジティブである場合、両方の目標は設定されません。ブランチは TicksTarget を更新せず、アイテムを使用しません。


## 使用例

### 直接電話

```vb
# 直接電話
#
# 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。

    # 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。
    UO.WaitTargetObjectType("self", "0x0E21")
End Sub
```

**パラメーターと実行の説明:**

- 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 最初の serial から GetObject を許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方の場合
    # 正の場合、bridge.WaitTargetObject(first,second) が発生します。ターゲットの順序は維持されます。

    # 最初の serial から GetObject を許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1)
End Sub
```

**パラメーターと実行の説明:**

- 最初の serial から GetObject を許可します。 2 番目は、FindType(type,color,1,-1,false) を探します。両方が正の場合、bridge.WaitTargetObject(first,second) を呼び出します。ターゲットの順序は維持されます。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# 指定されたオブジェクトと地上で見つかったオブジェクトの 2 つの連続したターゲットを準備します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # 少なくとも 1 つのターゲットが欠落しているか非陽性である場合 (メッセージと CancelNextTarget)、両方のターゲットは存在しません。
    # が置かれている。ブランチは TicksTarget を更新せず、アイテムを使用しません。

    # 少なくとも 1 つの目標 (メッセージと CancelNextTarget) が欠落しているか非ポジティブである場合、両方の目標は設定されません。ブランチは TicksTarget を更新せず、アイテムを使用しません。
    UO.WaitTargetObjectType("self", "0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**パラメーターと実行の説明:**

- 少なくとも 1 つの目標 (メッセージと CancelNextTarget) が欠落しているか非ポジティブである場合、両方の目標は設定されません。ブランチは TicksTarget を更新せず、アイテムを使用しません。

---

[ru](API-UO-WaitTargetObjectType) · [en](API-UO-WaitTargetObjectType-en) · [uk](API-UO-WaitTargetObjectType-uk) · [de](API-UO-WaitTargetObjectType-de) · [fr](API-UO-WaitTargetObjectType-fr) · [it](API-UO-WaitTargetObjectType-it) · [es](API-UO-WaitTargetObjectType-es) · [zh-tw](API-UO-WaitTargetObjectType-zh-tw) · [ja](API-UO-WaitTargetObjectType-ja) · [ko](API-UO-WaitTargetObjectType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
