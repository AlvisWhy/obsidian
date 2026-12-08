## **Shell / Bash Knowledge Map**

1. **Linux 基础与文件系统**
    
    文件权限、目录、隐藏文件、PATH、环境变量
    
2. **Shell 基础与变量展开**
    
    Shell 类型、变量、引用、命令替换、参数展开
    
3. **Bash 脚本编程**
    
    Shebang、数据类型、条件判断、循环、case、函数
    
4. **输入输出与管道**
    
    stdin/stdout/stderr、redirect、pipe、tee、here-document
    
5. **Linux 文本处理**
    
    grep、sed、awk、find、xargs、正则表达式
    
6. **进程与系统资源管理**
    
    ps、top、uptime、df、free、iostat、signals、jobs
    
7. **Shell 高级特性**
    
    subshell、process substitution、IFS、数组、历史记录
    
8. **脚本调试与可靠性**
    
    exit code、set -euo pipefail、trap、日志、错误处理
    
9. **HTTP 与自动化运维**
    
    curl、getopts、API 调用、脚本参数、定时任务
    

**面试准备原则：**

每个模块分为三个层次：

- 基础：知道命令是什么、参数是什么意思。
    
- 进阶：能够解释执行机制、区别和常见陷阱。
    
- 实战：能够写脚本解决日志排查、数据处理、服务检查、自动化部署等问题。


## **模块 1：Linux 基础与文件系统**

这是 Shell 的基础，也是 Platform Engineer 排查 Linux 服务器问题的起点。

## **Linux 根目录下有哪些重要目录？**

Linux 文件系统从 `/`（Root Directory）开始。

**/**

Root Directory

**/home**

普通用户的 Home Directory

**/root**

root 管理员的 Home Directory

**/etc**

系统配置文件

**/var**

经常变化的数据，如日志

**/tmp**

临时文件

**/usr**

系统程序、库和共享资源

**/bin**

基本用户命令

**/sbin**

系统管理命令

**/opt**

第三方软件安装目录

**/dev**

设备文件

**/proc**

进程和内核信息（虚拟文件系统）

**/sys**

设备和内核信息（虚拟文件系统）

**/mnt**

临时挂载文件系统的常见位置

**/media**

可移动介质的常见挂载位置

重点理解下面这些目录：

| 目录      | 作用       | 典型内容               |
| ------- | -------- | ------------------ |
| `/home` | 普通用户个人目录 | `/home/alice`      |
| `/etc`  | 系统配置     | `ssh/sshd_config`  |
| `/var`  | 可变数据     | `/var/log`         |
| `/tmp`  | 临时文件     | 临时脚本、缓存            |
| `/usr`  | 程序和共享资源  | `/usr/bin/python3` |
| `/opt`  | 第三方应用    | `/opt/spark`       |
| `/dev`  | 设备接口     | `/dev/sda`         |
| `/proc` | 内核和进程信息  | `/proc/meminfo`    |
| `/mnt`  | 文件系统挂载点  | `/mnt/data`        |
## **1. User 定义在哪里？**

`/etc/passwd`

存储系统用户的基本信息。

```shell
cat /etc/passwd
```

示例：

```
root:x:0:0:root:/root:/bin/bash
alice:x:1001:1001:Alice:/home/alice:/bin/bash
bob:x:1002:1002:Bob:/home/bob:/bin/bash
```

每行有 7 个字段：

```
username:password:UID:GID:comment:home_directory:login_shell
```

登录 Shell

注意：真正的密码哈希一般保存在 `/etc/shadow`，不是 `/etc/passwd`。

## **2. Group 定义在哪里？**

`/etc/group`

存储系统用户组的信息。

```shell
cat /etc/group
```

示例：

```
root:x:0:
developers:x:1001:alice,bob
data_engineers:x:1002:alice
```

每行有 4 个字段：

```
group_name:password:GID:member_list
```

| 操作              | 命令                                  |
| --------------- | ----------------------------------- |
| 查看当前用户          | `whoami`                            |
| 查看 UID、GID 和所有组 | `id`                                |
| 查看所有用户          | `cat /etc/passwd`                   |
| 查看所有组           | `cat /etc/group`                    |
| 创建用户            | `sudo useradd alice`                |
| 创建组             | `sudo groupadd developers`          |
| 将用户加入组          | `sudo usermod -aG developers alice` |
| 修改用户主组          | `sudo usermod -g developers alice`  |
| 删除用户            | `sudo userdel alice`                |
| 删除组             | `sudo groupdel developers`          |

### **1.1 Linux 文件权限**

Linux 每个文件都有三组权限：

```shell
-rwxr-xr-x
```

|部分|含义|
|---|---|
|第一个 `-`|普通文件，`d` 表示目录|
|`rwx`|Owner 权限|
|`r-x`|Group 权限|
|`r-x`|Other 权限|

三种权限：

- `r` = Read = 4
- `w` = Write = 2
- `x` = Execute = 1

常见命令：

```shell
ls -l

chmod u+x script.sh
chmod g-w file.txt
chmod a+x script.sh

chmod 755 app.sh
chmod 644 config.txt
```

`chmod` 参数：

|参数|含义|
|---|---|
|`u`|Owner|
|`g`|Group|
|`o`|Others|
|`a`|All|
|`+`|添加权限|
|`-`|移除权限|
|`=`|设置权限|

例如：

```shell
chmod 755 app.sh
```

等于：

- Owner：7 = rwx
- Group：5 = r-x
- Others：5 = r-x

**需要特别理解目录权限：**

|权限|对目录的含义|
|---|---|
|`r`|可以列出目录内容|
|`w`|可以创建、删除、重命名目录中的文件（通常还需要 x）|
|`x`|可以进入目录、访问目录中的已知文件路径|

例如，一个用户即使拥有文件的读权限，如果没有上级目录的执行权限，也可能无法访问这个文件。

### **1.2 隐藏文件 Dotfiles**

Linux 中以 `.` 开头的文件通常被视为隐藏文件。

```shell
ls
```

默认不显示隐藏文件。

```shell
ls -a
```

显示所有文件，包括：

- `.`：当前目录
    
- `..`：父目录
    
- `.bashrc`
    
- `.profile`
    
- `.ssh`
    

Glob 匹配：

```shell
ls *
```

默认不匹配以 `.` 开头的文件。

```shell
la .*
```

可以匹配隐藏文件，但也可能匹配 `.` 和 `..`，因此不要随意对 `.*` 执行删除操作。

```shell
ls -la
```

同时查看隐藏文件和详细权限。

补充：Bash 可以使用 `shopt -s dotglob` 改变 `*` 的行为，让它也匹配隐藏文件。

### **1.3 PATH 环境变量**

`PATH` 是 Bash 查找可执行命令的目录列表。

```shell
echo "$PATH"
```

例如：

```
/usr/local/bin:/usr/bin:/bin
```

当执行：

```
python
```

Shell 会按照 PATH 中的目录顺序查找可执行程序。

添加目录：

```
export PATH="$PATH:/opt/myapp/bin"
```

查看命令实际位置：

```
which python
command -v python
type python
```

区别：

- `which`：通常查找 PATH 中的外部可执行文件。
- `command -v`：识别命令实际解析结果，包括 shell builtin、函数和外部程序。
- `type`：更详细地解释命令类型。

**注意：不要随意将当前目录加入 PATH。**

```shell
PATH="$PATH:."
```

存在安全风险：当前目录如果有恶意程序，可能被误执行。生产环境应优先使用明确的可执行文件路径。

### **1.4 文件系统和系统资源检查**

你原来记录的命令可以放在一起理解：

| 命令        | 作用                   | 常见场景     |
| --------- | -------------------- | -------- |
| `df -h`   | 查看文件系统磁盘空间           | 磁盘是否满了   |
| `du -sh`  | 查看目录实际占用             | 哪个目录占空间  |
| `free -m` | 查看内存使用情况             | 内存是否不足   |
| `uptime`  | 查看运行时间及 Load Average | 系统负载     |
| `top`     | 实时查看进程资源占用           | CPU、内存异常 |
| `iostat`  | 查看 CPU 和磁盘 I/O       | 磁盘读写瓶颈   |
|           |                      |          |

例如：

```shell
df -h
du -sh /var/log
free -m
uptime
top
iostat -xz 1
```

补充两个很重要的概念：

**Load Average 不等于 CPU 使用率。**

`uptime` 中的三个数字分别代表过去 1、5、15 分钟的平均系统负载。

Linux 的 Load Average 不只包含正在运行的任务，还包括不可中断睡眠状态（通常是等待 I/O）的任务。

**磁盘空间与 inode 是两个不同的问题。**

```
df -h
df -i
```

- `df -h`：查看磁盘容量。
- `df -i`：查看 inode 使用率。

有时磁盘还有空间，但 inode 已经耗尽，仍然无法创建新文件。

### **荷兰 Platform Engineer 面试题**

**Q1. What is the difference between** `chmod 755` **and** `chmod 644`**?**

答：

`755` means the owner has read, write and execute permissions, while group and others have read and execute permissions.

`644` means the owner has read and write permissions, while group and others only have read permissions.

I would typically use `755` for executable scripts and `644` for configuration files that do not need to be executed.

**Q2. A Linux server cannot create new files, but** `df -h` **shows enough free disk space. How would you troubleshoot it?**

答：

I would first check inode usage:

```shell
df -i
```

If inode usage is 100%, I would investigate directories containing a large number of small files.

```shell
find /var -xdev -type f | wc -l
```

Then I would identify unnecessary temporary files or old logs and clean them up carefully.

**Q3. How would you investigate a server with high load average?**

答：

I would start with:

