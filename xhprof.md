**根据yaf提供的钩子，集成了xhprof性能监控插件，在配置文件配置以下3项可以打开监控功能，前提您已经安装并配置好了xhprof扩展。注意相关目录的读写权限。

`
;调试模式，false捕获所有异常，输出403,404页面，true 打印异常信息
debug=true
`
`
;xhprof源码路径,根据实现只会捕捉路由开始前到分发结束调用的ｐｈｐ代码
xhprof.dir='/home/m/tool/xhprof-0.9.4/'
`
`
;xhprof静态资源访问域名
xhprof.domain='http://w.x.com'
`