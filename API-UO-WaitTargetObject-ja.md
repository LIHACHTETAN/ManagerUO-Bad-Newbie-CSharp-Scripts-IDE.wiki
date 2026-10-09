# UO.WaitTargetObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。

## 正確な構文

```text
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
UO.WaitTargetObject(id:String) -> Unit
```

## パラメーター

- `id` — 項目または文字の Serial/ID、数値または hex/10 進数文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 になります。 1 つの引数で 1 つの目標を指定します。数値形式と文字列形式も同様に TicksTarget を更新します。
- `ObjID` — 項目または文字の Serial/ID、数値または hex/10 進数文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 になります。 1 つの引数で 1 つの目標を指定します。数値形式と文字列形式も同様に TicksTarget を更新します。
- `id1` — 項目または文字の Serial/ID、数値または hex/10 進数文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 になります。フォームの最初の目標は 2 行にすることです。
- `id2` — 項目または文字の Serial/ID、数値または hex/10 進数文字列、self/backpack/lasttarget/lastobject、または保存された名前 AddObject。これはtypeではありません。名前付きオブジェクトを操作する前に、Exists を確認してください。未解決のエイリアスは serial 0 になります。フォームの 2 番目の目的は 2 行であることです。次の個々のスコープに適用されます。

## 戻り値

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

## 動作

- チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。
- 連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/コンテナーはそれを消費しません。
- CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーンアップします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。
- 応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. WaitTargetObject

サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。

登録フォーム:
```text
UO.WaitTargetObject(id:String) -> Unit
UO.WaitTargetObject(ObjID:Any) -> Unit
UO.WaitTargetObject(id1:String, id2:String) -> Unit
```

チームは応答を準備するだけであり、アイテム、スキル、呪文自体は使用しません。次のサーバー ターゲットは、クライアント フレームの処理時に準備されたターゲットを受け取ります。

テストされたフラグメント C#:
```csharp
public void WaitTargetObject(string id) => WaitTargetObject(GetObject(id));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 2. WaitTargetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

連続した呼び出しにより、共通のクライアント キューが形成されます。オブジェクトと座標ターゲットは一度に 1 つずつ処理されます。ローカル選択ウィンドウ ClientRequest*/Info/コンテナーはそれを消費しません。

テストされたフラグメント C#:
```csharp
public void WaitTargetObject(int id)
        {
            bridge.WaitTargetObject(id);
            ticksTarget = Timer();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 3. WaitTargetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

CancelWaitTarget はキューをクリアします。 TerminateAll は完全にクリーンアップします。まだ実行中のプロシージャを停止すると、そのプロシージャ自体の保留中の応答も無効になります。通常、短い手順を完了しても、準備されたターゲットはキャンセルされません。

テストされたフラグメント C#:
```csharp
public void WaitTargetObject(string id1, string id2) => WaitTargetObject(GetObject(id1), GetObject(id2));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 4. WaitTargetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            bridge.WaitTargetObject(id1, id2);
            ticksTarget = Timer();
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `WaitTargetObject`.

#### 5. ExecuteClientApiCompatibility

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
case "waittargetobject": WaitTargetObject(Arg(0)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 6. WaitTargetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
public void WaitTargetObject(int id) => _manager.QueueTarget((uint)id, _cancellationToken);
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

#### 7. WaitTargetObject

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

応答の送信は、サーバー上でのアクションを保証するものではありません。オブジェクトの範囲、アクセス可能性、可視性、およびアクション ルールがチェックされます。コントロールするには、ゲーム結果とログを使用します。

テストされたフラグメント C#:
```csharp
public void WaitTargetObject(int id1, int id2)
        {
            _manager.QueueTarget((uint)id1, _cancellationToken);
            _manager.QueueTarget((uint)id2, _cancellationToken);
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `WaitTargetObject`.

Unit - 戻り値はありません。別の回線で電話してください。 true/false、serial、または type としては使用しないでください。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。


## 使用例

### スキルを事前に選択してください

```vb
# スキルを事前に選択してください
#
# サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # id="self" - あなたのキャラクターの serial。 CancelWaitTarget は、以前に用意された回答を削除します。
    # UseSkill はスキルを要求します。彼のサーバーサイトは準備されたターゲットを受け取ります。

    UO.CancelWaitTarget()
    UO.WaitTargetObject('self')
    UO.UseSkill('Anatomy')
END SUB
```

**パラメーターと実行の説明:**

- id="self" - あなたのキャラクターの serial。 CancelWaitTarget は、以前に用意された回答を削除します。
- UseSkill はスキルを要求します。彼のサーバーサイトは準備されたターゲットを受け取ります。

### 既知のオブジェクトを数値 serial で選択します

```vb
# 既知のオブジェクトを数値 serial で選択します
#
# サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # objectId - 例 serial: 自分のものに置き換えます。これはgraphic/typeではありません。
    # ここでターゲットは準備されたばかりです。スクリプトの次のステップでは、次のアクションを呼び出す必要があります。
    # 本当にtargetを期待しています。

    VAR objectId = 0x40001234
    IF UO.Exists(objectId) THEN
        UO.WaitTargetObject(objectId)
        UO.Print('Object target prepared')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- objectId - 例 serial: 自分のものに置き換えます。これはgraphic/typeではありません。
- ここでターゲットは準備されたばかりです。スクリプトの次のステップでは、実際に target を予期するアクションを呼び出す必要があります。

### 2 つの照準器: 最初のオブジェクトと 2 番目のオブジェクト

```vb
# 2 つの照準器: 最初のオブジェクトと 2 番目のオブジェクト
#
# サーバーサイトに対する 1 つまたは 2 つの連続した serial 応答を準備します。
#
# Unit - 戻り値はありません。別の回線で電話してください。 true/falseとしては使用しないでください。
# serial または type。互換性のあるフォームのメタデータ Any は、実際の結果 Unit を変更しません。

SUB Main()
    # source および destination は、AddObject の事前定義された名前です。 GetSerial は行を返します
    # 形状id1/id2に適しています。
    # 最初のサーバーサイトは first を使用し、2 番目のサーバーサイトは second を使用します。 2人でのアクションにのみ適しています
    # 連続した光景。別のアクションを実行する前に、不要な 2 番目のターゲットをクリアしてください。

    VAR first = UO.GetSerial('source')
    VAR second = UO.GetSerial('destination')
    IF UO.Exists(first) AND UO.Exists(second) THEN
        UO.CancelWaitTarget()
        UO.WaitTargetObject(first, second)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- source および destination は、AddObject の事前定義された名前です。 GetSerial は、id1/id2 の形式に適した行を返します。
- 最初のサーバーサイトは first を使用し、2 番目のサーバーサイトは second を使用します。 2 つの連続照準器を使用するアクションにのみ適しています。別のアクションを実行する前に、不要な 2 番目のターゲットをクリアしてください。

---

[ru](API-UO-WaitTargetObject) · [en](API-UO-WaitTargetObject-en) · [uk](API-UO-WaitTargetObject-uk) · [de](API-UO-WaitTargetObject-de) · [fr](API-UO-WaitTargetObject-fr) · [it](API-UO-WaitTargetObject-it) · [es](API-UO-WaitTargetObject-es) · [zh-tw](API-UO-WaitTargetObject-zh-tw) · [ja](API-UO-WaitTargetObject-ja) · [ko](API-UO-WaitTargetObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