```shell
uptime
top
# 查看磁盘 I/O 性能
iostat -xz 1
free -m
```

I would distinguish between CPU-bound workloads and I/O-bound workloads.

For example, high CPU utilization suggests CPU contention, whereas a high disk utilization percentage and I/O wait may indicate storage bottlenecks.

## **模块 2：Shell 基础、变量与参数展开**

这一模块要解决的问题是：Shell 如何解析命令、变量，以及如何把命令的输出传递给其他命令。

### **2.1 Shell、Bash 与 Shebang**

Shell 是命令解释器，负责解析用户输入并执行命令。

常见 Shell：

- Bash
- Zsh
- Dash
- Fish

Bash 是 Shell 的一种具体实现。

脚本第一行通常写：

```shell
#!/bin/bash
```

这叫 Shebang，告诉操作系统使用 Bash 执行该脚本。

例如：

```shell
#!/usr/bin/env bash

echo "Hello Platform Engineer"
```

区别：

```
bash script.sh
```

直接指定 Bash 解释器执行。

```shell
chmod +x script.sh
./script.sh
```

通过执行权限和 Shebang 执行。

### **2.2 变量与赋值**

```shell
NAME="Alvis"
AGE=25

echo "$NAME"
echo "${NAME}"
```

注意 Bash 赋值等号两边不能有空格：

```
count=0       # 正确
count = 0     # 错误
```

只读变量：

```
readonly MYVAR="hello"
```

查看环境变量：

```shell
env
printenv
```

变量与环境变量的区别：

```shell
MYVAR="hello"
export MYVAR
```

普通 Shell 变量只在当前 Shell 中可用。

通过 `export` 导出的变量会进入子进程的环境。

例如：

```shell
export DB_HOST="localhost"
python app.py
```

Python 进程可以读取 `DB_HOST`。

但反过来，子进程不能直接修改父 Shell 的环境变量。

这是环境变量在进程间传递时非常重要的一个概念。

### **2.3 单引号、双引号与命令展开**

|写法|行为|
|---|---|
|`'...'`|字面量，不进行变量展开|
|`"..."`|进行变量和命令展开，但保留空格|
|`$(command)`|执行命令并获取标准输出|
|`${var}`|参数展开|
|`$((expression))`|算术展开|

例如：

```shell
NAME="Platform"

echo '$NAME'
# $NAME

echo "$NAME"
# Platform
```

命令替换：

```
DATE=$(date)

echo "$DATE"
```

推荐使用：

```
$(command)
```

而不是旧式反引号：

```
`command`
```

因为 `$()` 支持更容易阅读的嵌套：

```
echo "$(echo hello $(echo world))"
```

### **2.4 Parameter Expansion**

这是 Bash 中非常实用的功能。

```shell
NAME="Alvis"
```

获取变量长度：

```shell
echo "${#NAME}"
```

默认值：

```shell
echo "${NAME:-default}"
```

区别：

|写法|行为|
|---|---|
|`${var:-default}`|未设置或为空时使用默认值|
|`${var-default}`|仅未设置时使用默认值|
|`${var:=default}`|未设置或为空时赋默认值|
|`${var:?error}`|未设置或为空时产生错误|
|`${var:+value}`|已设置且非空时使用 value|

实际生产脚本中经常这样写：

```shell
#!/usr/bin/env bash

DB_HOST="${DB_HOST:-localhost}"
echo "Connecting to $DB_HOST"
```

如果没有提供 `DB_HOST`，就使用默认值。

### **2.5 Bash 数组**

数组元素必须使用 `${...}` 进行展开。

例如：

```shell
SERVICES=("airflow" "databricks" "dbt")

echo "${SERVICES[0]}"
echo "${SERVICES[1]}"

echo "${SERVICES[@]}"
echo "${#SERVICES[@]}"
```

|语法|含义|
|---|---|
|`${arr[0]}`|第一个元素|
|`${arr[@]}`|所有元素|
|`${#arr[@]}`|元素数量|
|`${!arr[@]}`|所有索引|

遍历：

```shell
for service in "${SERVICES[@]}"; do
    echo "$service"
done
```

注意：`"${arr[@]}"` 能够保留每个元素内部的空格，这是 Shell 数组的重要使用方式。

### **荷兰 Platform Engineer 面试题**

**Q1. What is the difference between a shell variable and an environment variable?**

答：

A shell variable belongs to the current shell process.

An environment variable is exported to the environment and inherited by child processes.

For example:

```shell
MY_VAR="hello"
export MY_VAR
python app.py
```

The Python process can access the exported variable through its environment.

**Q2. What is the difference between single quotes and double quotes in Bash?**

答：

Single quotes preserve the literal content without variable expansion.
Double quotes allow variable expansion and command substitution while preserving whitespace as part of the same argument.

**Q3. What is the difference between** `$?`**,** `$$` **and** `$!`**?**

答：

- `$?`: Exit status of the most recently executed command.
- `$$`: PID of the current shell.
- `$!`: PID of the most recently started background process.

**Q4. Why should you use** `"${arr[@]}"` **instead of** `${arr[@]}`**?**

答：

Quoting preserves each array element as a separate argument, including elements containing spaces.

Without quotes, word splitting and pathname expansion can cause unexpected behavior.

## **模块 3：Bash 脚本编程**

这是 Shell 从简单命令使用走向自动化的关键。

Data Platform Engineer 不仅要会执行命令，还要能够编写脚本来管理服务、检查数据、启动任务和自动化部署。

### **3.1 条件判断 if / elif / else**

正确结构：

```shell
if [[ condition ]]; then
    echo "Condition is true"
elif [[ another_condition ]]; then
    echo "Another condition"
else
    echo "Condition is false"
fi
```

注意：

- `if` 开始条件判断。
- `then` 开始执行代码块。
- `elif` 添加其他条件。
- `else` 处理剩余情况。
- `fi` 结束整个 if 结构。


### **3.2** `[ ]` **和** `[[ ]]`

```shell
[ condition ]
```

是传统的 `test` 命令形式。

```shell
[[ condition ]]
```

是 Bash 提供的条件判断结构。

通常在 Bash 脚本中优先使用 `[[ ]]`，因为它支持更多功能，例如模式匹配和更方便的字符串比较。

文件判断：

```shell
[[ -d "/data" ]]   # 是否为目录
[[ -f "data.csv" ]] # 是否为普通文件
[[ -e "data.csv" ]] # 路径是否存在
```

字符串判断：

```shell
[[ -z "$NAME" ]]   # 是否为空
[[ -n "$NAME" ]]   # 是否非空
[[ "$NAME" == "Alvis" ]]
[[ "$NAME" != "Tom" ]]
```

数字比较：

```
[[ $a -gt $b ]]  # greater than
[[ $a -lt $b ]]  # less than
[[ $a -eq $b ]]  # equal
[[ $a -ne $b ]]  # not equal
[[ $a -ge $b ]]  # greater or equal
[[ $a -le $b ]]  # less or equal
```

注意：`<` 和 `>` 在 `[[ ]]` 中是字符串的字典序比较，不是数字比较。

逻辑判断：

```shell
[[ $a -gt 10 && $b -lt 20 ]]
[[ $a -gt 10 || $b -lt 20 ]]
```

你原来记录的 `-a` 容易混淆：

- 在传统 `test` 中，`-a` 有 AND 的含义。
- 在文件判断中，检查存在性应使用 `-e`。
- 推荐直接使用 `&&`、`||`，不要使用容易产生歧义的 `-a`。

### **3.3 For Loop**

```shell
for i in 1 2 3 4 5; do
    echo "Welcome $i"
done
```

遍历数组：

```shell
SERVICES=("airflow" "dbt" "databricks")

for service in "${SERVICES[@]}"; do
    echo "$service"
done
```

C-style：

```shell
for ((i=0; i<5; i++)); do
    echo "$i"
done
```

### **3.4 While Loop**


```shell
count=0
num=10

while [[ $count -lt 10 ]]; do
    echo "$num"
    ((num--))
    ((count++))
done
```

另外，Bash 的算术表达式可以直接使用：

```shell
((count++))
((num--))
```

不需要使用旧式的：

```shell
expr $num - 1
```

无限循环：

```shell
n=0

while true; do
    sleep 1
    ((n++))

    if [[ $n -eq 60 ]]; then
        break
    fi
done
```

### **3.5 Case**

当需要根据不同选项执行不同逻辑时，使用 `case`。

```shell
read -r choice

case "$choice" in
    a)
        date
        ;;
    b)
        ls
        ;;
    c)
        uptime
        ;;
    *)
        echo "Invalid choice"
        ;;
esac
```

`;;` 表示结束当前匹配分支。

`*)` 表示默认匹配。

### **3.6 Functions**

函数可以让脚本复用逻辑。

```
function myfunc() {
    echo "$1"
    echo "$2"
}

myfunc "Hello" "World"
```

输出：

```
Hello
World
```

这里的 `$1` 和 `$2` 是函数的位置参数，不是全局脚本参数。

局部变量：

```shell
myfunc() {
    local myvar="Hello"
    echo "$myvar"
}

myfunc
echo "$myvar"
```

第二个 echo 通常不会输出函数中的局部变量。

注意：`local` 只能在函数中使用。

### **3.7 脚本参数与特殊变量**

这是实际工作中非常重要的知识。

|变量|含义|
|---|---|
|`$0`|脚本名称|
|`$1`|第一个参数|
|`$2`|第二个参数|
|`$#`|参数数量|
|`$@`|所有参数|
|`$?`|上一个命令的退出状态|
|`$$`|当前 Shell PID|
|`$!`|最近启动的后台进程 PID|

例如：

