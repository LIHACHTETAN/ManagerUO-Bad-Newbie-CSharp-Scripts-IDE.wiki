# UO.NumGumpButton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

厳密なウィンドウ インデックスと正確な ButtonID によって、既存のサーバーのガンプ ボタンをアクティブにします。

## 正確な構文

```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。
- `Value` — 通常のボタンの説明の Integer - ButtonID。行番号でも、graphic ボタンでも、GumpID でもありません。

## 戻り値

Integer (Boolean) - 1、ウィンドウとボタンが見つかり、ローカル アクションが実行された場合。ウィンドウ/ボタンがない場合は、0。ページを変更すると、1 も返されます。サーバー処理の確認ではありません。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- ボタン SwitchPage はページをローカルに切り替えます。 Activate ボタンはガンプ応答を引き起こします。通常は窓が閉まります。 SendGumpSelect とは異なり、このコマンドには制御ツリー内の既存の ButtonID が必要です。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

厳密なウィンドウ インデックスと正確な ButtonID によって、既存のサーバーのガンプ ボタンをアクティブにします。

登録フォーム:
```text
UO.NumGumpButton(GumpIndex:Any, Value:Any) -> Integer
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
case "numgumpbutton": return (bridge is IApiGumpAccess buttons
                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. ActivateGumpButton

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ボタン SwitchPage はページをローカルに切り替えます。 Activate ボタンはガンプ応答を引き起こします。通常は窓が閉まります。 SendGumpSelect とは異なり、このコマンドには制御ツリー内の既存の ButtonID が必要です。

テストされたフラグメント C#:
```csharp
public int ActivateGumpButton(int gumpId, int buttonId)
            => Invoke(() => ActivateGumpButtonUnsafe(ResolveGumpUnsafe(gumpId), buttonId));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `ActivateGumpButton`.

Integer (Boolean) - 1、ウィンドウとボタンが見つかり、ローカル アクションが実行された場合。ウィンドウ/ボタンがない場合は、0。ページを変更すると、1 も返されます。サーバー処理の確認ではありません。


## 使用例

### よく知られているボタンを押す

```vb
# よく知られているボタンを押す
#
# 厳密なウィンドウ インデックスと正確な ButtonID によって、既存のサーバーのガンプ ボタンをアクティブにします。
#
# Integer (Boolean) - 1、ウィンドウとボタンが見つかり、ローカル アクションが実行された場合。そうでない場合は 0
# ウィンドウ/ボタン。ページを変更すると、1 も返されます。サーバー処理の確認ではありません。

SUB Main()
    # 0 はウィンドウ インデックス、77 はインスペクタからの ButtonID の例です。フォームには実際の ID が必要です。

    VAR ok = UO.NumGumpButton(0, 77)
    IF ok = 0 THEN
        UO.Print('Button not found')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 はウィンドウ インデックス、77 はインスペクタからの ButtonID の例です。フォームには実際の ID が必要です。

### まずは窓の種類を確認してください

```vb
# まずは窓の種類を確認してください
#
# 厳密なウィンドウ インデックスと正確な ButtonID によって、既存のサーバーのガンプ ボタンをアクティブにします。
#
# Integer (Boolean) - 1、ウィンドウとボタンが見つかり、ローカル アクションが実行された場合。そうでない場合は 0
# ウィンドウ/ボタン。ページを変更すると、1 も返されます。サーバー処理の確認ではありません。

SUB Main()
    # 0x12345678 - 予想される GumpID、100 - ButtonID。これら 2 つの数字は異なる空間に属します
    # ID.

    IF UO.GetGumpID(0) = 0x12345678 THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0x12345678 - 予想される GumpID、100 - ButtonID。これら 2 つの番号は、異なるスペース ID に属します。

### ボタンの前のチェックボックスを変更する

```vb
# ボタンの前のチェックボックスを変更する
#
# 厳密なウィンドウ インデックスと正確な ButtonID によって、既存のサーバーのガンプ ボタンをアクティブにします。
#
# Integer (Boolean) - 1、ウィンドウとボタンが見つかり、ローカル アクションが実行された場合。そうでない場合は 0
# ウィンドウ/ボタン。ページを変更すると、1 も返されます。サーバー処理の確認ではありません。

SUB Main()
    # 33 - ID チェックボックス、1 - 有効、100 - ID ボタン。フラグの状態は、次の場合にのみ応答に含まれます。
    # ボタンActivate。

    IF UO.NumGumpCheckBox(0, 33, 1) THEN
        VAR ok = UO.NumGumpButton(0, 100)
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 33 - ID チェックボックス、1 - 有効、100 - ID ボタン。チェックボックスの状態は、Activate ボタンの応答にのみ含まれます。

---

[ru](API-UO-NumGumpButton) · [en](API-UO-NumGumpButton-en) · [uk](API-UO-NumGumpButton-uk) · [de](API-UO-NumGumpButton-de) · [fr](API-UO-NumGumpButton-fr) · [it](API-UO-NumGumpButton-it) · [es](API-UO-NumGumpButton-es) · [zh-tw](API-UO-NumGumpButton-zh-tw) · [ja](API-UO-NumGumpButton-ja) · [ko](API-UO-NumGumpButton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
