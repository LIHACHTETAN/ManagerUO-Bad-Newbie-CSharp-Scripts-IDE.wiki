# UO.GumpAutoTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

最初に一致するサーバー Gump のコントロールへ一度だけ値を設定します。見つからない場合は待機中の操作を保存します。

## 正確な構文

```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

## パラメーター

- `TextEntryID` — Integer — 対象の種類に属するコントロールの正確な ID。インデックス、GumpID、ウィンドウの serial ではありません。0 は通常の ID であり、先頭要素を代わりに選びません。
- `Value` — String — 入力欄の文字列。空文字列で消去します。欄自体の文字数・文字種制限は維持されます。

## 戻り値

Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

## 動作

- 現在の UI 順で既存のウィンドウを調べ、続いて受信または再構築されたサーバーレイアウトを調べます。種類と ID が最初に一致した要素で一度だけ消費されます。特定のウィンドウにはインデックス付き NumGump* を使います。
- 待機中の入力値は自動ボタン応答より先に適用されます。同じスクリプトで種類と ID を再指定すると未実行の値を置き換えます。クライアント全体で待機中の入力操作は最大 1024 件。超過はスクリプトエラーです。
- プロシージャの正常終了後も待機操作は残ります。所有者の中止または名前付き Terminate はその操作を削除します。TerminateAll は終了済みプロシージャの分も含め全件削除します。ワールド変更でもキューを消去します。プロファイルには保存しません。
- 入力欄の制限で文字列が短縮・拒否されても、一致した要素で操作を消費します。このコマンドはボタン応答を送らず、サーバーを待ちません。GetGumpInfo/NumGumpTextEntry で文字列を確認してください。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

最初の適切なサーバーガンプで要素の値を 1 回設定します。要素がまだ存在しない場合は、待ち時間が節約されます。

登録フォーム:
```text
UO.GumpAutoTextEntry(TextEntryID:Any, Value:Any) -> Unit
```

最初に現在のインターフェイス順序で既存のウィンドウをチェックし、次に新規または更新されたサーバー レイアウトをチェックします。タイプと ID が最初に一致したときに 1 回起動します。特定のウィンドウの場合は、インデックスを指定して NumGump* を使用します。

テストされたフラグメント C#:
```csharp
case "gumpautotextentry": QueueGumpControl("textentry", Arg(0), Text(1)); return InjectionValue.Unit;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. QueueGumpControl

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

すべての保留中のフィールドは、ボタンの自動応答の前に適用されます。 1 つのスクリプト内の同じタイプの繰り返しと ID は、まだ実行されていない値を置き換えます。制限 - 1024 保留中のクライアント フィールド。それを超えるとスクリプト エラーが発生します。

テストされたフラグメント C#:
```csharp
private void QueueGumpControl(string kind, int id, string value)
        {
            if (bridge is IApiGumpAutomation automation) automation.QueueGumpControl(kind, id, value);
            else bridge.SetGumpValue(-1, kind, id, value);
        }
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `QueueGumpControl`.

#### 3. SetGumpValue

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

プロシージャが正常に完了すると、待ち時間が短縮されます。所有者またはその名前の Terminate をキャンセルすると、その期待はなくなります。 TerminateAll は、手順完了後に残ったものも含めてすべて削除します。世界を変えるとキューがクリアされます。期待値はプロファイルに保存されません。

テストされたフラグメント C#:
```csharp
public void SetGumpValue(int gumpId, string identifier, int key, string state)
        {
            if (TrySetGumpValue(gumpId, identifier, key, state) == 0)
                Error($"UO.SetGump: no matching {identifier} control in gump {gumpId}");
        }
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `SetGumpValue`.

Unit - 何も返しません。成功も、新しい値も、サーバーの確認も返しません。


## 使用例

### 開いている要素に入力

```vb
# 開いている要素に入力
#
# 最初に一致するサーバー Gump のコントロールへ一度だけ値を設定します。見つからない場合は待機中の操作を保存します。
#
# Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

SUB Main()
    # 33 は例のコントロール ID です。InfoGump の実際の ID に置き換えます。第 2 引数は設定値です。要素がなければ操作は待機します。

    UO.GumpAutoTextEntry(33, '500')
END SUB
```

**パラメーターと実行の説明:**

- 33 は例のコントロール ID です。InfoGump の実際の ID に置き換えます。第 2 引数は設定値です。要素がなければ操作は待機します。

### 開く前に入力を準備

```vb
# 開く前に入力を準備
#
# 最初に一致するサーバー Gump のコントロールへ一度だけ値を設定します。見つからない場合は待機中の操作を保存します。
#
# Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

SUB Main()
    # 33 は要素の ID、100 は確認ボタンの ButtonID の例、0x40001234 はフォームを開くオブジェクトの serial
    # です。すべて実際の値に置き換えます。後からウィンドウが届いても応答前に入力します。

    UO.GumpAutoTextEntry(33, '500')
    UO.WaitGump(100)
    UO.UseObject('0x40001234')
END SUB
```

**パラメーターと実行の説明:**

- 33 は要素の ID、100 は確認ボタンの ButtonID の例、0x40001234 はフォームを開くオブジェクトの serial です。すべて実際の値に置き換えます。後からウィンドウが届いても応答前に入力します。

### 待機中の値を置換

```vb
# 待機中の値を置換
#
# 最初に一致するサーバー Gump のコントロールへ一度だけ値を設定します。見つからない場合は待機中の操作を保存します。
#
# Unit — 戻り値はありません。成功、新しい値、サーバーの確認のいずれも返しません。

SUB Main()
    # どちらも ID 33 を指定します。要素がまだ届いていなければ最後の値が残ります。開いていれば呼び出し順に両方の変更を直ちに適用します。

    UO.GumpAutoTextEntry(33, '500')
    UO.GumpAutoTextEntry(33, '')
END SUB
```

**パラメーターと実行の説明:**

- どちらも ID 33 を指定します。要素がまだ届いていなければ最後の値が残ります。開いていれば呼び出し順に両方の変更を直ちに適用します。

---

[ru](API-UO-GumpAutoTextEntry) · [en](API-UO-GumpAutoTextEntry-en) · [uk](API-UO-GumpAutoTextEntry-uk) · [de](API-UO-GumpAutoTextEntry-de) · [fr](API-UO-GumpAutoTextEntry-fr) · [it](API-UO-GumpAutoTextEntry-it) · [es](API-UO-GumpAutoTextEntry-es) · [zh-tw](API-UO-GumpAutoTextEntry-zh-tw) · [ja](API-UO-GumpAutoTextEntry-ja) · [ko](API-UO-GumpAutoTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
