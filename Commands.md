`※ /exp は全て /nexp で代替可能`  

***

■ プレイヤーがデフォルトで使用可能なコマンド  
* [/exp buy { < exp > or < level >L }](#exp.buy)
* [/exp sell { < exp > or < level >L }](#exp.sell)
* [/exp info](#exp.info)
* [/exp help](#exp.help)
* [/exp](#exp)

■ 管理者がデフォルトで使用可能なゲーム内コマンド
* [/exp info [player]...](#exp.info.player)
* [/exp add { < exp > or < level >L }](#exp.add)
* [/exp add { < exp > or < level >L }  [player]...](#exp.add.player)
* [/exp reset](#exp.reset)
* [/exp reset [player]...](#exp.reset.player)
* [/exp reload](#exp.reload)
* [/exp config](#exp.config)
* [/exp config reload](#exp.config.reload)

***

### <a name="exp.buy">/exp buy { < exp > or < level >L }
経験値またはレベル分の経験値を購入するコマンド  
  
【例】 /exp buy 300　⇒　経験値を 300 購入します  
【例】 /exp buy 10L　⇒　10 レベル分の経験値を購入します  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を購入する場合は  
**25** レベルから **10** レベルを足した **35** レベルになるまでに必要な経験値を購入することになります。  
  
`Permission : nepian.exp.buy`  
`Default : true`  
`Parent : nepian.exp.public`  

***

### <a name="exp.sell">/exp sell { < exp > or < level >L }
経験値またはレベル分の経験値を売却するコマンド  
  
【例】 /exp sell 200　⇒　経験値を 200 売却します  
【例】 /exp sell 10L　⇒　10 レベル分の経験値を売却します  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を売却する場合は  
**25** レベルから **10** レベルを引いた **15** レベルまでの経験値を売却することになります。  
  
`Permission : nepian.exp.sell`  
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
プレイヤーが使用可能なコマンドとその説明を一覧で表示します  
プレイヤーが権限を持っていないコマンドは表示されません  
  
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

### <a name="exp.info.player">/exp info [player]...
指定したプレイヤーの現在の経験値、レベル、次のレベルまでに必要な経験値を表示するコマンド  
プレイヤーは複数選択可能です。  
  
`Permission : nepian.exp.info.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.add">/exp add { < exp > or < level >L }
経験値またはレベル分の経験値を追加するコマンド  
追加する経験値にマイナスの値を使って経験値を減らすことも可能です  
ただし経験値が 0 より下回ることはありません  
  
【例】 /exp add 200　⇒　経験値を 200 追加します  
【例】 /exp add 10L　⇒　10 レベル分の経験値を追加します  
  
プレイヤーの現在のレベルが **25** のとき、**10L** 分の経験値を追加する場合は  
**25** レベルから **10** レベルを足した **35** レベルになるまでに必要な経験値を追加することになります。  
  
`Permission : nepian.exp.add`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.add.player">/exp add { < exp > or < level >L } [player]...
指定したプレイヤーに経験値を追加するコマンド  
プレイヤーは複数選択可能です。  
  
【例】 /exp add 200 Nepian Notch　⇒　Nepian と Notch に経験値を 200 追加します  
【例】 /exp add 10L Nepian　⇒　Nepian に 10 レベル分の経験値を追加します  
  
`Permission : nepian.exp.add.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.reset">/exp reset
経験値をリセットするコマンド  
  
`Permission : nepian.exp.reset`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.reset.player">/exp reset [player]...
指定したプレイヤーの経験値をリセットするコマンド  
プレイヤーは複数選択可能です。  
  
`Permission : nepian.exp.reset.player`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.reload">/exp reload
プラグインをリロードするコマンドするコマンド  
  
`Permission : nepian.exp.reload`  
`Default : op`  
`Parent : nepian.exp.op`  

***

### <a name="exp.config">/exp config
プラグインのコンフィグデータを一覧表示するコマンド  
  
`Permission : nepian.exp.config`  
`Default : op`  
`Parent : nepian.exp.config.*`  

***

### <a name="exp.config.reload">/exp config reload
プラグインのコンフィグファイルをリロードするコマンド  
  
`Permission : nepian.exp.config.reload`  
`Default : op`  
`Parent : nepian.exp.config.*`  