```shell
#!/usr/bin/env bash

echo "Script: $0"
echo "First argument: $1"
echo "Argument count: $#"
```

运行：

```shell
./deploy.sh dev airflow
```

脚本会接收到两个参数。

**一个必须补充的知识点：**`"$@"` **与** `"$*"` **的区别。**

```shell
for arg in "$@"; do
    echo "$arg"
done
```

`"$@"` 会将每个参数保留为独立参数。
而 `"$*"` 通常会将所有参数合并为一个字符串。
生产脚本传递参数时，通常优先使用 `"$@"`。

### **3.8 getopts**

用于解析命令行选项。

例如：

```shell
#!/usr/bin/env bash

while getopts "ab:c" opt; do
    case "$opt" in
        a)
            echo "-a invoked"
            ;;
        b)
            echo "-b invoked with argument: $OPTARG"
            ;;
        c)
            echo "-c invoked"
            ;;
        \?)
            echo "Invalid option"
            exit 2
            ;;
    esac
done

```

这里：

```
"ab:c"
```

含义：

- `a`：不需要参数。
    
- `b:`：需要参数。
    
- `c`：不需要参数。


运行：

```
./script.sh -a -b dev -c
```

### **荷兰 Platform Engineer 面试题**

**Q1. How would you write a Bash script to check whether a service is running?**

答：

可以使用 `systemctl` 检查 Linux 服务状态：

```shell
#!/usr/bin/env bash

SERVICE="airflow-scheduler"

if systemctl is-active --quiet "$SERVICE"; then
    echo "$SERVICE is running"
else
    echo "$SERVICE is not running"
    exit 1
fi
```

`--quiet` 避免输出状态文本，通过 exit code 判断服务是否运行。

**Q2. How do you pass arguments to a Bash script?**

答：
I use positional parameters such as `$1`, `$2`, and `$#`.
For more complex scripts, I prefer `getopts` to parse command-line options.
解析长参数

```shell
#!/usr/bin/env bash
while [[ $# -gt 0 ]]; do
    case "$1" in
        -e|--environment)
            ENV="$2"
            shift 2
            ;;
        -d|--date)
            RUN_DATE="$2"
            shift 2
            ;;
        -v|--verbose)
            VERBOSE=true
            shift
            ;;
        *)
            echo "Unknown option: $1"
            exit 2
            ;;
    esac
done

echo "Environment: $ENV"
echo "Date: $RUN_DATE"
echo "Verbose: ${VERBOSE:-false}"
```
**Q3. Why would you use functions in Bash scripts?**

答：
Functions improve code reusability, readability and maintainability.
For example, in a deployment script, I could define separate functions for checking prerequisites, validating configuration, deploying services and performing health checks.

## **模块 4：输入输出、管道与重定向**

这个模块在 Data Platform Engineer 面试中非常重要，因为日志排查、任务监控和自动化都离不开它。

### **4.1 Linux 三种标准流**

每个进程通常有三个标准文件描述符：

|FD|名称|含义|
|---|---|---|
|0|stdin|标准输入|
|1|stdout|标准输出|
|2|stderr|标准错误|

例如：

```shell
cat file.txt
```

读取 stdin 或文件，并将结果写入 stdout。

### **4.2 Output Redirection**

覆盖写入：

```shell
echo "hello" > output.txt
```

追加写入：

```shell
echo "hello" >> output.txt
```

错误输出重定向：

```shell
command 2> error.log
```

标准输出和错误输出分开：

```shell
command > output.log 2> error.log
```

合并：

```shell
command > output.log 2>&1
```

也可以：

```shell
command &> output.log
```

忽略错误：

```shell
command 2>/dev/null
```

忽略所有输出：

```shell
command >/dev/null 2>&1
```

### **4.3 为什么** `2>&1` **的顺序很重要？**

这是一个经典面试题。

```shell
command > output.log 2>&1
```

执行顺序：

1. 将 stdout 指向 `output.log`。
2. 将 stderr 指向当前 stdout 的目标，也就是 `output.log`。

所以两个输出都进入同一个文件。

但是：

```
command 2>&1 > output.log
```

执行顺序不同：

1. stderr 先复制当前 stdout（通常是终端）。
2. stdout 再重定向到文件。

所以 stderr 仍可能输出到终端。

### **4.4 Pipe**

Pipe 使用 `|` 将前一个命令的 stdout 连接到后一个命令的 stdin。

```shell
cat app.log | grep ERROR
```

更推荐：

```shell
grep ERROR app.log
```

因为不需要额外的 `cat` 进程。

典型日志排查：

```shell
cat app.log | grep ERROR | wc -l
```

或者：

```shell
grep ERROR app.log | wc -l
```

统计错误数量。

### **4.5 tee**

`tee` 可以将 stdin 同时发送到终端和文件。

```shell
echo "hello" | tee output.log
```

追加模式：

```shell
echo "hello" | tee -a output.log
```

实际场景：

```shell
./deploy.sh 2>&1 | tee deploy.log
```

既可以实时看到部署日志，又可以保存日志。

### **4.6 Here Document**

Here Document 用于向命令传递多行输入。

不加引号：

```shell
NAME="Alvis"

cat << EOF
Hello $NAME
Today is $(date)
EOF
```

会进行变量展开和命令替换。

加引号：

```shell
cat << 'EOF'
Hello $NAME
Today is $(date)
EOF
```

不会进行这些展开。

`<<-` 可以去掉每行开头的 Tab：

```shell
cat <<- 'EOF'
    Hello
    World
EOF
```

注意：它处理的是 Tab，不是普通空格。

### **4.7 Process Substitution**


```shell
diff <(ls dir1) <(ls dir2)
```

`<(command)` 会把命令输出提供成一个类似文件的输入源。

因此 `diff` 可以比较两个命令的输出。

另一种：

```shell
>(command)
```

将写入这个类似文件的内容传给对应命令。

例如：

```shell
echo "hello" | tee >(grep hello) >(grep world)
```

可以把数据发送给多个处理分支。

### **荷兰 Platform Engineer 面试题**

**Q1. What is the difference between stdout and stderr?**

答：

stdout is used for normal program output, while stderr is used for error messages and diagnostic information.

Separating them allows us to process normal output and errors independently.

**Q2. Explain** `2>&1`**.**

答：

It redirects file descriptor 2, which is stderr, to the current destination of file descriptor 1, which is stdout.

The order of redirections matters because they are processed from left to right.

**Q3. How would you monitor a deployment while saving its logs?**

答：

```
./deploy.sh 2>&1 | tee -a deploy.log
```

This allows me to see the output in real time while preserving it in a log file.

**Q4. What happens when you pipe commands together?**

答：

The stdout of the first command becomes the stdin of the next command.

One important consideration is error handling: by default, a pipeline's exit status is usually determined by its last command. I would use `set -o pipefail` when I need failures in earlier commands to be detected.

## **模块 5：Linux 文本处理与日志分析**

这是我认为你应该重点练习的模块之一。

Data Platform Engineer 经常需要：

- 从 Airflow 日志中找失败任务。
- 统计 API 错误。
- 分析应用访问日志。
- 提取 CSV 字段。
- 检查配置文件。
- 对大量文件进行批量处理。

### **5.1 grep**

`grep` 用于搜索文本。

```shell
grep "ERROR" app.log
```

常用参数：

|参数|含义|
|---|---|
|`-i`|忽略大小写|
|`-o`|只输出匹配部分|
|`-E`|扩展正则表达式|
|`-v`|输出不匹配的行|
|`-c`|统计匹配行数量|
|`-x`|要求整行匹配|
|`-n`|显示行号|
|`-r`|递归搜索|
|`-A 3`|显示匹配行后 3 行|
|`-B 3`|显示匹配行前 3 行|
|`-C 3`|显示前后各 3 行|

例如：

```shell
grep -in "error" app.log

grep -E "ERROR|WARNING" app.log

grep -v "DEBUG" app.log

grep -n "Connection refused" app.log
```

### **5.2 sed**

`sed` 是 Stream Editor，主要用于文本替换、删除、提取。

替换：

```shell
sed 's/原内容/新内容/标志' file.txt
sed 's/hello/hi/' file.txt
```
默认每一行只替换第一个匹配项。
使用`g` 替换每一行所有匹配项

每行替换第一个，只是把修改后的内容输出到 Terminal，不会改变原文件：

```shell
sed 's/hello/hi/g' file.txt
```

每行替换所有匹配项。

原位修改：

```shell
sed -i 's/hello/hi/g' file.txt
```

删除指定行：

```shell
#**删除第 2 行**
sed '2d' file.txt
#**删除第 2 - 5行**
sed '2,5d' file.txt
```

删除匹配内容的行：

```shell
sed '/ERROR/d' file.txt
```

只输出指定行：

```shell
#- `-n`：关闭 sed 默认的自动打印。
sed -n '2p' file.txt
```

补充：macOS 和 Linux 的 `sed -i` 参数存在差异。macOS 常见写法是 `sed -i '' ...`，跨平台脚本要注意兼容性。

### **5.3 awk**

`awk` 是面向字段的文本处理工具。

```shell
awk 'BEGIN { ... } pattern { action } END { ... }' file
```
例如：

```
John 25 Engineer
Tom 30 Developer
```

默认使用空白字符分隔字段。

```shell
awk '{print $1}' file.txt
```

输出第一列。

```shell
awk '{print $1, $2}' file.txt
```

输出前两列。

CSV：

```shell
awk -F',' '{print $2}' file.csv
```

这里 `-F` 表示 Field Separator。

常用内置变量：

|变量|含义|
|---|---|
|`$0`|当前整行|
|`$1`|第一列|
|`$2`|第二列|
|`NR`|当前记录编号|
|`NF`|当前行字段数量|
|`FS`|输入字段分隔符|
|`OFS`|输出字段分隔符|

