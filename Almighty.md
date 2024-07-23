# shell

```bash
certutil -hashfile "文件名" md5 --计算MD5
```



# git

```bash
# 全局用户
$ git config --global user.name "hsuiyzuu"
$ git config --global user.email hsuiyzuu@gmail.com
```


```bash
# 创建版本库repository
$ mkdir S:/ctsec
$ cd S:/ctsec
$ pwd # 显示当前目录
$ git init # Initialized empty Git repository in S:/ctsec
```


```bash
# 添加文件
$ git add <filename>
# add 将文件传至暂存区(Index/Stage)
$ git add weakpwd/database.ini a_get_pwd.py
# add 可以一次性多文件
# add 可以反复使用

# 提交文件
$ git commit -m "<本次提交的说明>"
# commit 可以一次提交多文件至仓库区(Repository)
$ git commit -m "Commit message" my_directory/
# commit指定路径/文件
$ git commit -m "Commit message" my_directory/*.py
# 使用通配符匹配特定文件或目录
```

```bash
# 查看仓库当前状态
$ git status

# 查看文件具体的修改内容
# Unix通用的diff格式
$ git diff <filename>

# 查看历史修改记录
$ git log
$ git log --pretty=oneline # 更简洁
```

```bash
$ git clone https://github.com/HsuIyzuu/HsuIyzuu.wiki.git
$ git pull origin main
```

```bash
# /s/ctsec
$ git remote -v
wmill https://git.ctsec.com/wanglifeng/windmill-ctsoc.git
zhusy https://git.cesec.com/zhusy/zhusy.git
$ git branch -a
* master
remotes/zhusy/master

# 远程仓库-GitHub
# 将ssh-rsa.pub加到SSH KEYS
$ git remote add origin git@github.com:HsuIyzuu/didactic-octo-succotash.git
# /s/ctsec/didactic-octo-succotash
$ git remote -v
origin git@github.com:HsuIyzuu/didactic-octo-succotash.git
# 删除远程主机，重新add
$ git remote rm origin
$ git branch -a
* main
remotes/origin/main

# 上传远程代码并合并
$ git push <远程主机名> <本地分支名>:<远程分支名>
# 如果本地分支名与远程分支名相同，则可以省略冒号：
$ git push -u origin master #第一次push加了-u
$ git push origin master
```

```bash
# 拷贝一份远程仓库，也就是下载一个项目。
$ git clone https://github.com/HsuIyzuu/HsuIyzuu.wiki.git

# 下载远程代码并合并
$ git pull origin main
```

```bash
# 对文件重命名
$ git mv old_doc.py new_doc.py
$ git commit
$ git push origin master
```

```bash
# echo
# 输出文本内容到终端：
$ git echo “Hello, World!”

# 输出文本内容到文件：
# 如果文件不存在，会创建一个新文件；如果文件已经存在，会覆盖原来的内容。
$ git echo “Hello, World!” > output.txt

# 追加文本内容到文件：
$ git echo “Hello, World!” >> output.txt
```

撤销一个 Git commit 可以通过几种不同的方法，根据你的具体情况和需求选择合适的方法。

### 方法 1: `git reset`

#### 1. 撤销最后一个未推送的 commit
如果你还没有将 commit 推送到远程仓库，可以使用 `git reset`。

- **软重置**（保留文件的修改，但撤销 commit）：
  ```sh
  git reset --soft HEAD~1
  ```
  这会撤销最后一个 commit，但保留文件中的更改和暂存区的内容。

- **混合重置**（保留文件的修改，但不暂存）：
  ```sh
  git reset --mixed HEAD~1
  ```
  这会撤销最后一个 commit，并取消对文件的暂存，但保留文件中的更改。

- **硬重置**（删除 commit 和文件的更改）：
  ```sh
  git reset --hard HEAD~1
  ```
  这会彻底删除最后一个 commit，包括文件中的所有更改。请小心使用，因为这会丢失所有未保存的工作。

#### 2. 撤销多个未推送的 commit
你可以指定要回退的 commit 数量：
```sh
git reset --hard HEAD~2  # 回退最近的两个 commit
```

### 方法 2: `git revert`

