# UO.NumGumpRadiobutton

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

サーバーガンプのラジオボタンの状態をインデックスによって設定します。

## 正確な構文

```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

## パラメーター

- `GumpIndex` — 必須 Integer は、0 から GetGumpsCount()-1 までのアクティブ サーバー ガンプのインデックスです。これはGumpID/serialではありません。リスト外の負の数値とインデックスは無効です。ウィンドウを開いたり、閉じたり、並べ替えたりすると、インデックスが変更される可能性があります。続行する前に、GetGumpID/GetGumpSerial を確認してください。
- `RadiobuttonID` — Integer は、ガンプの説明の要素の正確な ID です。これは要素のシリアル番号ではありません。欠落している ID はインデックスで置き換えられません。
- `Value` — Integer - 1 有効/選択、0 無効。ゼロ以外の数値 true および checked も認識されます。 0 および 1 をお勧めします。

## 戻り値

Integer (Boolean) — 1、必要な要素が見つかり、その最終値が指定された値と一致する場合。 0 インデックスが無効であるか、ID/要素タイプがない場合、またはフィールドが正確な値を受け入れなかった場合。すでに設定されている値を再設定することも成功します。

論理的な結果です。1 = TRUE、0 = FALSE。VAR result = command(...) で保存した後は IF result = TRUE THEN または IF result = 1 THEN、否定時は IF result = FALSE THEN または IF result = 0 THEN と書けます。TRUE/FALSE に引用符は付けません。一度呼び出して保存してください。再呼び出しは動作を繰り返したり、変更後の状態を読んだりする場合があります。

## 動作

- アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。
- ローカル状態を変更します。フィールドとチェックされたラジオ ボタンが送信され、その後ボタンの応答が送信されます。
- ラジオ ボタンを選択すると、同じグループの隣接するラジオ ボタンの選択が解除されます。通常のチェックボックスは独立しています。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. ExecuteClientApiCompatibility

サーバーガンプのラジオボタンの状態をインデックスによって設定します。

登録フォーム:
```text
UO.NumGumpRadiobutton(GumpIndex:Any, RadiobuttonID:Any, Value:Any) -> Integer
```

アクティブなサーバーガンプで動作します。バックパック、マップ、設定、その他のローカル ウィンドウはこのリストには含まれません。 1 回の呼び出しでゲーム スレッド内のデータを読み取ります。呼び出しが異なれば、リストの異なる状態が表示される場合があります。

テストされたフラグメント C#:
```csharp
case "numgumpradiobutton": return SetIndexedGumpValue(Arg(0), "radio", Arg(1), Text(2));
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `ExecuteClientApiCompatibility`.

#### 2. SetIndexedGumpValue

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ローカル状態を変更します。フィールドとチェックされたラジオ ボタンが送信され、その後ボタンの応答が送信されます。

テストされたフラグメント C#:
```csharp
private InjectionValue SetIndexedGumpValue(int index, string identifier, int id, string value)
            => (bridge is IApiGumpAccess access ? access.SetGumpValueAtIndex(index, identifier, id, value)
                : bridge.TrySetGumpValue(index, identifier, id, value)) != 0 ? InjectionValue.True : InjectionValue.False;
```

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `SetIndexedGumpValue`.

#### 3. TrySetGumpValue

入力値と呼び出しは前のステージから取得されます。具体的なメソッドでは、以下に示すデータのみを読み取り/変更します。

ラジオ ボタンを選択すると、同じグループの隣接するラジオ ボタンの選択が解除されます。通常のチェックボックスは独立しています。

テストされたフラグメント C#:
```csharp
public int TrySetGumpValue(int gumpId, string identifier, int key, string state)
            => Invoke(() => TrySetGumpValueUnsafe(ResolveGumpUnsafe(gumpId), identifier, key, state, true));
```

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `TrySetGumpValue`.

