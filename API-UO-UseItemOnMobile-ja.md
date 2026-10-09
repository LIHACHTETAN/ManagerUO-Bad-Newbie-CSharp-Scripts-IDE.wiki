# UO.UseItemOnMobile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

キャラクターのターゲットを用意し、アイテムを使用します。

## 正確な構文

```text
UO.UseItemOnMobile(ItemSerial:Any, TargetSerial:Any) -> Unit
```

## パラメーター

- `ItemSerial` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。
- `TargetSerial` — Serial/ID オブジェクト: Integer、数値/hex 文字列、または確立されたエイリアス ("lasttarget" など)。これはgraphic/typeではありません。アクションを実行する前に、ロードされたオブジェクトを確認してください。

## 戻り値

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

## 動作

- ExecuteClientApiCompatibility は最初に bridge.WaitTargetObject(TargetSerial) を呼び出し、次に bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接 bridge 呼び出しでは、runtime TicksTarget/TicksUse は更新されません。
- ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前にターゲットを準備すると、すぐに到着する target を見逃すことがなくなりますが、アクションの有効性はサーバーによって判断されます。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

キャラクターのターゲットを用意し、アイテムを使用します。

ExecuteClientApiCompatibility は最初に bridge.WaitTargetObject(TargetSerial) を呼び出し、次に bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接 bridge 呼び出しでは、runtime TicksTarget/TicksUse は更新されません。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. WaitTargetObject

ExecuteClientApiCompatibility は最初に bridge.WaitTargetObject(TargetSerial) を呼び出し、次に bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接 bridge 呼び出しでは、runtime TicksTarget/TicksUse は更新されません。

ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前にターゲットを準備すると、すぐに到着する target を見逃すことがなくなりますが、アクションの有効性はサーバーによって判断されます。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

#### 3. UseObject

ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前にターゲットを準備すると、すぐに到着する target を見逃すことがなくなりますが、アクションの有効性はサーバーによって判断されます。

Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `UseObject`.

ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前にターゲットを準備すると、すぐに到着する target を見逃すことがなくなりますが、アクションの有効性はサーバーによって判断されます。


## 使用例

### 直接電話

```vb
# 直接電話
#
# キャラクターのターゲットを用意し、アイテムを使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # キャラクターのターゲットを用意し、アイテムを使用します。

    # キャラクターのターゲットを用意し、アイテムを使用します。
    UO.UseItemOnMobile("0x40001234", "self")
End Sub
```

**パラメーターと実行の説明:**

- キャラクターのターゲットを用意し、アイテムを使用します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# キャラクターのターゲットを用意し、アイテムを使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ExecuteClientApiCompatibility は最初に bridge.WaitTargetObject(TargetSerial) を呼び出し、次に
    # bridge.UseObject(ItemSerial)。引数は交換されません。これらの直接の bridge 呼び出しは、
    # runtime TicksTarget/TicksUse を更新します。

    # ExecuteClientApiCompatibility は最初に bridge.WaitTargetObject(TargetSerial) を呼び出し、次に bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接 bridge 呼び出しでは、runtime TicksTarget/TicksUse は更新されません。
    Dim item = UO.GetSerial("lastobject")
    Dim mobile = UO.GetSerial("lasttarget")
    If UO.Exists(item) And UO.Exists(mobile) Then
        UO.UseItemOnMobile(item, mobile)
    End If
End Sub
```

**パラメーターと実行の説明:**

- ExecuteClientApiCompatibility は最初に bridge.WaitTargetObject(TargetSerial) を呼び出し、次に bridge.UseObject(ItemSerial) を呼び出します。引数は交換されません。これらの直接 bridge 呼び出しでは、runtime TicksTarget/TicksUse は更新されません。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# キャラクターのターゲットを用意し、アイテムを使用します。
#
# Unit - 値なし。別の回線で電話してください。完了してもサーバーのアクションは確認されません。

Sub Main()
    # ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前のターゲットの準備
    # すぐに到着した target を渡すことはできませんが、サーバーが有効性を判断します。
    # アクション。

    # ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前にターゲットを準備すると、すぐに到着する target を見逃すことがなくなりますが、アクションの有効性はサーバーによって判断されます。
    Dim item = UO.GetSerial("lastobject")
    If UO.Exists(item) Then
        UO.UseItemOnMobile(item, "self")
        UO.Print(UO.Waiting())
    End If
End Sub
```

**パラメーターと実行の説明:**

- ターゲット/アイテムのタイプをチェックせず、cursor を待ちません。使用前にターゲットを準備すると、すぐに到着する target を見逃すことがなくなりますが、アクションの有効性はサーバーによって判断されます。

---

[ru](API-UO-UseItemOnMobile) · [en](API-UO-UseItemOnMobile-en) · [uk](API-UO-UseItemOnMobile-uk) · [de](API-UO-UseItemOnMobile-de) · [fr](API-UO-UseItemOnMobile-fr) · [it](API-UO-UseItemOnMobile-it) · [es](API-UO-UseItemOnMobile-es) · [zh-tw](API-UO-UseItemOnMobile-zh-tw) · [ja](API-UO-UseItemOnMobile-ja) · [ko](API-UO-UseItemOnMobile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
