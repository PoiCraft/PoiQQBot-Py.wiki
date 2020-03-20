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
    Player(QQ号)
    ## 方法2
    Player(QQNumber=QQ号)
    ## 方法3
    Player(GamerName=Xbox ID)
    
    ## new Player 之后可以获得对应的QQ号和Xbox ID
    ## 以方法一举例
    Player(QQ号).QQNumber() ### 获得QQ号
    Player(QQ号).GamerName() ### 获得Xbox ID
except Palyer.PlayerNotFoundException:
    ## 无法根据提供的数据找到玩家信息时会导致此异常

# 其它
str(Player) ##可获得 Xbox ID
int(Player) ##可获得 QQ号
```