# カスタムMOB
　コマンドで詳細に変更できるようにしたMOB。コマンドで簡単に呼び出せるようにしたい。今はないけどゆくゆくはスキルとか追加したいな。
### 謝辞
　この仕組みを作成するにあたり、下のデータパック等を参考にさせてもらいました。本当にありがとうございました。
* [TheUnusualSkyBlock](https://github.com/TUSB/TheUnusualSkyBlock)
* [TheSkyBlessing](https://github.com/ProjectTSB/TheSkyBlessing)
* [RPG-Datapack](https://github.com/HamaSSH/RPG-Datapack)

## 構築
使用しているフォルダは`bank`、`entity`です。
### bank
```
bank
└function
  └eneity/enemy
   └*
```
`bank`フォルダにはカスタムMOBsの**情報**を書き込んでいます。`*`以下には湧く場所、種類、IDなどを管理しやすいように分けていく予定です。以下には大雑把な書き方を説明していきます。
##### `*/status.mcfunction`
(以下`mcfunction`を`mcf`と省略)
![](https://cdn.discordapp.com/attachments/973564567986778162/1343874057149485087/code.png?ex=67bedbbf&is=67bd8a3f&hm=fdf1f84e3f407a5dcfd6faa6fab63448cdb49224b760d64a8985b676bff06243&)
上から順番に  
| 設定名 | 型 | 説明 |
|:----:|:----:|:----|
| ID | int | 疑似IDを入力する。０から順番に。|
| Type | string | 今のところ`Enemy`しかない。多分`Friend`とか`Boss`とかが追加される。 |
| Name | TextComponentString | 名前をテキストコンポーネントの形式で入力。 |
| Weapon | Compound(Item) | メインハンドとオフハンドに持つアイテムをデータコンポーネント形式で入力。 |
| Armor | Compound(Item) | 頭～足に装備するアイテムをデータコンポーネント形式で入力。 |
| *.DropRate | float | WeaponとArmorのドロップ率を入力。うまく動作していない。 |
| HP | double | HPの値を入力。❤=2.0 |
| ATK | double | ATK～KnockbackResistanceは未実装 |
| Resist | double | 未実装 |

写真にはないが、`*`マークのある項目は入力必須である。
実行者を実行位置にして初期化処理に移行