#### 撤销已经推送的 commit
如果 commit 已经推送到远程仓库，最好使用 `git revert` 来生成一个新的 commit，从而撤销之前的更改。

- **撤销单个 commit**：
  ```sh
  git revert <commit_hash>
  ```
  这会创建一个新的 commit，反转指定 commit 的更改。`<commit_hash>` 是你要撤销的 commit 的哈希值。

- **撤销多个 commit**：
  你需要逐个 revert 这些 commit，或者使用以下命令来创建一个新的 commit，反转多个 commit 的更改。
  ```sh
  git revert <oldest_commit_hash>^..<newest_commit_hash>
  ```

### 方法 3: `git cherry-pick`

在某些情况下，你可能希望撤销某些 commit，然后将其他的 commit 应用到新的基础之上。这时可以使用 `git cherry-pick`。

1. 创建一个新分支，并将其重置到需要的基础 commit：
   ```sh
   git checkout -b new-branch <base_commit>
   ```
2. 使用 `git cherry-pick` 选择你需要的 commit：
   ```sh
   git cherry-pick <commit_hash1> <commit_hash2> ...
   ```

### 总结

- 如果 commit 没有推送到远程仓库，使用 `git reset` 是最简单的方法。
- 如果 commit 已经推送到远程仓库，使用 `git revert` 是最安全的方法。
- `git cherry-pick` 可以用来在新的基础之上选择性地应用 commit。

选择适合你需求的方法，并确保在进行任何破坏性操作（如 `git reset --hard`）之前备份你的工作。

## commit规范-Angular

```bash
"<type>(<scope>:<subject>)"
# 空一行
"<body>"
# 空一行
"<footer>"
```

### \<type>（必须）

feat：新功能（feature）。

fix/to：修复bug，可以是QA发现的BUG，也可以是研发自己发现的BUG。

- fix：产生diff并自动修复此问题。适合于一次提交直接修复问题
- to：只产生diff不自动修复此问题。适合于多次提交。最终修复问题提交时使用fix

docs：文档（documentation）。

style：格式（不影响代码运行的变动）。

refactor：重构（即不是新增功能，也不是修改bug的代码变动）。

test：增加测试。

-------------------------------------------------------------

perf：优化相关，比如提升性能、体验。

chore：构建过程或辅助工具的变动。

revert：回滚到上一个版本。

```bash
revert: feat(pencil): add 'graphiteWidth' option
This reverts commit 667ecc1654a317a13331b17617d973392f415f02. # 被撤销 Commit 的 Header
```

merge：代码合并。

sync：同步主线或分支的Bug。

### \<scope>（可选）

scope用于说明 commit 影响的范围，比如数据层、控制层、视图层等等，视项目不同而不同。

例如在Angular，可以是location，browser，compile，compile，rootScope， ngHref，ngClick，ngView等。如果你的修改影响了不止一个scope，你可以使用*代替。

### \<subject>（必须）

subject是commit目的的简短描述，不超过50个字符。

建议使用中文（感觉中国人用中文描述问题能更清楚一些）。

- 以动词开头，使用第一人称现在时，比如change，而不是changed或changes
- 第一个字母小写

- 结尾不加句号或其他标点符号。

 ### 示例

```text
fix(DAO):用户查询缺少username属性 
feat(Controller):用户查询接口开发
```

## 解决github问题

### master和main分支合并

```bash
# 1.先给本地分支master改名
# 说明：“-M”对分支重命名
$ git branch -M main

# 2.查看所有分支
$ git branch -a 
* main   
remotes/origin/main   
remotes/origin/master

# 3.删除远程分支master
$ git push origin --delete master 

# 4.确认删除情况
$ git branch -a 
* main   
remotes/origin/main

# 5.切换到当前分支main，也就要保留下来的分支
$ git checkout main 
Already on 'main'

# 6.合并分支
$ git merge remotes/origin/main 
fatal: refusing to merge unrelated histories 
# 说明：拒绝合并，需要忽略这个限制，添加“--allow-unrelated-histories”
$ git merge remotes/origin/main --allow-unrelated-histories 
Merge made by the 'recursive' strategy. 

# 7.提交修改
$ git push origin main 
```

