# Configuration - 配置文件

```yml
url: 'http://127.0.0.1:8086' # InfluxDB 连接地址
username: '' # InfluxDB 连接用户名
password: '' # InfluxDB 连接密码
database: 'NekoGuard' # 数据库名
measurementPrefix: '' # 数据表前缀
retentionPolicy: '' # 数据保留策略

commandSpeedLimit: 500 # 普通玩家使用查询命令的时间间隔, 单位: 毫秒
commandActionHistoryCount: 3 # 回档操作的撤回记录数
recordMonsterKilledWithoutCustomName: false # 记录没有名字的怪物被击杀事件
recordEntitiesNaturalSpawn: 3 # 记录动物自然生成
```
