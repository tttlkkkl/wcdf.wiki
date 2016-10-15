* 此处列出一些必要的配置项，只作为参考，在开发环境中使用，生产环境应按照实际需求进行调整。

### php.ini
<pre>
extension=swoole.so
extension=yaf.so
extension=yar.so
extension=redis.so
yaf.use_namespace=1;
yaf.environ=dev;

[SeasLog]
extension = seaslog.so
seaslog.default_basepath = /home/m/log
seaslog.default_logger = default                        ;默认logger目录
seaslog.disting_type = 1                                ;是否以type分文件 1是 0否(默认)
seaslog.disting_by_hour = 1                             ;是否每小时划分一个文件 1是 0否(默认)
seaslog.use_buffer = 1                                  ;是否启用buffer 1是 0否(默认)
seaslog.buffer_size = 100                               ;buffer中缓冲数量 默认0(不使用buffer_size)
seaslog.level = 0                                       ;记录日志级别 默认0(所有日志)
seaslog.trace_error = 1                                 ;自动记录错误 默认1(开启)
seaslog.trace_exception = 1                             ;自动记录异常信息 默认0(关闭)
seaslog.default_datetime_format = "Y:m:d H:i:s"         ;日期格式配置 默认"Y:m:d H:i:s"
seaslog.appender = 1                                    ;日志存储介质 1File 2TCP 3UDP (默认为1)
seaslog.remote_host = 127.0.0.1                         ;接收ip 默认127.0.0.1 (当使用TCP或UDP时必填)
seaslog.remote_port = 514                               ;接收端口 默认514 (当使用TCP或UDP时必填)

[xdebug]
zend_extension="/usr/local/php/xdebug.so"
xdebug.auto_trace = on

xdebug.collect_params = on

xdebug.collect_return = on

xdebug.profiler_enable = on

[xhprof]
extension=xhprof.so;
xhprof.output_dir='/home/m/tool/xhprof-0.9.4/tmp/'
</pre>
### nginx
<pre>
server {
        listen       80;  
        server_name  w.yaf.com;
        root "/home/m/wcdf";
        if (!-e $request_filename) {
                rewrite ^/(.*)  /index.php/$1 break;
        }
        location ~ \.php
        {
                fastcgi_pass 127.0.0.1:9000;
                include fastcgi.conf;
                fastcgi_index index.php;
        }
        access_log  "/home/m/log/www.log";
}
</pre>
### application.ini
见项目配置文件，其中指定的配置项维持默认值也不要直接删除，否则可能引发程序错误问题。