Integer (Boolean) — 1、必要な要素が見つかり、その最終値が指定された値と一致する場合。 0 インデックスが無効であるか、ID/要素タイプがない場合、またはフィールドが正確な値を受け入れなかった場合。すでに設定されている値を再設定することも成功します。


## 使用例

### 値を設定して結果を確認する

```vb
# 値を設定して結果を確認する
#
# サーバーガンプのラジオボタンの状態をインデックスによって設定します。
#
# Integer (Boolean) — 1、必要な要素が見つかり、その最終値が一致する場合
# 与えられた; 0 インデックスが無効であるか、ID/要素タイプがない場合、またはフィールドが
# 正確な値を取りました。すでに設定されている値を再設定することも成功します。

SUB Main()
    # 0 — ウィンドウインデックス。 33 - 正確な RadiobuttonID; 1 - 新しい値。 33 ID を置き換えます。
    # ガンパ。

    VAR ok = UO.NumGumpRadiobutton(0, 33, 1)
    IF ok = 0 THEN
        UO.Print('Control missing or value rejected')
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 0 — ウィンドウインデックス。 33 - 正確な RadiobuttonID; 1 - 新しい値。 33 をガンプの ID に置き換えます。

### クリア値

```vb
# クリア値
#
# サーバーガンプのラジオボタンの状態をインデックスによって設定します。
#
# Integer (Boolean) — 1、必要な要素が見つかり、その最終値が一致する場合
# 与えられた; 0 インデックスが無効であるか、ID/要素タイプがない場合、またはフィールドが
# 正確な値を取りました。すでに設定されている値を再設定することも成功します。

SUB Main()
    # 0 はフィールドをクリアするか、チェックを外します。フィールドの新しい値ではなく、変更が成功したことが返されます。

    VAR ok = UO.NumGumpRadiobutton(0, 33, 0)
    UO.Print(STR(ok))
END SUB
```

**パラメーターと実行の説明:**

- 0 はフィールドをクリアするか、チェックを外します。フィールドの新しい値ではなく、変更が成功したことが返されます。

### 回答する前に記入してください

```vb
# 回答する前に記入してください
#
# サーバーガンプのラジオボタンの状態をインデックスによって設定します。
#
# Integer (Boolean) — 1、必要な要素が見つかり、その最終値が一致する場合
# 与えられた; 0 インデックスが無効であるか、ID/要素タイプがない場合、またはフィールドが
# 正確な値を取りました。すでに設定されている値を再設定することも成功します。

SUB Main()
    # 100 - サーバー確認の例 ButtonID;ウィンドウの ID を置き換える必要があります。 0で
    # SendGumpSelect(0,100) — ウィンドウインデックス。
    # 答えによってガンプが閉じられ、インデックスが変更されることがあります。 sent はローカル送信を意味します。
    # サーバーによって確認された操作の結果。

    IF UO.NumGumpRadiobutton(0, 33, 1) THEN
        VAR sent = UO.SendGumpSelect(0, 100)
        UO.Print(STR(sent))
    END IF
END SUB
```

**パラメーターと実行の説明:**

- 100 - サーバー確認の例 ButtonID;ウィンドウの ID を置き換える必要があります。 0 ～ SendGumpSelect(0,100) - ウィンドウ インデックス。
- 答えによってガンプが閉じられ、インデックスが変更されることがあります。 sent はローカル送信を意味し、サーバーによって操作の結果が確認されていません。

---

[ru](API-UO-NumGumpRadiobutton) · [en](API-UO-NumGumpRadiobutton-en) · [uk](API-UO-NumGumpRadiobutton-uk) · [de](API-UO-NumGumpRadiobutton-de) · [fr](API-UO-NumGumpRadiobutton-fr) · [it](API-UO-NumGumpRadiobutton-it) · [es](API-UO-NumGumpRadiobutton-es) · [zh-tw](API-UO-NumGumpRadiobutton-zh-tw) · [ja](API-UO-NumGumpRadiobutton-ja) · [ko](API-UO-NumGumpRadiobutton-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
