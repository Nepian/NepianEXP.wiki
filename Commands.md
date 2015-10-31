`※ /exp は全て /nexp で代替可能`  
`※ < > は 必須 の値`  
`※ [ ] は 任意 の値`  
`※ ( ) は 任意 の固定値`  

***

■ プレイヤーがデフォルトで使用可能なコマンド  
* [/exp buy { < exp > or < level >L }](#exp.buy)
* [/exp sell { < exp > or < level >L }](#exp.sell)
* [/exp send { < exp > or < level >L } < player >](#exp.send)
* [/exp info](#exp.info)
* [/exp help](#exp.help)
* [/exp](#exp)

■ 管理者がデフォルトで使用可能なゲーム内コマンド  
* [/exp info < player > [player]...](#exp.info.player)
* [/exp add { < exp > or < level >L }](#exp.add)
* [/exp add { < exp > or < level >L } < player > [player]...](#exp.add.player)
* [/exp set { < exp > or < level >L }](#exp.set)
* [/exp set { < exp > or < level >L } < player > [player]...](#exp.set.player)
* [/exp reset](#exp.reset)
* [/exp reset < player > [player]...](#exp.reset.player)
* [/exp reload](#exp.reload)
* [/exp config](#exp.config)
* [/exp config reload](#exp.config.reload)
* [/exp config set < key > < value >](#exp.config.set)

***

### <a name="exp.buy">/exp buy { < exp > or < level >L }
経験値またはレベル分の経験値を購入するコマンド  
  
【例】 /exp buy 300 ⇒ 経験値を 300 購入します  
【例】 /exp buy 10L ⇒ 10 レベル分の経験値を購入します  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を購入する場合は、  
**25** から **10** を足した **35** レベルになるまでに必要な経験値を購入します。  
  
`Permission : nepian.exp.buy`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp.sell">/exp sell { < exp > or < level >L }
経験値またはレベル分の経験値を売却するコマンド  
  
【例】 /exp sell 200　⇒　経験値を 200 売却します  
【例】 /exp sell 10L　⇒　10 レベル分の経験値を売却します  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を売却する場合は、  
**25** から **10** を引いた **15** レベルまでの経験値を売却します。  
  
`Permission : nepian.exp.sell`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp.send">/exp send { < exp > or < level >L } <player>
経験値またはレベル分の経験値を指定したプレイヤーに送るコマンド  
  
【例】 /exp send 200 Nepian　⇒　経験値を Nepian に 200 送ります  
【例】 /exp send 10L Notch　⇒　経験値を Notch に 10 レベル分送ります  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を送る場合は、  
**25** から **10** を引いた **15** レベルまでの経験値を送ります。  
  
`Permission : nepian.exp.send`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp.info">/exp info
現在の経験値、レベル、次のレベルまでに必要な経験値を表示するコマンド  
  
`Permission : nepian.exp.info`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp.help">/exp help
プレイヤーが使用可能なコマンドとその説明を一覧で表示するコマンド  

プレイヤーが権限を持っていないコマンドは表示されません。  
  
`Permission : nepian.exp.help`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp">/exp
プラグインのバージョンを確認するコマンド  

exp 以降のコマンドが間違っている場合もこのコマンドが実行されます  
  
`Permission : nepian.exp`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp.info.player">/exp info < player > [player]...
指定したプレイヤーの現在の経験値、レベル、次のレベルまでに必要な経験値を表示するコマンド  

プレイヤーは複数選択可能です。  
  
【例】 /exp info Nepian ⇒ Nepian の経験値情報を表示する  
【例】 /exp info Nepian Notch ⇒ Nepian と Notch の経験値情報を表示する  
  
`Permission : nepian.exp.info.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.add">/exp add { < exp > or < level >L }
経験値またはレベル分の経験値を追加するコマンド  

追加する経験値にマイナスの値を使って経験値を減らすことも可能です。  
ただし経験値が 0 より下回ることはありません。  
  
【例】 /exp add 200　⇒　経験値を 200 追加します  
【例】 /exp add 10L　⇒　10 レベル分の経験値を追加します  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を追加する場合は、  
**25** から **10** を足した **35** レベルになるまでに必要な経験値を追加します。  
  
`Permission : nepian.exp.add`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.add.player">/exp add { < exp > or < level >L } < player > [player]...
指定したプレイヤーに経験値を追加するコマンド  

プレイヤーは複数選択可能です。  
  
【例】 /exp add 200 Nepian Notch　⇒　Nepian と Notch に経験値を 200 追加します  
【例】 /exp add 10L Nepian　⇒　Nepian に 10 レベル分の経験値を追加します  
  
`Permission : nepian.exp.add.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.set">/exp set { < exp > or < level >L }
経験値を設定するコマンド  

コマンド使用前の経験値はリセットされ新しく経験値が設定されます。  
  
【例】 /exp set 200　⇒　経験値を 200 に設定します  
【例】 /exp set 10L　⇒　レベルを 10 に設定します  
  
`Permission : nepian.exp.set`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.set.player">/exp set { < exp > or < level >L } < player > [player]...
指定したプレイヤーの経験値を設定するコマンド  
  
指定プレイヤーは複数選択可能です。  
  
【例】 /exp set 200 Nepian ⇒ Nepian の経験値を 200 に設定する  
【例】 /exp set 10L Nepian Notch ⇒ Nepian と Notch のレベルを 10 に設定する  

`Permission : nepian.exp.set.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.reset">/exp reset
経験値をリセットするコマンド  
  
`Permission : nepian.exp.reset`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.reset.player">/exp reset < player > [player]...
指定したプレイヤーの経験値をリセットするコマンド  
  
指定したプレイヤーの経験値が０になります。  
指定プレイヤーは複数選択可能です。  
  
【例】 /exp reset Nepian ⇒ Nepian の経験値をリセットする  
【例】 /exp reset Nepian Notch ⇒ Nepian と Notch の経験値をリセットする  
  
`Permission : nepian.exp.reset.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.reload">/exp reload
プラグインを再読み込みさせるコマンド  
  
`Permission : nepian.exp.reload`  
`Default : op`  
`Parent : nepian.exp.op`  
  
***

### <a name="exp.config">/exp config
プラグインの config.yml のデータを一覧表示するコマンド  
  
`Permission : nepian.exp.config`  
`Default : op`  
`Parent : nepian.exp.config.*`  

***

### <a name="exp.config.reload">/exp config reload
プラグインの config.yml を再読み込みさせるコマンド  
  
`Permission : nepian.exp.config.reload`  
`Default : op`  
`Parent : nepian.exp.config.*`  

***

### <a name="exp.config.set">/exp config set < key > < value >
プラグインの config.yml のデータを書き換えるコマンド  
  
データの書き換え後はリロードコマンドで config.yml をリロードすることで反映されます。  
  
【例】 /exp config set exp-buy-rate 2.0 ⇒ 経験値 1 に対する購入額を 2 に設定する  
【例】 /exp config set exp-sell-rate 0.5 ⇒ 経験値 1 に対する購入額を 0.5 に設定する  
  
`Permission : nepian.exp.config.set`  
`Default : op`  
`Parent : nepian.exp.config.*`  