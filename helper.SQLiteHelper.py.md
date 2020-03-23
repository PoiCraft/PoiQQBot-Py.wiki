数据库辅助

## Player

```Python
from helper.SQLiteHelper import Player
```

### 添加绑定
```Python
try:
    Player(QQ号,XboxID)
except Player.TooManyPlayersException:
    ## 当已存在相同的QQ号时会导致此异常
    print('此QQ号已被绑定')
except Player.TheSameQQException:
    ## 当已存在相同的QQ号时会导致此异常
    print('此QQ号已被绑定')
except Player.TheSameIDException:
    ## 当已存在相同的Xbox ID时会导致此异常
    print('此ID号已被绑定')
```
### 获取信息
```Python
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
    print('找不到此玩家')

```

### TP 计数
```Python
player = Player(QQ号)
player.cleanTpCount() ## 清空计数
player.addTpCount() ## 计数 +1
player.TpCount() ## 获取计数值

# player.addToCount() 有一个可选的参数，用于指定最大计数值。默认为三
# 以下是一个规定最大计数值为5的例子
player.addTpCount(5)
# 若自定义了最大值，每次调用此方法都需提供自定义的最大值

# 当计数值大于最大值时，会导致 ToMuchTpException 异常

try:
    player.addToCount()
except Player.ToMuchTpException:
    print("TP 请求已达丄限")
```

### 其它
```Python
player = Player(QQ号)
str(player) ## 可获得 Xbox ID
int(player) ## 可获得 QQ号
player.remove() ## 从数据库中移除此玩家
```
#### 获得玩家列表:
```Python
Player.list()
## 此方法为静态方法
```
返回值:
```Python
[{'qq':'xxx','id':'xxx'},{'qq':'xxx','id':'xxx'},...]
```