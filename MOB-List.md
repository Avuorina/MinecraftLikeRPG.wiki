# MOB List

登録済みMOBの一覧です。`bank/mob/` 以下に配置されています。

## 📋 登録済みMOB

| ID | 名前 | ディレクトリ |
|---|---|---|
| `001` | Goblin | `bank/mob/001.goblin/` |
| `002` | Skeleton Warrior | `bank/mob/002.skeleton_warrior/` |
| `003` | Dark Knight | `bank/mob/003.dark_knight/` |
| `004` | Test Man | `bank/mob/004.test_man/` |
| `005` | Test Woman | `bank/mob/005.test_woman/` |
| `006` | Test Master | `bank/mob/006.test_master/` |
| `007` | Test Summoner | `bank/mob/007.test_summoner/` |

---

## 🧟 MOBファイル構造

各MOBは以下の2ファイルで構成されています。

```
bank/mob/001.goblin/
├── register.mcfunction   # データ定義（storage bank:mob への書き込み）
└── summon/
    └── .mcfunction       # 実際のsummonコマンド
```

### register.mcfunction の構造

```mcfunction
# Base情報
data modify storage bank:mob Base.Entity set value "zombie"
data modify storage bank:mob Base.Tags set value ["BankMob"]
data modify storage bank:mob Base.CustomName set value "Goblin"

# 装備
data modify storage bank:mob Costume.Mainhand set value {}
data modify storage bank:mob Costume.Head set value {}
# ...

# ステータス
data modify storage bank:mob Status.Level set value 1
data modify storage bank:mob Status.HPMax set value 20
data modify storage bank:mob Status.ATK set value 10
data modify storage bank:mob Status.DEF set value 5
data modify storage bank:mob Status.SPD set value 10
data modify storage bank:mob Status.GOLD set value 5

# タイプ
data modify storage bank:mob Type set value "ENEMY"

# AI
data modify storage bank:mob AI.MovementSpeed set value 0.3d
data modify storage bank:mob AI.FollowRange set value 32d
data modify storage bank:mob AI.KBResistance set value 0.0d
```

---

## 🔗 Alias構造

数字ID → 実際のMOBファイルへの橋渡し。

```
bank/mob/alias/
├── 001/
│   ├── register.mcfunction  → bank:mob/001.goblin/register
│   └── summon.mcfunction    → bank:mob/001.goblin/summon/
├── 002/
│   └── ...
```

---

## 🚀 MOBの召喚方法

### デバッグ召喚（ゲーム内）
```
/function debug:summon/001.goblin
/function debug:summon/002.skeleton_warrior
/function debug:summon/003.dark_knight
```

### スキルシステム経由
```mcfunction
data modify storage skill: data set value {
    Skill: "Summon",
    MobID: "001.goblin",
    Count: 3,
    Offset: [0.0, 0.0, 2.0],
    Spread: 1.0
}
function skill:execute
```

---

## 🔧 新規MOBの追加方法

### 1. 自動生成ツールを使う（推奨）
```powershell
cd datapacks/MOBgenerator
python generate_mobs.py
```
Google Spreadsheet (CSV) からデータを読み込み、4種のファイルを自動生成します。

### 2. 手動で作成する

1. `bank/mob/008.new_mob/register.mcfunction` を作成
2. `bank/mob/008.new_mob/summon/.mcfunction` を作成
3. `bank/mob/alias/008/register.mcfunction` を作成（`function bank:mob/008.new_mob/register` を呼ぶだけ）
4. `bank/mob/alias/008/summon.mcfunction` を作成（`function bank:mob/008.new_mob/summon/` を呼ぶだけ）
5. `debug/summon/008.new_mob.mcfunction` を作成（オプション）
