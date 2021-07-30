Welcome to the read-redis wiki!
基础介绍
在实际工作中，一旦用到 Redis 缓存，一般都离不开主从复制，我们需要主从复制是因为：

读写分离；单台服务器能支撑的 QPS 是有上限的；我们部署一台主服务器、多台从服务器，让主服务器处理写请求，从服务器通过复制功能同步主服务器的数据，只处理读请求，以此提升 Redis 的服务能力。
数据容灾；任何服务器都有宕机的可能，我们可以通过主从复制功能提升 Redis 服务能力的可靠性；由于从服务器与主服务器数据保持同步，一旦主服务器出现宕机，可以立即将请求切换到从服务器，从而避免Redis服务中。
离线计算；日常运维中，不得已需要执行的比较耗时的命令如 keys、sort、hkeys 等可在隔离的从节点执行。（让一个节点同步主节点数据，但不承担生产环境的读操作，只承担离线读操作）



主从复制拓扑结构
最简单的主从复制拓扑结构是一主一从，从节点实时同步主节点的数据，当主节点出现宕机的时候，从节点能通过集群内或哨兵故障转移机制在短时间内替代原主节点为新主节点，一主一从的拓扑结构如下：
file


当实际生产环境是读多写少的场景时，我们往往可通过部署一主多从的拓扑结构，让主节点只承担写操作，多个从节点共同分担读操作，最大限度发挥 Redis 的读写能力。但这种拓扑结构存在缺点，如加重主节点的内存、网络和 CPU 的消耗、在运维不当情况下容易产生「复制风暴」等；一主多从的拓扑结构如下：
file


为了减轻承担写操作的主节点的消耗，我们可以通过部署树状主从的拓扑结构解决，树状主从拓扑结构如下；D 和 E 节点通过复制 B 节点，间接复制了根主节点的数据，既达到了数据同步的目的，也减轻了根主节点的消耗
file




建立复制请求
主从节点通过 slave of 命令建立复制；从节点可以：

配置文件中加入slaveof <masterid> <masterport>
redis-server 启动加入 --slaveof <masterid> <masterport>
启动后向主服务器发送 slaveof 命令
slaveof 不仅可以用来建立复制，还可以用来断开复制或切换复制的主节点，如：

slaveof no one
slaveof <newMasterHost> <newMasterPort>
从某个版本起，Redis 去掉所有 slave 单词，改用 replica ；后文提到的 replicaof，等价于 slaveof。




复制的安全性
对于数据比较重要的主节点，从节点复制时，需要考虑安全性，安全性相关配置如下：

主节点配置 requirepass，则从节点在向主节点发起同步请求前，需要进行密码验证
requirepass foobared
从节点配置 masterauth，表示从节点在发起同步请求前，会携带此配置值向主节点进行密码验证
masterauth <master-password>
在复制过程中，有一个“身份验证”的环节，身份验证流程图如下：
file

由流程图可以看出，主节点不设置 requerepass，但从节点设置了masterauth，也会终止复制；通俗地讲，我（主节点）知道我不需要密码，但你（从节点）还发送密码给我，我也不会让你复制。

下面给出当发生NOAUTH的时候，从节点打印出的日志，如下：

32157:S 13 Mar 12:25:03.887 * (Non critical) Master does not understand REPLCONF listening-port: -NOAUTH Authentication required.
32157:S 13 Mar 12:25:03.890 * (Non critical) Master does not understand REPLCONF capa: -NOAUTH Authentication required.



Redis 主从复制源码入口
Redis 主从复制相关代码入口：

replication.c 文件下的 replicaofCommand(client *c) 函数是 replicaof 命令执行入口
replication.c 文件下的 replicationCron(void) 函数是定时任务调用入口



主从复制之全同步
“同步”是“主从复制”中的最重要的一环，“同步”可分为全同步和部分同步，关于发起同步的命令有二，分别是 SYNC 和 PSYNC；在 Redis2.8 使用的是 SYNC ，SYNC 无论在什么情况下只会发起“全同步”；“全同步”太“重”，Redis2.9 后解决了这个问题，引入“PSYNC”，发起 PSYNC 同步请求时，主从节点会通过机制确认双方是进行“全同步”还是“部分同步”；需要注意的是，PSYNC 解决了 SYNC 的缺陷，但也没有十分完美，故 Redis4.0 推出 PSYNC2。本节先介绍“SYNC 同步”的细节。


