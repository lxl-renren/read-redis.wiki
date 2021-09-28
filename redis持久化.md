## 两种持久化方式
* RDB: 快照， 通过， 默认打开
* AOF（append-of-file）：追加日志形式， 默认关闭

## RDB：
### 配置示例
> * save 60 1000 #每个60秒内至少有1000次键改动才产生快照
> * save 3600 1  #1小时至少有一次改动就产生快照
### 工作流程
1. fork一个子进程
2. 子进程开始将数据集写入一个临时RDB文件。
3. 当子进程完成了新RDB文件，替换掉旧文件。
### copy-on-wrtite
* 通过 fork 创建的子进程能够获得和父进程完全相同的内存空间，父进程对内存的修改对于子进程是不可见的，两者不会相互影响；
* 通过 fork 创建子进程时不会立刻触发大量内存的拷贝，内存在被修改时会以页为单位进行拷贝，这也就避免了大量拷贝内存而带来的性能问题；

## AOF
### 配置
> * appendonly yes #打开aof
> * #appendfsync always  #每次写入都进行fsync
> * appendfsync everysec。 #每秒进行一次fsync
> * #appendfsync no。 #不显式的调用fsync, 由操作系统决定何时写入磁盘
### fsync与flush的区别
https://stackoverflow.com/questions/2340610/difference-between-fflush-and-fsync
file buffer -> flush -> os buffer -> fsync -> disk
### 日志重写
  写操作不断执行的时候AOF文件会越来越大。例如，如果你增加一个计数器100次，你的数据集里只会有一个键存储这最终值，但是却有100条记录在AOF中。其中99条记录在重建当前状态时是不需要的。当日志很大时，可以进行日志重写。使用的是Redis 2.2的AOF，你需要不时的运行BGREWRITEAOF命令。Redis 2.4可以自动触发日志重写。
* Redis调用fork()。
* 子进程开始向一个临时文件中写AOF(以内存为基础构建，不是旧的AOF文件)。
* 父进程在一个内存缓冲区中积累新的变更(同时将新的变更写入旧的AOF文件，所以即使重写失败我们也安全)。
* 当子进程完成重写文件，父进程收到一个信号，追加内存缓冲区到子进程创建的文件末尾。
* 重命名旧文件为新的，然后开始追加新数据到新文件。



