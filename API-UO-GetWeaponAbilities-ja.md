# UO.GetWeaponAbilities

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ja -->

Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。

## 正確な構文

```text
UO.GetWeaponAbilities() -> Any
```

## パラメーター

引数はありません。

## 戻り値

Array プラス Integer ID 現在の武器の能力。ハイフラグ 0x80 は削除されます。ゼロ値は除外されます。 Player がない場合 - 空の配列。

## 動作

- Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。アクティブなモードの事実や名前ではなく、使用可能な ID を返します。
- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

### 内部関数: 呼び出しから結果まで

以下の手順は、このチームの実際のプロジェクト方法とデータ フローを示しています。スクリプト関数は例で定義されています。

#### 1. GetWeaponAbilities

Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。

Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。アクティブなモードの事実や名前ではなく、使用可能な ID を返します。

プロジェクトソース: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; 機能 `GetWeaponAbilities`.

#### 2. GetWeaponAbilities

Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。アクティブなモードの事実や名前ではなく、使用可能な ID を返します。

Array プラス Integer ID 現在の武器の能力。ハイフラグ 0x80 は削除されます。ゼロ値は除外されます。 Player がない場合 - 空の配列。

プロジェクトソース: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; 機能 `GetWeaponAbilities`.

現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。


## 使用例

### 直接電話

```vb
# 直接電話
#
# Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を格納します。
# オリジナルの注文。
#
# Array プラス Integer ID 現在の武器の能力。ハイフラグ 0x80 は削除されます。ゼロ
# 値は除外されます。 Player がない場合 - 空の配列。

Sub Main()
    # Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を格納します。
    # オリジナルの注文。

    # Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。
    Dim abilities = UO.GetWeaponAbilities()
    UO.Print(UO.GetArrayLength(abilities))
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。

### 明示的なオプション

```vb
# 明示的なオプション
#
# Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を格納します。
# オリジナルの注文。
#
# Array プラス Integer ID 現在の武器の能力。ハイフラグ 0x80 は削除されます。ゼロ
# 値は除外されます。 Player がない場合 - 空の配列。

Sub Main()
    # Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を格納します。
    # オリジナルの注文。アクティブなモードの事実や名前ではなく、使用可能な ID を返します。

    # Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。アクティブなモードの事実や名前ではなく、使用可能な ID を返します。
    Dim abilities = UO.GetWeaponAbilities()
    If UO.GetArrayLength(abilities) > 0 Then
        UO.Print(UO.GetAbilityName(abilities[0]))
    End If
End Sub
```

**パラメーターと実行の説明:**

- Bridge は、Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を元の順序で格納します。アクティブなモードの事実や名前ではなく、使用可能な ID を返します。

### 完全なヘルパー機能

```vb
# 完全なヘルパー機能
#
# Bridge は Player.Abilities を読み取り、((byte)value & 0x7F) を適用し、正の ID を格納します。
# オリジナルの注文。
#
# Array プラス Integer ID 現在の武器の能力。ハイフラグ 0x80 は削除されます。ゼロ
# 値は除外されます。 Player がない場合 - 空の配列。

Sub Main()
    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。別々の
    # 測定値ではさまざまな状態がわかります。

    # 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。
    Dim before = UO.GetWeaponAbilities()
    UO.Wait(500)
    Dim after = UO.GetWeaponAbilities()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**パラメーターと実行の説明:**

- 現在のローカル状態を読み取ります。パッケージ、target、自動アップデートはありません。個々の読み取りでは異なる状態が表示される場合があります。

---

[ru](API-UO-GetWeaponAbilities) · [en](API-UO-GetWeaponAbilities-en) · [uk](API-UO-GetWeaponAbilities-uk) · [de](API-UO-GetWeaponAbilities-de) · [fr](API-UO-GetWeaponAbilities-fr) · [it](API-UO-GetWeaponAbilities-it) · [es](API-UO-GetWeaponAbilities-es) · [zh-tw](API-UO-GetWeaponAbilities-zh-tw) · [ja](API-UO-GetWeaponAbilities-ja) · [ko](API-UO-GetWeaponAbilities-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