同步
当一个从节点执行 replicaof 主节点时，从节点通过向主节点发送 SYNC 命令来完成同步。整个同步过程如下图所示：
file

以下是对每个步骤的简单介绍：

从节点向主节点发送 SYNC 命令；SYNC 命令用来初始化从节点和主节点的复制关系
主节点接收到 SYNC 命令后，执行 BGSAVE 命令，在后台生成一份 RDB 文件；并使用一段缓冲区，保存从现在开始所有的写命令
主节点发送 RDB 文件流，从节点接收后存入磁盘
从节点清空自身缓存并载入完整 RDB 文件
主节点发送缓冲区 buffer 的写命令
步骤四完成后，从节点并不会传输命令通知主节点自身已经载入 RDB 文件到内存中；从节点在接收完主节点传输的 RDB 文件后，暂时关闭对主节点的读事件监听，接着载入 RDB 内容到内存中，最后又重新打开对主节点的读事件监听。而主节点，传输完 RDB 文件后，就删除之前绑定的写事件监听，之后再重创建向从节点发送命令的写事件监听


为什么需要 buffer？

因为在主节点发送 RDB 文件给从节点过程中，客户端发来的命令不会持久化到 RDB 文件中，并且这段时间主节点也不能将这些命令传播给从节点；所以使用 buffer 将写命令暂时保存起来，等到从节点完整载入发送的 RDB 文件后，再将 buffer 里面的命令发送给从节点，实现主从数据的最终一致。


如果 RDB 文件过大会怎么样？

如果文件过大，会在传输文件这一步相当耗时；如果从节点接收主节点的 RDB 文件时长超过所配置的 repl-timeout 值，从节点将删除并清理临时文件，全量复制失败。所以在复制前，可根据主节点的数据量和网络情况，估算时间，合理配置。repl-timeout 默认是 60s。

从节点视角日志：
file

图中两个时间差即为 RDB 文件传输的时间差。


Buffer 缓冲区是什么？缓存区过载会怎么样？

在主从关系中，主节点和从节点互为主客关系，即：在从节点视角下，主节点是从节点的 client；在主节点视角下，从节点是主节点的 client；只不过，从节点相对于主节点来说，是 replica 类型的 client；主节点相对于从节点来说，是 normal 类型的 client。我们知道，Redis 节点对每个连上自己的 client 都会在内部创建一个客户端输出缓冲区，而这里的 buffer 正是主节点为从节点创建的所谓的客户端输出缓冲区。

那为什么用这个缓冲区缓存 RDB 传输过程中的写命令呢？
因为这些命令即将要输出给从节点，所以缓存在这个地方。

当从节点接收完成并完整载入 RDB 文件后，主节点开始发送缓冲区的写命令；如果主节点从执行 BGSAVE 那一刻起到从节点完整载入 RDB 文件的时间过长，加之这段时间处于写命令高峰期，必将会使主节点的缓冲区溢出，造成主从断开连接。可通过 client-output-buffer-limit <class> <hard limit> <soft limit> <soft-second> 合理配置。配置如下所示：

client-output-buffer-limit replica 256m 64m 60

- <class>：客户端输出缓冲区类型，分三种：
1. normal：普通客户端
2. replica：replica 客户端；
3. pusub：发布订阅客户端
- <hard limit>：如果缓冲区长度大于这个值，服务器会立即关闭与客户端的连接
- <soft limit> 和 <soft-second>：如果缓冲区连续 <soft-second> 使用超过 <soft limit>，服务器也会关闭与客户端的连接

「客户端输出缓冲区」不存在于「客户端」，存在于服务器（Redis 节点），当一个客户端连接到 Redis 后，Redis 服务器会为这个连接的客户端创建一个「客户端对象」，并且为这个对象分配输出缓冲区，用于保存需要输出给客户端的数据。

思考题：在短时间内，多个从节点向主节点发起全同步，主节点是为这些从节点生成多份 RDB 文件，还是只生成一份？如果只生成一份RDB，那主节点是怎么处理的？


命令传播
同步完成后，主从节点达到一致状态；此后每当主节点执行客户端发送的写命令时，都会对从节点进行命令传播，使之保持最终一致。