### Failed to connect to github.com port 443 after 21090 ms: Couldn‘t connect to server

```bash
# 原因：使用VPN后，系统端口号与Git端口号不一致
# 查看系统端口号: 打开“设置 -> 网络和Internet -> 代理”，记录下当前的端口号。

# 设置Git端口号
git config --global http.proxy 127.0.0.1:<你的端口号>
git config --global https.proxy 127.0.0.1:<你的端口号>

# 验证设置
git config --global -l

# 未使用VPN
git config --global --unset http.proxy
git config --global --unset https.proxy

# 在执行git push或git pull前，建议在命令行(cmd)中运行ipconfig/flushdns以刷新DNS缓存。
```



# vim

## normal模式

| ***i***   | 进入 |
| --------- | ---- |
| ***Esc*** | 退出 |



## normal模式

| 按键          | 功能                                 | 按键     | 功能                           | 按键 | 功能 |
| ------------- | ------------------------------------ | -------- | ------------------------------ | ---- | ---- |
| ***x***       | 删除当前光标所在字符                 | ***a***  | 在光标后插入                   |      |      |
| ***dd***      | 删除当前行，并把删除的行存到剪贴板里 | ***o***  | 在当前行**后**插入一新行       |      |      |
| ***p***       | 粘贴剪贴板                           | ***O***  | 在当前行**前**插入一新行       |      |      |
| ***:wq***     | 存盘&退出                            | ***cw*** | 删除光标到下一个单词之前的内容 |      |      |
| ***0***       | 移动到行头                           |          |                                |      |      |
| ***$***       | 移动到本行行尾                       |          |                                |      |      |
| ***/<word>*** | 查找，***n***到下一个                |          |                                |      |      |
|               |                                      |          |                                |      |      |
|               |                                      |          |                                |      |      |









# linux

## 0

### CPU

所有数据均经过主存储器传输到输出单元

- 精简指令集RISC:ARM(ARM)
- 复杂指令集CISC:x86_64(AMD\Intel\VIA)
  - 64bits-CPU一次数据读取的最大量

### 容量单位

((0/1 bit)×8=1 byte)×1024=1K

### 速度单位

CPU指令周期：Hz 秒分之一

网络传输：Mbps Mbits per second



如果要由过去的经验来判断事情时， 也要将经验(硬盘)挪到目前的记忆(主存储器)当中，再交由 CPU 来判断.



# 计算机网络

## 4网络层(IP)

*——将数据包从源机器路由到目标机器*

### routing algorithm

*——负责确定一个入境数据包应该被发送到哪一条输出线路上*

1. 非自适应算法（静态路由）
2. 自适应算法

#### 最优化原则

1. 汇集树sink tree*——从所有的源到一个指定目标的最优路径的集合构成*
2. 最短路径

#### IP路由的主要概念(8.24)

1. IP数据包中包含源IP与目的IP，详细掌握IP地址主机位、网络位、网段的概念，要特别熟悉地址段的掩码计算(包括subnetting与cidr)。
   1. 广播地址：网段包含IP的最后一个(不可用)
   2. 网络地址：网段包含IP的第一个
   3. 10.95.33.77/27网段是10.95.33.64/27
   4. 可用IP数2^(32-n)-2
   5. 主机位（后面的）|网络号（前面的）
2. IP路由表要素: 目标网段前缀，路由优先级(管理距离)、下一跳。以第一点为基础，要掌握路由的最长匹配原则，这个甚至是高于路由优先级的。(同个路由协议内部，可能还会比较类型、metric等，这个可暂时忽略) 
3. 路由表的生成(暂时可忽略，但要了解直连路由、静态路由的概念，动态路由相关内容暂可忽略)
4. 数据包就是快递。ip地址就是包上的地址。网络位可以理解成大楼的地址，主机位就是房间号。
5. IP路由里面几个概念需仔细体会:
   1. 数据包在经过各种路由转发设备的时候，源IP与目的IP始终是保持不变。(这里考虑单个方向，且没有NAT的场景)
   2. 逐跳转发的概念 (每个IP层设备只查看自己的表，对单个设备来说，永远只关心下一跳是谁，并不关心整网的情况)
   3. 优化级里的最长匹配原则
   4. 传统的A、B、C类的IP地址分类方法，在为了提高地址的使用效率，引入cidr后其实已无实际意义。
