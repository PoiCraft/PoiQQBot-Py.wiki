## Player

```Python
from SQLiteHelper import Player

# 添加绑定
try:
    Player(QQ号:str:XboxID:str)
except Player.TooManyPlayersException:
    ## 当已存在相同的QQ号时会导致此异常

# 获取信息
try:
    ## 方法1
    player = Player(QQ号)
    ## 方法2
    player = Player(QQNumber=QQ号)
    ## 方法3
    player = Player(GamerName=Xbox ID)
    
    ## 构建 Player 之后可以获得对应的QQ号和Xbox ID
    player.QQNumber() ### 获得QQ号
    player.GamerName() ### 获得Xbox ID
except Palyer.PlayerNotFoundException:
    ## 无法根据提供的数据找到玩家信息时会导致此异常

# 其它
player = Player(QQ号)
str(player) ## 可获得 Xbox ID
int(player) ## 可获得 QQ号

Player.list() ## 获得所有玩家(返回 list )
## 此方法为静态方法
```