命令传播过程，存在传输延迟，传输延迟成为主从复制需要考虑的问题，redis 提供了 repl-disable-tcp-nodelay 参数控制是否关闭 TCP_DELAY，默认no，即开启 tcp-nodelay。

- yes：主节点将会组装合并为较小的TCP包，一起发送到从节点，减少带宽消耗
- no：主节点的写命令无论大小，都会及时发送到从节点，这样，会增加带宽消耗




Sync 全同步的缺陷
全同步致命缺陷在于，无论是全新的从节点首次同步主节点，还是从节点在“命令传播”过程中发生网络中断后重新连接，都会重新来一遍全量复制。如下图所示，主从节点断开连接后，重连后发生全同步。
file

全同步是一个极耗资源的过程：

主节点执行 Bgsave 命令生成 RDB 文件：需要 Fork 子进程进行，是一个 CPU 密集型操作，耗 CPU
父子进程使用 copy-on-write 技术，如果在生成 RDB 过程中，父进程内存修改，父进程需要复制一份被修改处所在的内存页的副本，耗内存
子进程持久化RDB文件到磁盘，耗 IO
主节点发送RDB文件：耗网络带宽和流量，如果 RDB 文件很大，情况会更明显
从节点加载 RDB 文件：是一个阻塞的过程，什么命令都不能处理


主从复制之所部分同步
当主从断开再发起复制请求时，没必要再从头复制一遍，可以考虑引入一种机制，从节点在重连后发送某些参数，告诉主节点从节点自己目前复制到哪个位置，主节点收到这些参数后，判定从节点缺失的这部分内容是否仍存在于主节点的特定的内存里；如果存在，则将缺失的部分同步给从节点，这就是“部分同步”，否则，只能发起进行“全同步”。


三要素
Redis 能够支持部分同步，离不开以下三要素：

复制积压缓冲区
复制偏移量
主节点 runId
这三要素是“部分”同步的产物，理解这三要素才能理解“部分同步”的原理。


复制积压缓冲区
复制积压缓冲区（backlog）就是上文提到的「特定的内存」。主节点维护着这样一个缓冲区，该缓冲区是一个“FIFO”的固定大小的环形队列（默认 1M）；当主节点接收了客户端命令后，以字节为单位往 backlog 写入数据。backlog 不是上文提到的 buffer。他们的区别是：

backlog	buffer
数据结构	数组	数组
结构特点	FIFO 环形	/
用途	部分同步设计的产物，缓存最近的一部分命令，让从节点在丢失命令后有机会发起部分同步	主节点 RDB 传输过程中缓存那一段时间的写命令
不断写入是否会溢出	不会溢出；因为会循环覆盖	会溢出；本质是客户端输出缓冲区

主节点视角下，查看 backlog 的容量和数据长度：

127.0.0.1:6379> info replication
# Replication
role:master
connected_slaves:1
slave0:ip=127.0.0.1,port=6380,state=online,offset=70525,lag=0
master_repl_offset:70525
repl_backlog_active:1    // 1：表示 backlog 存在
repl_backlog_size:1048576  // 表示 backlog 的容量
repl_backlog_first_byte_offset:2
repl_backlog_histlen:70524   // 表示 backlog 的实际长度

Backlog 如下图所示，标红的下标表示能被还原的数据，它的范围是下标 [2, 6]；由图可知，repl_backlog_size 为 8，repl_backlog_histlen 为 5；图中之所以不从下标 0 开始标红，是想告诉你能被还原的第一个字节不一定在下标 0。

file




复制偏移量
参与复制的主从节点都会维护自身复制偏移量。
主节点接收到客户端的写命令后，会往 backlog 写入数据并更新 backlog 的实际长度 repl_backlog_histlen，同时叠加复制偏移量 master_repl_offset。需要注意的是：

repl_backlog_histlen：由于数据会被循环覆盖，实际的数据长度不会超过数组容量
master_repl_offset：全局复制偏移量，它是一个累计值；初始值为 0，每往 backlog 写入 N 个字节，就叠加 N

从节点每接收到主节点传过来 N 个字节，就将自身的复制偏移量 slave_repl_offset 叠加 N；slave_repl_offset 也是全局递增的值。


从节点视角下，查看 backlog 的容量和数据长度：

