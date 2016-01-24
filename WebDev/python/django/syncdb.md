### Django使用syncdb创建默认数据库

可以通过下面的命令直接在Django中生成数据库

```
python managy.py syncdb
```

如果安装了south可能出现部分表无法建立的情况，解决如下

```
近日因帮重新删除数据库，使用syncdb进行重新初始化，结果发现有不少表无法建立。

几经排查发现是south导致的问题。

south是针对django自带的syncdb同步models和数据库的缺陷开发的数据迁移工具，South能够检测对models的更改并同步到数据库，可以作为syncdb的替代。

现有不少人都将之做为标配使用。

使用south后，会在app下载建立一个migrations文件夹，由于从其他地方复制过来或遗留的一些app里面含有该文件夹

从而导致syncdb不建立表，将这个文件夹删除即可。
```
