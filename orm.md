###OERM
经过甄选系统最终集成ThinkPHP5.0，同时集成了相关的cache，cookie，session，page等ORM依赖库。在此感谢ThinkPHP团队。
选用ThinkPHP5.0的ORM的理由：
1. 简单，易懂，轻量，稳定。
2. 国内使用广泛,使用者多，可能不用额外的学习成本。
3. [文档](http://www.kancloud.cn/manual/thinkphp5/118060)详细、齐全。
4. 避免重复造轮子，吃力不讨好。

####要注意的地方
已在公共函数库db()方法，可以方便的实例化一个连接对象。
逻辑简单的可以直接用Think的Model（为了符合yaf加载规则已将Model重命名为Dao，定义的模型继承\think\Dao即可）类进行数据库操作和验证，复杂的逻辑建议自己控制。

一些数据缓存等特性还没有经过测试，后续调整补充。

###数据库连接池
待补充