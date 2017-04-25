

## he error code is 2503

运行msi安装包时，出现the error code is 2503或者2502错误提示，其实是由于没有运行的权限导致的。

使用管理员权限打开命令提示符，在路径前加上`msiexec /package`，按回车键执行即可安装:

~~~
msiexec /package "D:\python-2.7.11.msi"
~~~


##