127.0.0.1:6380> info replication
# Replication
role:slave
master_host:127.0.0.1
master_port:6379
master_link_status:up
master_last_io_seconds_ago:6
master_sync_in_progress:0
slave_repl_offset:108  // 从节点复制偏移量

我们知道 backlog 是数组，既然是数组就会有下标，那为什么不用下标表示复制偏移量？却让双方额外维护全局累计值标志复制偏移量？
因为如果用下标表示偏移量，那么它只会在 [0, 7] （以上图为例）之间滚动，如果主从断连了比较长的时间，主节点 backlog 由于不断写入且循环覆盖，当从节点再连接上时，可能落后主节点 N 个 backlog 了；比如从节点的复制偏移量停留在 3，但主节点已经循环覆盖好几圈了，假设此时 backlog 的首字节下标为 3，此时主节点还能将 [4, 5, 6, 7, 0, 1, 2] 的数据传递给从节点吗？显然不行。


Redis 内部会维护一个变量指向 backlog 中可被还原的第一个字节的下标；但不一定是 0




主节点 runId
每个 Redis 节点启动后，都会随机分配一个40位的十六进制的运行 ID，用来唯一识别 Redis 节点，如下：

127.0.0.1:6379> info server
# Server
redis_version:3.2.5
redis_git_sha1:00000000
redis_git_dirty:0
redis_build_id:86c5c57df3c4550d
redis_mode:standalone
os:Darwin 19.6.0 x86_64
arch_bits:64
multiplexing_api:kqueue
gcc_version:4.2.1
process_id:1858
run_id:29d2398c406b81892a223e94d1c4ca73808a609c  // Redis 节点的 runId，它是一个唯一标志
tcp_port:6379

以上介绍了复制积压缓冲区、复制偏移量和 runId，接下来介绍如何利用这三要素运转 Redis “部分同步”。




PSYNC
在新版 Redis 中，PSYNC 替代 SYNC 初始化从节点到主节点的复制关系。当首次同步进行时，发送的命令为：PSYNC ? -1；当非首次同步时，发送的命令为 PSYNC <masterRunId> <offset>


从节点发起的两种请求命令
PSYNC ? -1：当从节点内存中未存有主节点的 RunId，则发送此命令进行"全同步"
PSYNC <masterRunId> <offset>：如果从节点曾经复制过主节点，则发送此命令作为新的一次复制请求

主节点响应的两种回复格式
主节点在接收到从节点的 PYNC 命令后，会给从节点相应的回复，告知从节点，此次复制是全同步还是部分同步。主节点回复格式如下：
1、+FULLRESYNC {runid} {offset}
表示本次复制只能发起“全同步”

runId：主节点的 runId，从节点接收后保存，以便下次发起复制请求时使用
offset：master 节点的 master_repl_offset 值，表示主节点的当前复制偏移量；主节点之后会将偏移量为 [repl_backlog_first_byte_offset, master_repl_offset] 的缓冲区命令发送给从节点。
repl_backlog_first_byte_offset 通过 master_repl_offset 减去 repl_backlog_histlen 得到


2、+CONTINUE
表示本次复制允许"部分同步" 。


请求响应流程示意图
从节点与主节点决定进行同步方式流程图如下：

file


部分同步
当从节点接收到主节点的 +CONTINUE 后，发起”部分同步“，示意图如下：
file




复制的实现
同步是同步，复制是复制，同步是复制中的一个环节；进行全同步的复制叫全量复制，进行部分同步的复制叫部分复制；以下将介绍从 replicaof 命令开始到复制结束的所有步骤。以从节点为视角，复制的实现步骤包括如下：

从节点保存主节点信息
主从建立 socket 连接
从节点发送 PING 验证主从读写状态
身份验证
从节点发送自己的端口号
发送 PSYNC 同步
命令传播

在整个流程中，从节点的复制状态（replication state）为以下几种：

REDIS_REPL_NONE：初始状态，节点没有进行复制工作
REDIS_REPL_CONNECT：准备连接主节点
REDIS_REPL_CONNECTING：正在连接主节点
REDIS_REPL_RECEIVE_PONG：与主节点建连且发送 Ping 命令后，等待主节点响应 Pong 或已接收到主节点的 Pong
REDIS_REPL_TRANSFER：从节点与主节点成功建立连接且身份认证成功，主节点则会发送 RDB 文件给从节点，此时从节点处于这个状态
REDIS_REPL_CONNECTED：从节点接收完主节点的 RDB 文件后，进入这个状态