条件过滤：

```shell
awk '$3 > 30 {print $2}' file.txt
```

统计：

```shell
awk '{sum += $2} END {print sum}' file.txt
```

输出行号：

```shell
awk '{print NR, $0}' file.txt
```

注意：`awk -F','` 不是完整的 CSV parser。如果 CSV 字段中存在带引号的逗号，例如 `"Amsterdam, Netherlands"`，简单按逗号分割会出错。

### **5.4 find**

`find` 用于查找文件，是 Linux 运维非常重要的命令。

```shell
find /var/log -type f
```

只查找文件。

```shell
find /var/log -type d
```

只查找目录。

查找指定后缀：

```shell
find . -name "*.log"
```

查找最近 7 天修改过的文件：

```shell
find . -type f -mtime -7
```

查找大于 100MB 的文件：

```shell
find . -type f -size +100M
```

查找后执行命令：

```shell
find . -type f -name "*.log" -exec grep -l "ERROR" {} +
```

### **5.5 xargs**

`xargs` 默认把输入中的空白字符分隔成参数，然后传递给后面的命令。
```shell
find . -type f -print0 | xargs -0 grep "ERROR"
```

理解：

- `-print0`：使用 NUL 字符分隔文件名。
- `-0`：告诉 xargs 使用 NUL 字符解析输入。

这比修改 IFS 更可靠。

### **5.6 sort 和 uniq**

```shell
sort names.txt
```

排序。

```shell
sort names.txt | uniq
```

去重。

统计重复次数：

```shell
sort names.txt | uniq -c
```

统计出现次数最多的 IP：

```shell
awk '{print $1}' access.log \
    | sort \
    | uniq -c \
    | sort -nr \
    | head -10
```

这是一道很典型的 Linux 日志分析题。

### **荷兰 Platform Engineer 面试题**

**Q1. How would you find the top 10 IP addresses in an Nginx access log?**

答：

```shell
awk '{print $1}' access.log \
    | sort \
    | uniq -c \
    | sort -nr \
    | head -10
```

Explanation:

1. Extract the IP address.
2. Sort the addresses.
3. Count occurrences.
4. Sort by frequency in descending order.
5. Return the top 10.

**Q2. How would you count the number of ERROR messages in a log file?**

答：

```shell
grep -c "ERROR" app.log
```

或者：

```shell
grep "ERROR" app.log | wc -l
```

**Q3. What is the difference between grep, sed and awk?**

答：

- `grep` is primarily used for searching and filtering lines.
- `sed` is used for stream editing, such as replacing and deleting text.
- `awk` is particularly useful for field-based processing, filtering and aggregation.

**Q4. How would you search for all log files containing a specific error?**
答：

```shell
find /var/log -type f -name "*.log" \
    -exec grep -l "Connection refused" {} +
```

**Q5. Why would you use** `find -print0 | xargs -0`**?**

答：

It handles filenames containing spaces, tabs and newlines safely by using the NUL character as a delimiter.

|   |   |
|---|---|
|`find -print0`|Separates filenames using a NULL character (`\0`) instead of a newline|
|`xargs -0`|Reads input using NULL characters as delimiters|
## **模块 6：进程管理、Job Control 与系统监控**

这一模块与平台运维直接相关。

### **6.1 Process 与 PID**

每个 Linux 进程都有自己的 PID。

常用命令：

```shell
ps aux. #想看进程的 CPU、Memory 使用情况
ps -ef. #想看进程的 PID、PPID，分析父子进程关系
top
```

查找进程：

```shell
ps aux | grep airflow
pgrep -af airflow
```

终止进程：

```shell
kill 1234
```

默认发送 SIGTERM。

强制终止：

```shell
kill -9 1234
```

发送 SIGKILL，进程不能捕获或忽略这个信号。

**实际工作中优先尝试 SIGTERM，再考虑 SIGKILL。**

因为 SIGTERM 允许进程执行清理操作，例如释放资源、关闭连接、完成状态保存。

### **6.2 Signal**

|Signal|编号|含义|
|---|---|---|
|SIGINT|2|中断|
|SIGKILL|9|强制终止|
|SIGTERM|15|请求终止|
|SIGSTOP|19（常见 Linux 架构）|强制暂停|
|SIGCONT|18（常见 Linux 架构）|恢复执行|
|SIGTSTP|20（常见 Linux 架构）|终端暂停|

快捷键：
- Ctrl+C：通常发送 SIGINT。
- Ctrl+Z：通常发送 SIGTSTP。

### **6.3 Job Control**

查看当前 Shell 管理的任务：

```
jobs
```

暂停前台任务：

```
Ctrl+Z
```

放到后台继续运行：

```shell
bg %1
```

恢复到前台：

```shell
fg %1
```

等待后台任务：

```shell
wait
```

也可以：

```shell
wait 1234
```

注意：`jobs` 只能看到当前 Shell 的 job，不是系统所有进程。要检查其他进程，应使用 `ps`、`pgrep` 等工具。

后台运行：

```shell
python pipeline.py &
```

更常见的生产运维方式还包括 `systemd`、容器编排器等，而不是长期依赖交互式 Shell 的后台任务。

### **6.4 nohup**

退出终端后希望进程继续运行：

```shell
nohup python pipeline.py > pipeline.log 2>&1 &
```

`nohup` 让进程忽略 SIGHUP。

但注意：它不是完整的进程管理和服务管理工具。对于长期运行的生产服务，通常应该使用 systemd、Docker 或 Kubernetes。

### **6.5 Trap**

`trap` 可以在特定信号或 Shell 退出时执行指定操作。

```shell
#!/usr/bin/env bash
tmpfile=$(mktemp)

trap 'rm -f "$tmpfile"' EXIT

echo "Working..."
```

脚本退出时自动删除临时文件。

常见场景：

- 清理临时文件。
- 释放资源。
- 记录脚本退出日志。
- 处理终止信号。

### **荷兰 Platform Engineer 面试题**

**Q1. What is the difference between SIGTERM and SIGKILL?**

答：

SIGTERM requests a process to terminate gracefully. The process can handle the signal and perform cleanup operations.

SIGKILL immediately terminates a process and cannot be caught or ignored.

I would normally try SIGTERM first and use SIGKILL only when necessary.

**Q2. What is the difference between a process and a job?**

答：

A process is an operating system execution unit identified by a PID.

A job is a task managed by a particular interactive shell. A job may consist of multiple processes.

Job 是 Shell 层面的概念。

当你在 Bash 中执行命令，Shell 可以将它作为一个 Job 来管理。

例如：

```shell
sleep 300 &
```

输出：

```
[1] 12345
```

这里：
- `[1]`：Job ID
- `12345`：PID

**Q3. How would you investigate a process consuming too much memory?**

答：

```shell
top
ps aux --sort=-%mem | head
free -m
```

I would identify the process, examine its memory consumption and determine whether the issue is caused by a memory leak, workload increase or insufficient resources.

**Q4. How do you make a long-running script survive terminal disconnection?**

答：

For a simple task, I can use:

```shell
nohup ./script.sh > output.log 2>&1 &
```

For production services, I would prefer systemd or a container orchestrator because they provide better lifecycle management, restart policies and monitoring.

## **模块 7：Bash 高级特性与执行机制**

这一部分属于进阶知识。面试不一定要求你写出来，但经常会通过代码问你执行结果。

### **7.1 Subshell：**`()` **和** `{}`

这是一个非常重要的区别。

使用 `()`：

```shell
(
    cd /tmp
    echo "Inside subshell"
)

pwd
```

`()` 会创建一个 Subshell。

特点：

- 在子 Shell 中执行。
- 变量修改不会影响父 Shell。
- `cd` 不会影响父 Shell 当前目录。
- 可以将整个执行块的输出统一重定向。

例如：

```shell
(
    echo "Starting"
    ls
) >> logfile
```

使用 `{}`：

```shell
{
    echo "Starting"
    ls
} >> logfile
```

`{}` 不会创建新的 Subshell，命令在当前 Shell 中执行。

注意 `{}` 的语法要求：

- `{` 后面需要空格。
    
- 最后一个命令需要使用 `;` 或换行结束。
    
- `}` 前面需要空格。
    

### **7.2 Source**

```shell
source config.sh
```

或者：

```shell
. config.sh
```

区别：

`source` 在当前 Shell 中执行文件，而不是创建新的进程环境。

例如 `config.sh`：

```shell
export DB_HOST="localhost"

myfunc() {
    echo "Hello"
}
```

执行：

```shell
source config.sh
```

当前 Shell 可以使用 `DB_HOST` 和 `myfunc`。

而：

```shell
bash config.sh
```

会启动一个新的 Bash 子进程，子进程中的普通变量和函数定义不会自动回到父 Shell。

这是为什么激活 Python virtual environment 时经常使用：

```shell
source .venv/bin/activate
```

而不是：

```shell
bash .venv/bin/activate
```

### **7.3 IFS**

IFS = Internal Field Separator。

它决定 Bash 在某些展开场景中如何分割字段。

默认通常包含：

- 空格
- Tab
- 换行符

例如：

```shell
NAME="Hello World"

for word in $NAME; do
    echo "$word"
done
```

输出：

```
Hello
World
```

因为未引用的变量展开会发生 Word Splitting。

可以改变 IFS：

```shell
IFS=$'\t\n'
```

但需要强调：**不要通过修改 IFS 来解决所有文件名处理问题。**

遍历当前目录的普通文件：

```shell
for f in ./*; do
    [[ -f "$f" ]] || continue
    echo "$f"
done
```

处理递归文件：

