+++
date = 2026-12-20
title = "GDB调试技巧"
description = ""
slug = ""
authors = []
tags = ["GDB"]
series = ["工具"]
featuredImage = "assets/cover.png"
toc = true
+++

## 1 断点
### 1.1 条件断点
满足条件时暂停程序。
```shell
b 位置 if 条件 
```
可以在满足条件时，停在某位置，适用场景：循环、递归。

### 1.2 忽略计数断点
该断点可以指定忽略N次断点。
```shell
ignore 断点号 N
```

适用场景，明确知道需要在多少次调用时暂停。
模拟tcp三次握手过程中，指向看第三次握手：```ignore xx 2```。

## 2 反向执行与过程记录
`GDB`过程记录有两种模式：`full` 和 `btrace`。

full模式：记录内存、寄存器、指令变化，能看变量信息，信息全。
btrace模式：只记录执行过的指令，消耗低。

开启方式：
```shell
# 默认开启full模式
record [full]

# 开启btrace模式
record btrace
```

查看记录信息：
```
info record
```

关闭记录过程：
```
record stop
```

只有开启了过程记录才可以反向执行。

与正向执行对比：

| 正向命令 | 正向简写 | 反向命令 | 反向简写 |
|---|---|---|---|
| `continue` | `c` | `reverse-continue` | `rc` |
| `step` | `s` | `reverse-step` | `rs` |
| `next` | `n` | `reverse-next` | `rn` |
| `stepi` | `si` | `reverse-stepi` | `rsi` |
| `nexti` | `ni` | `reverse-nexti` | `rni` |
| `finish` | `fin` | `reverse-finish` | `rfin` |


## 3 堆栈调用
堆栈调用用于查看整个调用栈。

```shell
(gdb) bt
#0  compute (x=5) at test.c:5
#1  0x0000555555555182 in main () at test.c:12
(gdb) where
#0  compute (x=5) at test.c:5
#1  0x0000555555555182 in main () at test.c:12
```

堆栈调用与 `catch throw` 搭配最佳。
主要用于看什么地方段错误，什么地方抛异常，以及局部变量。

如果需要切换栈帧可以使用：
```shell
# 向上切换N层
up [N]
# 向下切换N层
down [N]
# 切换到指定层
frame N
```

## 4 多线程
### 4.1 线程信息与切换
查看当前线程信息：
```shell
info threads
```
其中带星号的就是当前调试线程。

打印所有栈帧调用信息：
```shell
thread apply all bt
```

也可以指定切换到N号线程：
```shell
thread N
```

但不调试某线程时让其他线程停下来，这是一个设置，可以写进`~/.gdbinit`。
```shell
set scheduler-locking step
```

断点在多线成中的应用，
在指定线程，指定位置打断点：
```shell
b 位置 thread 线程号
```

### 4.2 死锁调试


对于C++锁，可以直接打印锁这个对象，会显示onwer这个字段，表示锁所属的线程号：
```shell
p 锁对象名
```

对于pthread的锁，可以这样打印：
```shell
p 锁.__data.__owner
```

然后根据具体业务与堆栈调用逐步调试。

## 5 其他技巧
**<kbd>ctrl</kbd> + <kbd>c</kbd> 后还能继续**
当不确定是否死循环时可以直接中断掉程序，很多人认为<kbd>ctrl</kbd> + <kbd>c</kbd> 后就结束了，但是gdb会先收到中断，处理是暂停程序。


**p打印**
设置默认打印N个元素：
```shell
set print element N
```

打印N个元素
```shell
p array@10
```

十六进制打印：
```shell
p/x 变量
```
打印类型信息：
```shell
ptype 对象
```

**添加代码验证数据**
这个方式适合大量数据验证。

```shell
vector<int> vec = func(); # 预期结果是数组内容对应下标

#ifdef DEBUG_TEST
int i = 0;
for(; i < vec.size(); ++i)
{
    if(vec[i] != i)
    {
        int x = 0;
    }
}
#endif
```
断点可以打到`int x = 0`这一行。

记得后续删除或者去掉 `DEBUG_TEST` 定义。

**tui窗口**
开启窗口默认是源码窗口：
```shell
tui enable [src/asm/regs]
tui disable
```

也可以打开其他窗口：
```shell
layout src  # 等于 tui enable
layout asm
layout regs
layout split  # 同时开启源码和汇编窗口
```

切换聚焦窗口（便于上下滚动）：
```shell
focus [src/asm/regs]
```

**修改变量值**
适用于不想改代码，临时修改：
```shell
var set 变量 = 值
```