实际上，以主节点为视角看主从复制，主节点自身也维护了一套状态。本文暂且不表。


从节点保存主节点信息
从节点执行 replicaof {masterHost} {masterPort} 命令后，从节点除了做一些前置检查和前置清理工作外，就只是简单的将 {masterHost} 和 {masterPort} 保存在自身内存中，并不会马上与主节点建连。


执行 replicaof 命令后，从节点的复制状态从「REDIS_REPL_NONE」变为「REDIS_REPL_CONNECT」


下面是从节点视角下，执行 replicaof 127.0.0.1 6379 后，使用 info replication 命令查看到 {masterHost} 和 {masterPort} 的值。

127.0.0.1:6380> info replication
# Replication
role:slave
master_host:127.0.0.1  // 主节点 host
master_port:6379  // 主节点 port
master_link_status:up
...

主从建立 socket 连接
上面提到从节点执行 replicaof {masterHost} {masterPort} 命令后，不会马上与主节点建连；也就是说，主从建连是异步进行的。


我们知道，Redis 内部有一个定时任务（默认 100ms 执行 1 次），主从节点建连就是在定时任务中执行的；当发现 masterHost 和 masterPort 变量有值，且从节点自身复制状态是「REDIS_REPL_CONNECT」，那么从节点就会以非阻塞方式连接主节点。从节点与主节点建连后，复制状态从「REDIS_REPL_CONNECT」变为「REDIS_REPL_CONNECTING」。


从节点视角下，日志如下；前两句日志是从节点与主节点建立socket连接输出的日志
file




从节点发送 PING 验证主从读写状态
从节点与主节点建连后，会向主节点发送 Ping 命令验证主节点的读写状态。为什么要验证主节点的读写状态？因为接下来从节点将会进行长时间的接收主节点发送过来的 RDB 文件的过程；这个过程对于从节点来说是阻塞的。

从节点发送完 Ping 命令后，，复制状态从「REDIS_REPL_CONNECTING」变为「REDIS_REPL_RECEIVE_PONG」


从节点视角下，日志如下：箭头位置是在发送 Ping 命令前输出的：
file




身份验证
身份验证的过程是从节点发送 Auth 命令给主节点，但这并不是必须的，只有从节点配置了 masterAuth 才需要进行。身份认证过程中，主从双边的验证流程见上述「基础介绍」-「四」这一节。

如果这个验证不通过，整个复制流程将会终止，从节点的状态将会回到「REDIS_REPL_CONNECT」。

实际上，在整个复制过程中，如果出现异常，从节点的状态都会回到「REDIS_REPL_CONNECT」。为什么不是「REDIS_REPL_NONE」呢？按我理解，应该是只要从节点的 masterHost 和 masterPort 存在值，节点的复制状态都应该停留在「REDIS_REPL_CONNECT」，而「REDIS_REPL_NONE」是用来表示 masterHost 和 masterPort 无值的状态。

如果身份验证通过或者不需要验证；这时候，主节点就会回复从节点 Pong 命令。


从节点视角下，日志如下：箭头位置是从节点收到主节点的 Pong 命令后输出的：

file




从节点发送自己的端口号
从节点执行 replicaof 命令后，会将主节点的 masterhost 和 masterport 保存在内存中，主节点接收到命令后也会将从节点的 host 保存在起来，但是主节点无从知道从节点的 port；所以，从节点需要发送自己的端口号，发送的命令是：REPLCONF listening-port。

主节点视角下，使用 info replicaiton 查看复制信息：

127.0.0.1:6379> info replication
# Replication
role:master
connected_slaves:1
slave0:ip=127.0.0.1,port=6380,state=online,offset=4168,lag=1  // 从节点的 port
...



发送 PSYNC 命令
通过以上几个步骤，从节点已经确定能与主节点进行复制，此时复制状态处于「REDIS_REPL_RECEIVE_PONG」；接着，从节点发送 Psync 命令，至于从节点发送的是 PSYNC <master_run_id> <repl_offset> 还是 PSYNC ? -1，则是根据节点自身是否缓存了主节点的 runId。

