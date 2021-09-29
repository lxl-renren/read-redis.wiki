## 全同步
![全同步校验](https://static.yximgs.com/udata/pkg/EE-KSTACK/65afbe820e0505bd6206558d04ea0da0.png)

* 从节点执行 replicaof {masterHost} {masterPort} 命令后，从节点除了做一些前置检查和前置清理工作外，就只是简单的将 {masterHost} 和 {masterPort} 保存在自身内存中，并不会马上与主节点建连。这个保证多个从节点只生成一份RDB
* 从节点定时任务发现配置了主节点并且和主节点未建立连接时，从节点向主节点发送 SYNC 命令；SYNC 命令用来初始化从节点和主节点的复制关系
* 主节点接收到 SYNC 命令后，执行 BGSAVE 命令，在后台生成一份 RDB 文件；并使用一段缓冲区，保存从现在开始所有的写命令
* 主节点发送 RDB 文件流，从节点接收后存入磁盘
* 从节点清空自身缓存并载入完整 RDB 文件，这是一个阻塞的过程，什么命令都不能处理
* 主节点发送缓冲区 buffer 的写命令
> 步骤四完成后，从节点并不会传输命令通知主节点自身已经载入 RDB 文件到内存中；从节点在接收完主节点传输的 RDB 文件后，暂时关闭对主节点的读事件监听，接着载入 RDB 内容到内存中，最后又重新打开对主节点的读事件监听。而主节点，传输完 RDB 文件后，就删除之前绑定的写事件监听，之后再重创建向从节点发送命令的写事件监听
### 可以出现的问题：
* 缓冲区溢出： 配置 client-output-buffer-limit。 如`client-output-buffer-limit replica 256m 64m 60` 表示 超过256m就关闭客户端连接 或 连续60s使用超过64m也关闭客户端
* 从节点接收主节点的rdb流时间太长： 需要根据网络情况和同步数据的大小调整repl-timeout， 默认60s
* 无盘化复制

## 命令传播
异步复制
![异步复制](https://static.yximgs.com/udata/pkg/EE-KSTACK/f8afa285e18ad1c77b55333ebf699a8f.png)
repl-disable-tcp-nodelay：  no-主节点将会组装合并为较小的TCP包，一起发送到从节点，减少带宽消耗；yes-主节点的写命令无论大小，都会及时发送到从节点，这样，会增加带宽消耗
从节点每秒向主节点发送命令 REPLCONF ACK ，上报自己的复制偏移量
在主节点为视角下，可以查看从节点的复制偏移量

## 部分同步
* backlog： 复制积压缓冲区
* runId: 每个 Redis 节点启动后，都会随机分配一个40位的十六进制的运行 ID，用来唯一识别 Redis 节点
* 主节点维护 `master_repl_offset` 表示复制偏移量；每往 backlog 写入 N 个字节，就叠加 N
* 从节点维护`slave_repl_offset `表示从节点的复制偏移量；从节点每接收到主节点传过来 N 个字节，就将自身的复制偏移量 slave_repl_offset 叠加 N；
* 为啥使用偏移量， 而不是backlog的index： 考虑覆盖的情况

![决策使用全同步还是部分同步](https://static.yximgs.com/udata/pkg/EE-KSTACK/b4d6925f552e80f05810b6689048a5ef.png)
![部分同步](https://static.yximgs.com/udata/pkg/EE-KSTACK/d0de7da6d2f8e16705be89c896577e67.png)


## backlog和buffer区别
* backlog: 部分同步的FIFO环形队列。不会溢出。缓存最近的一部分命令，让从节点在丢失命令后有机会发起部分同步。
* buffer： 全同步使用。会溢出。本质是客户端输出缓冲区。用于主节点 RDB 传输过程中缓存那一段时间的写命令