6. 路由表实例

```bash
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2
       i - IS-IS, su - IS-IS summary, L1 - IS-IS level-1, L2 - IS-IS level-2
       ia - IS-IS inter area, * - candidate default, U - per-user static route
       o - ODR, P - periodic downloaded static route, H - NHRP, l - LISP
       a - application route
       + - replicated route, % - next hop override, p - overrides from PfR

Gateway of last resort is not set

      10.0.0.0/24 is subnetted, 3 subnets
S        10.90.1.0 [1/0] via 172.16.21.209
S        10.95.1.0 [1/0] via 172.16.21.209
S        10.150.1.0 [1/0] via 172.16.146.222
      172.16.0.0/16 is variably subnetted, 5 subnets, 4 masks
C        172.16.21.208/30 is directly connected, GigabitEthernet0/0/1
L        172.16.21.210/32 is directly connected, GigabitEthernet0/0/1
S        172.16.100.0/24 [1/0] via 172.16.21.209
C        172.16.146.192/27 is directly connected, GigabitEthernet0/0/0
L        172.16.146.193/32 is directly connected, GigabitEthernet0/0/0
      172.25.0.0/16 is variably subnetted, 2 subnets, 2 masks
S        172.25.0.0/16 [1/0] via 172.16.21.209
S        172.25.128.0/24 [1/0] via 172.16.21.209
      172.31.0.0/24 is subnetted, 1 subnets
S        172.31.0.0 [1/0] via 172.16.21.209
      172.33.0.0/24 is subnetted, 1 subnets
S        172.33.0.0 [1/0] via 172.16.21.209
S     172.35.0.0/16 [1/0] via 172.16.21.209
      172.200.0.0/24 is subnetted, 2 subnets
S        172.200.0.0 [1/0] via 172.16.21.209
S        172.200.1.0 [1/0] via 172.16.21.209
      189.0.0.0/24 is subnetted, 1 subnets
S        189.0.100.0 [1/0] via 172.16.21.209
```



## 5传输层

### Transmission Control Protocol 

1. socket

   - socket编号（地址）=IP+port[TCP的TASP名字]

   - 每个连接用两端的套接字标识符标识(socket1,socket2)

   - 不使用虚电路号或者其他标识符

   - well-known port-1024以下-特权用户用于启动标准服务

   - 原语

     | 原语    | 含义                           |
     | ------- | ------------------------------ |
     | SOCKET  | 创建一个新的连接               |
     | BIND    | 将套接字与一个本地地址关联     |
     | LISTEN  | 声明愿意接受连接；给出队列长度 |
     | ACCEPT  | 被动创建一个入境连接           |
     | CONNECT | 主动创建一个连接               |
     | SEND    | 通过连接发送一些数据           |
     | RECEIVE | 从连接上接收一些数据           |
     | CLOSE   | 释放连接                       |

     ```python
     import socket  # 导入 socket 模块
     
     s = socket.socket()  # 创建 socket 对象
     host = socket.gethostname()  # 获取本地主机名
     port = 8088  # 设置端口
     s.bind((host, port))  # 绑定端口
     
     s.listen(5)  # 等待客户端连接
     while True:
         c, addr = s.accept()  # 等待客户端连接server
         rec_msg = c.recv(1024).decode()
         print('客户端发来的信息:', rec_msg)
         # send_msg = 'hey zhuzhu'
         send_msg = input("请输入要发送的信息： ").strip()
         c.send(send_msg.encode())
     ```

     ```python
     import socket  # 导入 socket 模块
     
     s = socket.socket()  # 创建 socket 对象
     server_host = '172.188.103.167'  # 获取本地主机名
     server_port = 8088  # 设置端口号
     
     s.connect((server_host, server_port)) # 连接server
     send_msg = input("请输入要发送的信息： ").strip()
     s.send(send_msg.encode())
     
     rec_msg = s.recv(1024).decode() # 接受server的回复
     print('服务端回复的消息:', rec_msg)
     s.close()
     ```

     