如果主节点响应的是“+CONTINUE”（部同步），从节点将复制状态从「REDIS_REPL_RECEIVE_PONG」流转到「REDIS_REPL_CONNECTED」，将主节点放入自己的客户端列表，并监听主节点的读事件。（因为主节点即将传播 Redis 命令）

如果主节点响应的是“+FULLRESYNC”（全同步），从节点则会创建并打开一个文件名为“temp-{时间戳}.{进程号}.rdb”的临时文件，并接收主节点发送过来的 rdb 数据，此时从节点的复制状态从「REDIS_REPL_RECEIVE_PONG」流转到「REDIS_REPL_TRANSFER」；等到 rdb 接受完毕后，从节点将清除自身缓存并重新载入 rdb，此时从节点复制状态设定流转到「REDIS_REPL_CONNECTED」

从节点发送了 PSYNC 命令后，关于主节点响应接下来进行的是“全同步”还是“部分同步”细节，请参照上文。




命令传播
无论是“全同步”还是“部分同步”，从节点都会将主节点加入到自己的客户端对象集合中，并监听主节点的读事件，因为主节点会源源不断地将需要同步的命令传播过来。




心跳
至此，Redis 的复制原理已经介绍完毕。

在主节点为视角下，可以查看从节点的复制偏移量；在稳定的命令传播阶段，主节点只管发送数据给从节点；而在从节点的 serverCron 中维护着这么一段逻辑，它定时向主节点发送命令 REPLCONF ACK ，上报自己的复制偏移量。

file


事实上，主节点也会向从节点拉数据；通过拉和推的模式，保证主节点实时维护着从节点的复制偏移量。

从节点定时上报偏移量，有如下三点作用：

作为心跳，帮助主节点检测与自己连接是否正常
辅助实现 min-slaves-to-write 和 min-slaves-max-log 实现
检测命令丢失

作为心跳，帮助主节点检测与自己连接是否正常
主节点接收到从节点的 replconf ack 后会更新对应从节点的 repl_ack_time，这个变量表示从节点最后一次发送 ack 的时间；主节点根据这个值与从节点保活。在主节点的 serverCron 中，会检测每个从节点的最后 ack 时间，如果从节点太久没有上报 ack，就会被主节点释放掉。


在主节点视角下，执行 info replication；可以看到 lag 值，lag 表示从节点最后一次 ack 距离当前时间的秒差：

127.0.0.1:6379> info replication
# Replication
role:master
connected_slaves:1
slave0:ip=127.0.0.1,port=6380,state=online,offset=4168,lag=1  // lag 表示从节点最后一次 ack 距离当前时间的秒差

辅助实现 min-slaves-to-write 和 min-slaves-max-log 实现
min-slaves-to-write 和 min-slaves-max-log 在 Redis 中可配置；当 Redis 主节点在遇到网络抖动时，根据这两个配置值决定是否拒绝客户端的命令，这是 Redis 对数据一致性的保护。

min-slaves-to-write 和 min-slaves-max-log Redis 需要成对配置才有意义；如：

min-slaves-to-write 3
min-slaves-max-lag 10
以上配置意味着，当“正常连接”的从节点数量小于 3 时，主节点将拒绝客户端的“写命令”。而“正常连接”的第一则是「lag 小于等于 10」。

如下所示，主节点的配置如上且只有一个从节点连接上主节点，向主节点发送 set 命令，会出现如下 error：

127.0.0.1:6379> set a c
(error) NOREPLICAS Not enough good slaves to write.
127.0.0.1:6379> get a
"b"
127.0.0.1:6379>

检测命令丢失
在命令传播过程中，由于网络原因，有可能造成数据丢失；从节点通过这个心跳，每秒一次发送自己的复制偏移量给主节点，主节点接收到后，在复制积压缓冲区里找到从服务器缺少的数据，并将这些数据发送回从服务器。


如下图所示，从节点上报自己的复制偏移量在下标 6 这个位置，那么主节点会将下标为 [7, 0] 范围的数据发送给从节点：

file

异步传播
命令传播的过程是异步的，当客户端发送写命令到主节点后，无需不用等主节点将这条写命令传播给从节点，主节点直接返回结果，如图所示：

file


PSYN 2
Psync2 主要解决主从切换后，如何保证“部分同步”仍然能够进行；这里不作描述。