```shell
find . -type f -print0 |
while IFS= read -r -d '' file; do
    echo "$file"
done
```

这比 `for f in $(ls)` 更可靠。

**第一：**`-f` **和** `-d`

```shell
[[ -f "$file" ]]  # 是否为普通文件
[[ -d "$file" ]]  # 是否为目录
[[ -e "$file" ]]  # 路径是否存在
[[ -r "$file" ]]  # 是否可读
[[ -w "$file" ]]  # 是否可写
[[ -x "$file" ]]  # 是否可执行
```

**第二：**`continue` **和** `break`

```shell
continue  # 跳过当前循环，进入下一次
break     # 直接结束整个循环
```

**第三：**`find` **常用参数**

```shell
find . -type f          # 普通文件
find . -type d          # 目录
find . -name "*.log"    # 按名称查找
find . -mtime -7        # 最近 7 天内修改的文件
find . -size +100M      # 大于 100MB 的文件
find . -print0          # 使用 NULL 分隔输出
```

### **7.4 Process Substitution 与 Pipe 的区别**

Pipe：

```shell
command1 | command2
```

前一个命令的 stdout 连接到后一个命令的 stdin。

Process Substitution：

```shell
diff <(command1) <(command2)
```

把两个命令的输出分别提供为类似文件的输入源。

使用场景：

```shell
diff <(sort file1.txt) <(sort file2.txt)
```

不需要先生成两个临时文件。

### **7.5 Bash History**

常见命令：

|命令|含义|
|---|---|
|`history`|查看历史命令|
|`!!`|重复上一条命令|
|`!$`|上一条命令的最后一个参数|
|`!*`|上一条命令的所有参数|
|`!string`|最近一条以 string 开头的命令|
|`!?string?`|最近一条包含 string 的命令|

例如：

```shell
mkdir /tmp/test
cd !$
```

第二条命令相当于：

```shell
cd /tmp/test
```

注意：使用历史展开前要检查命令，尤其是生产环境中涉及删除、修改资源的命令。

### **7.6 Readline 快捷键**

Bash 命令行编辑常用快捷键：

|快捷键|作用|
|---|---|
|Ctrl+A|移动到行首|
|Ctrl+E|移动到行尾|
|Ctrl+H|删除前一个字符|
|Ctrl+L|清屏|
|Ctrl+R|搜索历史命令|
|Ctrl+U|删除光标前面的内容|
|Ctrl+K|删除光标后面的内容|
|Alt+B|向前移动一个单词|
|Alt+F|向后移动一个单词|

### **7.7 compgen**

`compgen` 用于生成 Shell 可补全的候选内容。

```shell
compgen -c
compgen -a
compgen -b
compgen -v
compgen -e
```

分别对应：

- `-c`：Commands
- `-a`：Aliases
- `-b`：Builtins
- `-v`：Variables
- `-e`：Exported variables

这是偏 Bash 使用机制的知识，优先级低于脚本、日志、进程管理。

### **荷兰 Platform Engineer 面试题**

**Q1. What is the difference between** `source script.sh` **and** `bash script.sh`**?**

答：

`source` executes the script in the current shell process, so environment changes and function definitions remain available in the current shell.

`bash script.sh` starts a separate Bash process. Changes made in that process do not affect the parent shell.

**Q2. What is the difference between** `()` **and** `{}` **in Bash?**

答：

Parentheses execute commands in a subshell, whereas curly braces execute commands in the current shell.

This is particularly important when modifying environment variables or changing directories.

**Q3. Why is** `for file in $(ls)` **considered bad practice?**

答：

Because command substitution and word splitting can break filenames containing spaces or special characters.

I would use shell globbing or `find -print0` with `read -d ''` instead.

**Q4. What is process substitution?**

答：

It allows the output of a command to be presented as a file-like input source.

For example:

```shell
diff <(sort file1) <(sort file2)
```

It is useful when comparing the outputs of two commands without creating temporary files.

## **模块 8：脚本调试、错误处理与可靠性**

生产环境重点

这一模块是我认为你最需要加强的地方。

在 Data Platform Engineer 的工作中，脚本不仅要能执行，还必须能够：

- 发现错误。
- 返回正确的退出状态。
- 避免错误继续传播。
- 清理临时资源。
- 记录日志。
- 避免意外删除或覆盖文件。

### **8.1 Exit Code**

Linux 命令通过 Exit Code 表示执行结果。

```shell
echo $?
```

表示上一条命令的退出状态。

基本原则：

- `0`：成功。
- 非 `0`：失败或其他状态。

常见状态：

|Exit Code|含义|
|---|---|
|0|成功|
|1|通用错误（常见约定）|
|2|Shell 内建命令误用（Bash 常见约定）|
|126|找到了命令，但无法执行|
|127|命令不存在|
|128+N|常见于进程因信号 N 终止|

注意：这些数字并非所有程序都必须遵守的统一错误分类，具体程序也可能定义自己的退出码。

在脚本中：

```shell
exit 0
```

表示成功结束。

```shell
exit 1
```

表示失败结束。

### **8.2 set -e**

```shell
set -e
```

也叫 errexit。

通常当简单命令返回非零退出码时，Shell 会退出。

例如：

```
#!/usr/bin/env bash

set -e

echo "Starting"

cp missing.txt /tmp/

echo "Finished"
```

如果复制失败，脚本通常会退出，不再执行后面的代码。

但要注意：`set -e` 不是完整的异常处理机制。

在 `if` 条件、部分逻辑列表、管道等上下文中，其行为有例外。

所以不要简单理解为“任何命令失败，脚本一定退出”。

### **8.3 set -u**

```shell
set -u
```

也叫 nounset。

未定义变量被引用时产生错误。

例如：

```shell
#!/usr/bin/env bash

set -u

echo "$DB_HOST"
```

如果 `DB_HOST` 没有定义，就会报错。

避免方法：

```
DB_HOST="${DB_HOST:-localhost}"
```

### **8.4 set -o pipefail**

默认情况下：

```
command1 | command2 | command3
```

整个 Pipeline 的退出状态通常由最后一个命令决定。

例如：

```shell
false | true

echo $?
```

默认情况下结果可能是 `0`，因为最后的 `true` 成功了。

使用：

```shell
set -o pipefail
```

如果管道中的命令失败，整个管道会返回非零状态。

更准确地说，返回管道中最右侧失败命令的退出状态。

### **8.5 set -x**

```shell
set -x
```

打开执行跟踪，打印实际执行的命令。

```shell
#!/usr/bin/env bash

set -x

NAME="Alvis"
echo "$NAME"
```

关闭：

```shell
set +x
```

适合排查：

- 变量是否展开正确。
- 命令参数是否正确。
- 脚本执行顺序。
- CI/CD 中实际执行了什么命令。

注意：如果命令参数包含密码、Token 等敏感信息，不要直接开启 trace 后把日志暴露出去。

### **8.6 推荐的生产脚本模板**

你应该重点记住这个模式：

```shell
#!/usr/bin/env bash

set -Eeuo pipefail

LOG_FILE="/tmp/deploy.log"

log() {
    echo "[$(date '+%F %T')] $*" | tee -a "$LOG_FILE"
}

cleanup() {
    log "Cleaning up..."
}

trap cleanup EXIT

main() {
    log "Starting deployment"

    if ! command -v python >/dev/null 2>&1; then
        log "Python is not installed"
        return 1
    fi

    python --version

    log "Deployment completed"
}

main "$@"
```

这里：

- `-E`：让 ERR trap 在函数和部分子 Shell 场景中继承。
    
- `-e`：遇到符合 errexit 规则的失败时退出。
    
- `-u`：未定义变量报错。
    
- `-o pipefail`：让管道失败能够传播。
    
- `trap ... EXIT`：退出时执行清理函数。
    
- `main "$@"`：使用主函数组织程序，并正确传递参数。
    

再补充一个知识点：

```shell
trap 'echo "Error on line $LINENO"' ERR
```

可以用于错误诊断。

但 `ERR` trap 也受 Bash 的错误处理上下文影响，不应当代替明确的错误检查。

### **8.7 Debugging**

检查语法：

```shell
bash -n script.sh
```

不执行脚本，只检查语法。

执行并打印命令：

```shell
bash -x script.sh
```

逐行查看读取的脚本：

```shell
bash -v script.sh
```

建议再了解 ShellCheck：

```
shellcheck script.sh
```

ShellCheck 是 Bash/Shell 静态分析工具，可以检查：

- 未引用的变量。
    
- 潜在的变量展开问题。
    
- 常见语法错误。
    
- 不安全的命令替换。
    
- 容易出错的 Shell 编程习惯。
    

实际项目中可以将 ShellCheck 集成到 CI pipeline。

### **荷兰 Platform Engineer 面试题**

**Q1. What does** `set -euo pipefail` **do?**

答：

- `-e`: Exit when a command fails in contexts where errexit applies.
    
- `-u`: Treat unset variables as errors.
    
- `-o pipefail`: Return a failure status if a command in a pipeline fails.
    

It helps make Bash scripts more reliable, but I would still use explicit error handling for important operations.

**Q2. What is the problem with the default exit status of a pipeline?**

答：

By default, the pipeline's exit status is normally determined by its last command.

An earlier command can fail while the last command succeeds.

Using `set -o pipefail` helps detect this situation.

**Q3. How would you debug a failing Bash script in a CI/CD pipeline?**

答：

I would:

1. Check the exit code.
2. Run `bash -n` to validate syntax.
3. Enable `bash -x` to inspect command execution.
4. Inspect stdout and stderr.
5. Check environment variables and permissions.
6. Use ShellCheck to identify common scripting issues.

I would also make sure that secrets are not exposed in debug logs.

**Q4. How would you ensure temporary files are cleaned up even when a script fails?**

答：

I would use `trap` with the EXIT signal:

```shell
tmpfile=$(mktemp)
trap 'rm -f "$tmpfile"' EXIT
```

This ensures cleanup when the shell exits normally or due to many script failures.

## **模块 9：HTTP、curl 与自动化运维**

对于 Data Platform Engineer，Shell 经常需要和外部 API、云服务、内部服务进行交互。

例如：

- 检查 Airflow API 是否可用。
- 请求 Databricks REST API。
- 调用部署服务。
- 下载配置文件。
- 检查服务健康状态。

### **9.1 curl 常用参数**

|参数|含义|
|---|---|
|`-X`|指定 HTTP Method|
|`-d`|发送请求数据|
|`-F`|multipart/form-data|
|`-H`|设置 HTTP Header|
|`-o`|输出到指定文件|
|`-O`|使用 URL 中的文件名保存|
|`-u`|Basic Authentication|
|`-b`|发送 Cookie|
|`-c`|保存 Cookie|
|`-I`|只获取 Headers|
|`-i`|Headers + Body|
|`-v`|Verbose Debug|
|`-L`|跟随 Redirect|
|`-k`|忽略 TLS 证书验证|
|`-f`|HTTP 错误状态时返回失败|
|`-s`|静默模式|
|`-S`|静默模式下仍显示错误|
|`-m`|设置最大请求时间|

### **9.2 GET Request**

```shell
curl https://example.com/api/health
```

### **9.3 POST Request**

```shell
curl -X POST \
    https://example.com/api/jobs \
    -H "Content-Type: application/json" \
    -d '{"job_name":"daily_pipeline"}'
```

### **9.4 Bearer Token**

```
curl -H "Authorization: Bearer $TOKEN" \
    https://example.com/api/jobs
```

实际工作中不要把 Token 硬编码到脚本或 Git 仓库中。

### **9.5 检查 API Health**

```shell
curl -fsS \
    --connect-timeout 5 \
    --max-time 15 \
    https://example.com/health
```

参数组合：

- `-f`：HTTP 4xx/5xx 返回失败。
    
- `-s`：不显示进度条。
    
- `-S`：发生错误时仍显示错误信息。
    
- `--connect-timeout 5`：最多等待 5 秒建立连接。
    
- `--max-time 15`：整个请求最多等待 15 秒。
    

注意：`curl` 默认并不会因为 HTTP 4xx 或 5xx 自动返回非零退出码，因此 `-f` 很重要。

### **9.6 Retry**

```shell
curl --retry 3 \
     --retry-delay 2 \
     --retry-max-time 30 \
     -fsS https://example.com/health
```

注意：重试并不是对所有请求都安全。

GET 请求通常适合重试，但 POST 请求如果没有幂等设计，重试可能导致重复创建任务或重复写入数据。

### **荷兰 Platform Engineer 面试题**

**Q1. How would you check whether an external API is healthy using Bash?**

答：

```shell
if curl -fsS \
    --connect-timeout 5 \
    --max-time 15 \
    https://example.com/health >/dev/null; then

    echo "API is healthy"
else
    echo "API is unavailable"
    exit 1
fi
```

**Q2. What is the difference between** `curl -I`**,** `-i` **and** `-v`**?**

答：

- `-I`: Fetch response headers only.
- `-i`: Include headers in the output together with the response body.
- `-v`: Display detailed request and connection information for debugging.

**Q3. Why should you be careful when retrying POST requests?**

答：

Because POST requests may not be idempotent.

If the server successfully processes a request but the client does not receive the response, retrying could create duplicate resources or trigger duplicate operations.

I would use idempotency keys or another deduplication mechanism where supported.

# 10 **Linux Service 知识点笔记**

Linux Service 是 Linux 运维和 Data Engineer / Platform Engineer 面试中的常见知识点。核心需要理解 **systemd、systemctl、service、process、Unit、启动管理和日志排查** 之间的关系。

## **1. 什么是 Linux Service？**

**Service（服务）是运行在后台、为系统或其他程序提供持续功能的程序。**

例如：

|Service|作用|
|---|---|
|`sshd`|提供 SSH 远程登录|
|`nginx`|Web Server / Reverse Proxy|
|`docker`|管理 Docker 容器|
|`cron`|定时任务管理|
|`postgresql`|PostgreSQL 数据库服务|

Service 通常在后台运行，不需要用户一直在终端交互。

### **Service、Process、systemd 的关系**

**systemd**

System and Service Manager

负责系统启动和服务生命周期管理

**nginx.service**

Service Unit

定义如何启动、停止和管理 Nginx

**Nginx Process**

实际运行的进程，有 PID

几个概念：

|概念|含义|
|---|---|
|systemd|系统初始化和服务管理器|
|systemctl|与 systemd 交互的命令行工具|
|Service|后台服务|
|Unit|systemd 管理的对象|
|Process|实际运行的进程，拥有 PID|

注意：一个 Service 可以对应多个 Process，例如 Nginx 通常包含 master process 和 worker processes。

## **2. systemd 是什么？**

**systemd 是现代 Linux 发行版常用的 Init System（初始化系统）和 Service Manager。**

系统启动时，它通常是第一个用户空间进程：

```shell
ps -p 1 -o pid,comm,args
```

可能输出：

```
PID  COMMAND  COMMAND
1    systemd  /sbin/init
```

这里 PID 1 就是 systemd。

### **systemd 的主要职责**

1. 系统启动（System Boot）。
2. 启动和停止 Service。
3. 管理后台进程。
4. 管理服务之间的依赖关系。
5. 监控服务状态。
6. 管理定时任务（Timer）。
7. 管理系统日志（通常通过 journald）。
### **systemd 和传统 SysV init**

|对比|SysV init|systemd|
|---|---|---|
|初始化系统|是|是|
|服务管理|是|是|
|服务启动|传统脚本、顺序管理|Unit、依赖管理|
|并行启动|能力有限|支持并行启动|
|日志管理|通常依赖外部工具|集成 journald|

## **3. systemctl 常用命令**

`systemctl` 是日常管理 Linux Service 最重要的命令。

### **3.1 启动、停止、重启**

```shell
# 启动服务
sudo systemctl start nginx

# 停止服务
sudo systemctl stop nginx

# 重启服务
sudo systemctl restart nginx

# 重新加载服务配置（如果服务支持）
sudo systemctl reload nginx

# 查看服务状态
systemctl status nginx
```

注意：

- `restart`：停止后重新启动服务。
- `reload`：让服务重新加载配置，通常不需要完全停止服务。
- 并非所有服务都支持 `reload`。

### **3.2 enable 和 disable**

```shell
# 设置开机自动启动
sudo systemctl enable nginx

# 取消开机自动启动
sudo systemctl disable nginx

# 立即启动，并设置开机自动启动
sudo systemctl enable --now nginx

# 取消开机自动启动，并立即停止
sudo systemctl disable --now nginx
```

**重点：start 和 enable 的区别。**

|命令|含义|
|---|---|
|`start`|现在启动|
|`stop`|现在停止|
|`enable`|设置开机自动启动|
|`disable`|取消开机自动启动|
|`restart`|重新启动|
|`reload`|重新加载配置|

例如：

```shell
sudo systemctl start nginx
```

Nginx 现在会运行，但如果没有 enable，重启系统后不一定会自动启动。

### **3.3 查看 Service 状态**

```shell
systemctl status nginx
```

可能看到：

```
● nginx.service - A high performance web server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled)
     Active: active (running)
   Main PID: 1234 (nginx)
      Tasks: 5
```

重要字段：

|字段|含义|
|---|---|
|Loaded|Unit 文件是否加载，以及 enable 状态|
|Active|当前运行状态|
|Main PID|Service 的主进程 PID|
|Tasks|该 cgroup 中的任务数量|

常见 Active 状态：

- `active (running)`：服务正在运行。
- `active (exited)`：启动任务执行成功后退出，常见于 oneshot service。
- `inactive (dead)`：服务当前没有运行。
- `failed`：服务启动或运行失败。

### **3.4 查看所有 Service**

```shell
# 查看当前加载的 service units
systemctl list-units --type=service

# 查看所有已安装的 service unit 文件
systemctl list-unit-files --type=service

# 查看正在运行的 services
systemctl list-units --type=service --state=running

# 查看失败的 services
systemctl --failed
```

区别：

- `list-units`：查看 systemd 当前加载的 Unit 状态。
- `list-unit-files`：查看磁盘上安装的 Unit 文件及其 enable 状态。

## **4. Service Unit 文件**

systemd 通过 Unit 文件定义如何管理 Service。

通常文件以 `.service` 结尾。

例如：

```shell
/etc/systemd/system/myapp.service
```

一个简单的 Service Unit：

```
[Unit]
Description=My Python Application
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### **4.1** `[Unit]`

定义服务的基本信息和依赖关系。

```
[Unit]
Description=My Python Application
After=network.target
```

|参数|含义|
|---|---|
|Description|服务描述|
|After|指定启动顺序|
|Requires|声明强依赖|
|Wants|声明弱依赖|

注意：

`After=network.target` 只控制启动顺序，不代表它会自动拉起 network.target。

### **4.2** `[Service]`

定义服务如何运行。

|参数|含义|
|---|---|
|Type|服务启动类型|
|User|运行服务的 Linux 用户|
|Group|运行服务的 Linux 用户组|
|WorkingDirectory|工作目录|
|ExecStart|启动命令|
|ExecStop|停止命令|
|Restart|服务退出后是否重启|
|Environment|环境变量|

例如：

```
[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure
```

### **4.3 常见 Type**

|Type|含义|
|---|---|
|`simple`|启动 ExecStart 指定的进程后视为启动完成|
|`exec`|ExecStart 指定的程序成功执行后视为启动完成|
|`forking`|主进程启动后 fork 到后台，常用于传统 daemon|
|`oneshot`|执行一次任务，完成后退出|
|`notify`|服务通过 systemd 通知启动完成|

例如：

```
[Service]
Type=oneshot
ExecStart=/usr/bin/echo "Hello"
```

这是一个执行一次就结束的任务，不是持续运行的服务。

### **4.4** `[Install]`

定义服务如何被 enable。
`WantedBy` 表示：
> 当指定的 target 被启动时，希望这个 service 也被启动。

```
[Install]
WantedBy=multi-user.target
```

`multi-user.target` 通常代表多用户、非图形界面的系统运行状态。

`WantedBy` 定义 enable 时应将这个 Unit 挂接到哪个 Target。

## **5. 如何创建自己的 Linux Service？**

假设你有一个 Python 程序：

```
/opt/myapp/app.py
```

希望系统启动时自动运行。

**Step 1：创建 Unit 文件**

```
sudo vim /etc/systemd/system/myapp.service
```

写入：

```
[Unit]
Description=My Python App
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/python3 /opt/myapp/app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

**Step 2：让 systemd 重新加载 Unit 文件**

```shell
sudo systemctl daemon-reload
```

因为 systemd 需要重新读取修改后的配置。

**Step 3：启动服务**

```shell
sudo systemctl start myapp
```

**Step 4：设置开机自动启动**

```shell
sudo systemctl enable myapp
```

**Step 5：检查状态**

```shell
sudo systemctl status myapp
```

修改 Unit 文件后，一般需要执行：

```shell
sudo systemctl daemon-reload
sudo systemctl restart myapp
```

注意：`daemon-reload` 是重新加载 systemd 的 Unit 配置，不是重启 systemd，也不等于重新加载应用程序自己的配置。

## **6. Linux Service 日志排查：journalctl**

systemd 通常通过 `systemd-journald` 收集系统和 Service 日志。

最常用的命令：

```
# 查看某个 Service 的日志
journalctl -u nginx

# 查看最近的日志
journalctl -u nginx -n 100

# 实时跟踪日志
journalctl -u nginx -f

# 查看本次启动以来的日志
journalctl -u nginx -b

# 查看错误级别及以上的日志
journalctl -u nginx -p err
```

### **Service 启动失败怎么排查？**

例如：

```shell
sudo systemctl status myapp
```

如果看到：

```
Active: failed
```

可以按下面顺序排查：

```shell
# 1. 查看详细状态
systemctl status myapp

# 2. 查看最近 100 行日志
journalctl -u myapp -n 100

# 3. 查看完整 Unit 配置
systemctl cat myapp

# 4. 检查 Python 程序是否能独立运行
/usr/bin/python3 /opt/myapp/app.py

# 5. 检查文件权限
ls -l /opt/myapp/app.py

# 6. 检查运行用户
id ubuntu
```

常见故障：

|问题|可能原因|
|---|---|
|`203/EXEC`|ExecStart 路径错误、文件不可执行或权限问题|
|`Permission denied`|用户权限不足|
|`No such file or directory`|文件或解释器不存在|
|服务不断重启|程序崩溃，且 Restart 策略触发|
|端口绑定失败|端口被其他进程占用|
|找不到环境变量|Service 环境与交互式 Shell 不同|

## **7. systemd 和 Linux Process 的关系**

Service 最终还是通过 Process 执行任务。

例如：

```shell
systemctl status nginx
```

看到：

```shell
Main PID: 1234 (nginx)
```

可以进一步查看：

```
ps -ef | grep nginx
```

查看某个 Service 的进程：

```
systemctl show nginx -p MainPID
```

查看 Service 对应的 cgroup：

```
systemd-cgls
```

这里要区分：

- PID：操作系统进程 ID。
    
- Job ID：Shell Job Control 的编号，例如 `%1`。
    
- Main PID：systemd 记录的 Service 主进程 PID。
    
- cgroup：Linux 用来组织和管理一组进程的机制，可用于资源控制和进程归属管理。
    

**Service 不等于 Process。** 一个 Service 可以包含多个 Process，systemd 可以通过 cgroup 管理属于该 Service 的进程组。

## **8. systemd、cron、nohup、bg/fg 的区别**

这些都是 Linux 后台任务相关的概念，但用途不同。

|工具|主要用途|适用场景|
|---|---|---|
|systemd|管理系统服务生命周期|长期运行的 Python App、Nginx|
|cron|定时执行任务|每天凌晨执行 ETL|
|nohup|忽略 SIGHUP，让命令在终端退出后继续运行|临时后台任务|
|`bg` / `fg`|当前 Shell 的 Job Control|暂停、恢复前后台任务|
|`&`|后台启动命令|临时执行命令|

例如：

**临时后台执行：**

```shell
python3 etl.py &
```

**终端退出后仍希望继续运行：**

```shell
nohup python3 etl.py > etl.log 2>&1 &
```

**长期运行并需要自动重启、开机启动：**

使用 systemd Service。

**每天凌晨执行：**

使用 cron 或 systemd Timer。

## **9. 面试高频问题**

**Q1. What is systemd?**

> systemd is an init system and service manager used by many modern Linux distributions. It manages system startup, services, dependencies, and background processes.

**Q2. What is the difference between systemctl start and enable?**

> `start` starts a service immediately, while `enable` configures the service to start automatically during boot. They are independent operations.

**Q3. How do you troubleshoot a failed service?**

> I first check `systemctl status` to understand the service state and error. Then I use `journalctl -u service_name` to inspect logs. I also verify the Unit configuration, executable path, permissions, environment variables, and port availability.

**Q4. What is a systemd Unit?**

> A Unit is a configuration and management object used by systemd. Examples include service, socket, timer, mount, and target units.

**Q5. What is the difference between a service and a process?**

> A service is a background application managed by a service manager, while a process is an executing instance of a program identified by a PID. One service can manage multiple processes.

## **10. 面试前命令速查表**

|目的|命令|
|---|---|
|启动服务|`systemctl start nginx`|
|停止服务|`systemctl stop nginx`|
|重启服务|`systemctl restart nginx`|
|重新加载配置|`systemctl reload nginx`|
|开机自动启动|`systemctl enable nginx`|
|取消开机启动|`systemctl disable nginx`|
|查看服务状态|`systemctl status nginx`|
|查看所有服务|`systemctl list-units --type=service`|
|查看失败服务|`systemctl --failed`|
|查看 Unit 文件|`systemctl cat nginx`|
|重新加载 Unit 配置|`systemctl daemon-reload`|
|查看服务日志|`journalctl -u nginx`|
|实时查看日志|`journalctl -u nginx -f`|
|查看进程|`ps -ef`|
|查看 Service 主 PID|`systemctl show nginx -p MainPID`|


提交答案

**最值得记住的主线：**

`systemd` 管理服务 → `systemctl` 操作服务 → `.service` 定义服务 → `Process` 实际执行 → `journalctl` 排查日志。

面试时如果能把这条链路讲清楚，再熟练使用 `status / start / stop / enable / journalctl`，就已经掌握了 Linux Service 的核心内容。
## **模块 11：其他值得了解的 Shell 知识**

你笔记中还有一些知识点不应该丢掉，但不需要和前面几个核心模块拥有相同的学习优先级。

### **11.1 Builtins、Functions、Aliases 和 Programs**

Shell 执行命令时，可能遇到四种不同类型：

|类型|含义|示例|
|---|---|---|
|Builtin|Shell 内置命令|`cd`、`echo`、`export`|
|Function|用户定义的函数|`myfunc()`|
|Alias|命令别名|`alias ll='ls -l'`|
|Program|外部可执行程序|`grep`、`sed`、`python`|

查看类型：

```
type cd
type grep
type ls
```

查看所有 Alias：

```
alias
```

创建 Alias：

```
alias ll='ls -la'
```

删除：

```
unalias ll
```

还可以定义函数覆盖某个命令：

```
cd() {
    echo "cd is disabled"
}
```

使用：

```
builtin cd /tmp
```

可以直接调用 Shell 原本的 `cd` builtin。

删除函数：

```
unset -f cd
```

面试了解即可，重点是知道 Shell 不一定直接执行 PATH 中的外部程序。

### **11.2 字符串处理**

Bash 自身也支持一些简单的字符串操作，不需要每次调用 `sed` 或 `awk`。

```
A="1234567890"
```

获取长度：

```
echo "${#A}"
```

截取：

```
echo "${A:2}"
echo "${A:2:3}"
```

替换：

```
echo "${A/234/432}"
echo "${A//234/432}"
```

区别：

- `/`：替换第一个匹配。
    
- `//`：替换全部匹配。
    

大小写转换：

```
C="AbCd"

echo "${C,}"
echo "${C,,}"
echo "${C^}"
echo "${C^^}"
```

|写法|含义|
|---|---|
|`${C,}`|首字符小写|
|`${C,,}`|全部小写|
|`${C^}`|首字符大写|
|`${C^^}`|全部大写|

### **11.3 rename**

你记录的：

```
rename -n 's/(.*)/new$1/' *
```

属于批量文件重命名。

`-n` 通常表示预览，不真正修改。

注意 Linux 不同发行版可能安装不同的 `rename` 实现，参数不完全一致。

实际使用前建议：

```
rename --version
```

### **11.4 PS1、PS2、PS4**

Bash Prompt 的配置：

|变量|含义|
|---|---|
|`PS1`|正常命令提示符|
|`PS2`|多行命令的续行提示符|
|`PS4`|`set -x` 调试时的提示符|

常用转义：

|写法|含义|
|---|---|
|`\u`|用户名|
|`\h`|主机名|
|`\H`|完整主机名|
|`\w`|当前完整目录|
|`\W`|当前目录名称|
|`\t`|当前时间|
|`\d`|当前日期|
|`\$`|普通用户显示 `$`，root 显示 `#`|

例如：

```
PS1='\u@\h:\w\$ '
```

这部分属于 Shell 日常使用知识，面试优先级较低。

# **二、结合荷兰招聘市场，哪些 Shell 知识最值得准备？**

这里我额外参考了近期荷兰的 Platform Engineer 和 Data Platform Engineer 招聘要求。

有几个值得关注的方向：

1. 荷兰的 Platform Engineer 职位经常将 Linux、Bash/Python scripting 与 Kubernetes、Terraform、CI/CD 放在一起要求。
    
    Capgemini+2
    
2. Data Platform Engineer 更关注平台本身的可靠性，以及 Airflow、Databricks 等数据平台的维护，而不仅仅是使用这些工具。
    
    Doghouse+1
    
3. 日志分析、自动化、Monitoring、Troubleshooting 都是很实际的工作能力。
    
    DataJobs+1
    

因此，我建议你的 Shell 学习优先级如下：

## **Shell 面试优先级**

**P0：必须熟练**

最高优先级

- Linux 文件权限和文件系统
    
- 环境变量、变量展开、引号
    
- if、for、while、case、functions
    
- stdout、stderr、pipe、redirect
    
- grep、awk、sed、find、xargs
    
- ps、top、kill、df、free
    
- Exit Code
    
- `set -euo pipefail`
    
- curl、HTTP API
    

**P1：应该掌握**

进阶

- subshell、source、IFS
    
- trap、signals、nohup
    
- Bash 数组、getopts
    
- sort、uniq、tee
    
- ShellCheck
    
- 日志分析与脚本错误处理
    

**P2：理解原理即可**

低优先级

- compgen
    
- Readline
    
- PS1 / PS2 / PS4
    
- Perl
    
- Prompt Escape
    
- Alias 与 Builtin 的特殊机制
    

# **三、建议额外练习的 6 道综合面试题**

这些题目比单独背诵 `grep -i`、`sed -i` 更有价值，因为它们考察的是能否把多个知识点组合起来解决实际问题。

## **题目 1：检查磁盘空间并告警**

**Question:**

Write a Bash script to check whether disk usage exceeds 80%.

参考答案：

```shell
#!/usr/bin/env bash

set -euo pipefail

THRESHOLD=80

usage=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

if (( usage > THRESHOLD )); then
    echo "WARNING: Disk usage is ${usage}%"
    exit 1
else
    echo "Disk usage is normal: ${usage}%"
fi
```

考察：

- Bash 变量
- 命令替换
- awk
- 数字比较
- Exit Code

## **题目 2：统计 Airflow 日志中的失败任务**

**Question:**

How would you find the number of failed tasks in Airflow logs?

```shell
grep -i "task failed" airflow.log | wc -l
```

如果需要查看最近 20 条：

```shell
grep -i "task failed" airflow.log | tail -20
```

考察：

- grep
- pipe
- wc
- tail

## **题目 3：查找占用空间最大的 10 个文件**

**Question:**

How would you identify the 10 largest files under `/var/log`?

```shell
find /var/log -type f -printf '%s %p\n' |
    sort -nr |
    head -10
```

这里：

- `find`：查找文件。
- `%s`：文件大小（bytes）。
- `%p`：文件路径。
- `sort -nr`：按数字降序排序。
- `head -10`：取前十条。

注意：`-printf` 是 GNU find 的功能，macOS 默认的 BSD find 不支持。

## **题目 4：批量检查服务是否健康**

**Question:**

You manage several services. How would you check whether their health endpoints are available?

```shell
#!/usr/bin/env bash

set -u

SERVICES=(
    "http://localhost:8080/health"
    "http://localhost:8081/health"
    "http://localhost:8082/health"
)

for url in "${SERVICES[@]}"; do
    if curl -fsS --max-time 5 "$url" >/dev/null; then
        echo "HEALTHY: $url"
    else
        echo "UNHEALTHY: $url"
    fi
done
```

考察：

- Bash 数组
    
- For Loop
    
- curl
    
- if
    
- Exit Code
    

## **题目 5：安全地执行部署脚本**

**Question:**

How would you write a deployment script that validates its arguments and handles failures?

```shell
#!/usr/bin/env bash

set -Eeuo pipefail

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <environment>"
    exit 2
fi

ENVIRONMENT="$1"

if [[ "$ENVIRONMENT" != "dev" &&
      "$ENVIRONMENT" != "prod" ]]; then
    echo "Invalid environment"
    exit 2
fi

deploy() {
    echo "Deploying to $ENVIRONMENT"

    # Deployment commands go here
}

trap 'echo "Deployment script exiting"' EXIT

deploy
```

考察：

- 参数检查
    
- if
    
- functions
    
- Exit Code
    
- trap
    
- set -euo pipefail
    

## **题目 6：为什么这个脚本没有正确处理错误？**

**Question:**

What is wrong with this command?

```shell
cat missing.log | grep ERROR | wc -l
```

参考答案：

`cat` may fail because the file does not exist.

However, `wc -l` can still execute successfully and return exit code 0.

Therefore, the overall pipeline may appear successful.

解决：

```shell
set -o pipefail

cat missing.log | grep ERROR | wc -l
```

或者更简洁：

```shell
grep -c "ERROR" missing.log
```

# **四、Shell 在 Data Platform Engineer 实际工作中的应用**

我建议你不要孤立地学习 Linux 命令，而是把它们和你熟悉的数据平台技术联系起来。

|实际工作场景|Shell 知识|
|---|---|
|Airflow Scheduler 无法启动|`ps`、`systemctl`、`journalctl`、`grep`|
|Databricks API 调用失败|`curl`、环境变量、HTTP status|
|ETL 任务执行失败|Exit Code、stderr、日志分析|
|Worker 磁盘空间不足|`df`、`du`、`find`|
|Worker 内存不足|`free`、`top`、`ps`|
|批量处理数据文件|`find`、`xargs`、`awk`|
|CI/CD 部署失败|`set -euo pipefail`、`trap`、`bash -x`|
|自动化服务健康检查|`curl`、`if`、`functions`|
|Kubernetes 容器排查|`kubectl logs`、`kubectl exec`、`grep`|
|云环境配置|`export`、环境变量、权限控制|

例如，你现在使用的 Airflow、Databricks、dbt 和 Terraform 项目，可以分别练习：

**Airflow：**

```shell
ps aux | grep airflow
grep -i "error" scheduler.log | tail -20
df -h
```

**Databricks API：**

```shell
curl -fsS \
    -H "Authorization: Bearer $DATABRICKS_TOKEN" \
    "$DATABRICKS_HOST/api/2.0/clusters/list"
```

**Terraform：**

```shell
terraform fmt -check

terraform validate

terraform plan
```

**Docker：**

```shell
docker ps

docker logs --tail 100 airflow-scheduler

docker exec -it airflow-worker bash
```

# **五、最终学习路线与自测清单**

下面是我建议你真正掌握的能力标准。不是看过笔记就勾选，而是要能够不看答案独立完成。

**Shell 学习进度**

# **1****/****35**

**1****.** **Linux 基础**

解释 chmod 755 和 644

解释文件与目录的 r/w/x 权限

区分 df -h、df -i、du -sh

解释 Load Average 和 CPU Usage 的区别
CPU Usage 表示 CPU 实际有多少时间在执行任务。top看
Load Average 表示系统平均负载。uptime看

**问题：Load Average 很高，但 CPU Usage 很低，可能是什么原因？**
可能有大量进程处于不可中断睡眠状态（D state），例如等待磁盘 I/O 或网络存储响应。

检查磁盘、内存和进程资源
```shell
# 查看 CPU 使用率最高的进程
ps aux --sort=-%cpu | head -10

# 查看内存使用率最高的进程
ps aux --sort=-%mem | head -10

```


**2****.** **Shell 基础**

解释 Shell 和 Bash 的区别

解释单引号和双引号

解释 source 和 bash script.sh

解释 export 与普通变量

熟练使用数组和参数展开

| 写法            | 双引号内的行为                          |
| ------------- | -------------------------------- |
| `"${arr[@]}"` | 每个数组元素作为独立参数                     |
| `"${arr[*]}"` | 所有元素合并为一个字符串，使用第一个字符 `IFS` 作为分隔符 |

**3****.** **Bash 编程**

独立编写 if / elif / else

编写 for 和 while 循环

使用 case 处理选项

编写带局部变量的函数

使用 getopts 解析参数

**4****.** **输入输出**

解释 stdin、stdout、stderr

解释 >、>>、2>、2>&1

使用 pipe 组合多个命令

使用 tee 保存日志

解释 subshell 和 process substitution

**5****.** **文本处理**

使用 grep 搜索错误日志

使用 sed 替换和删除文本

使用 awk 提取和统计字段

使用 find 查找文件

组合 sort、uniq、xargs 完成日志分析

**6****.** **进程管理**

使用 ps 和 top 排查进程

解释 SIGTERM 和 SIGKILL

使用 jobs、fg、bg 和 wait

使用 nohup 运行后台任务

使用 trap 清理临时资源

**7****.** **可靠性与 API**

解释 Exit Code

正确使用 set -euo pipefail

使用 bash -n 和 bash -x 调试

使用 ShellCheck 检查脚本

使用 curl 调用 API 和处理超时、重试