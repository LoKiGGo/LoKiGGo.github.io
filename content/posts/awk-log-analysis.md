---
title: "用 awk 做日志统计：access.log 里的十个实战场景"
date: 2026-11-08T21:10:00+08:00
draft: false
summary: "拿一份 12 行的 Nginx 访问日志练 awk：先踩一个字段错位的坑，再依次做出状态码分布、客户端 IP 排行、错误请求清单和热门路径统计，最后用 awk 处理 CSV 服务器清单、成绩分组统计，并写一个自定义函数。"
categories: ["Linux 实验"]
tags: ["awk", "Shell", "日志分析", "文本处理"]
---

`awk` 是这学期我觉得最值回票价的命令。它不像 `grep` 只能筛行、不像 `sed` 只能替换，而是自带"按字段处理 + 累加统计 + 格式化输出"三件套。这篇用 `~/lab` 下的真实文件走一遍，重点是记录我踩过的那个坑。

## 一、先看数据长什么样

`~/lab/access.log` 是一段 Nginx 风格的访问日志，一共 12 行：

```text
192.168.1.10 - - [10/Oct/2024:13:55:36] "GET /index.html HTTP/1.1" 200 1043
10.0.0.5 - - [10/Oct/2024:13:55:40] "POST /login HTTP/1.1" 302 0
192.168.1.10 - - [10/Oct/2024:13:56:01] "GET /images/logo.png HTTP/1.1" 200 5678
172.16.0.8 - - [10/Oct/2024:13:56:15] "GET /admin HTTP/1.1" 403 289
192.168.1.22 - - [10/Oct/2024:13:57:02] "GET /nonexist HTTP/1.1" 404 196
172.16.0.8 - - [10/Oct/2024:13:57:20] "DELETE /api/user/1 HTTP/1.1" 500 0
```

标准格式是 `客户端IP - - [时间] "请求行" 状态码 响应字节数`。`awk` 默认按空格切分字段，于是第一个字段是 IP、第四个是时间戳，这些都没问题。

## 二、第一个坑：状态码不在 `$9`

我第一反应是"数一下，状态码大概是第 9 个字段"，于是写了：

```bash
awk '{print $9}' access.log
```

输出是这样：

```text
1043
0
5678
```

全是响应字节数，一个状态码都没有。原因是**请求行被引号包着，但引号里面还有空格**，`"GET /index.html HTTP/1.1"` 被拆成了三个字段：

| 字段 | 内容 |
| --- | --- |
| `$1` | `192.168.1.10` |
| `$4` | `[10/Oct/2024:13:55:36]` |
| `$5` `$6` `$7` | `"GET`、`/index.html`、`HTTP/1.1"` |
| `$8` | `200`（状态码） |
| `$9` | `1043`（字节数） |

所以状态码其实是 `$8`。这批日志里请求行都是"方法 + 路径 + 协议"三个词，所以 `$8` 是稳定的；如果哪天请求行里出现别的东西，这个位置就会漂。**更稳的写法是用引号当分隔符**：

```bash
awk -F'"' '{print $3}' access.log | awk '{print $1}'
```

先用 `"` 切，第 3 段就是 ` 200 1043`，再取第一个词就是状态码。日志字段位置一旦会变，就别死记数字。

## 三、状态码分布

既然 `$8` 在这份文件里可靠，就先按它统计：

```bash
awk '{print $8}' access.log | sort | uniq -c | sort -rn
```

```text
      6 200
      2 404
      2 403
      1 500
      1 302
```

12 条请求里 6 条成功（200），这是一个很粗的健康度指标。现实中如果 5xx 占比超过 1%，就该去查服务端了。

## 四、谁在访问：按 IP 排行

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn
```

```text
      4 192.168.1.10
      3 172.16.0.8
      3 10.0.0.5
      2 192.168.1.22
```

`sort | uniq -c | sort -rn` 这个三连是统计类需求的万能组合：排序让相同行相邻 → `uniq -c` 计数 → 按次数倒序。`uniq` 只认相邻的重复行，少了第一个 `sort` 就完全不准，这一点坑过很多人。

## 五、把 4xx / 5xx 单独挑出来

```bash
awk '$8 >= 400 {print $1, $6, $8}' access.log
```

```text
172.16.0.8 /admin 403
192.168.1.22 /nonexist 404
172.16.0.8 /api/user/1 500
192.168.1.22 /admin 403
192.168.1.10 /images/logo.png 404
```

这里能看出两件事：`172.16.0.8` 反复访问 `/admin` 拿到 403，像是在扫后台；`/api/user/1` 的 `DELETE` 请求返回了 500，说明服务端处理删除时出错了。日志分析的价值就在这个"看现象找线索"的过程。

## 六、访问最多的路径

路径在请求行的中间，直接取字段不可靠，所以用 `"` 切段后再按空格取第二个词：

```bash
awk -F'"' '{split($2, a, " "); print a[2]}' access.log | sort | uniq -c | sort -rn
```

```text
      3 /index.html
      2 /images/logo.png
      2 /admin
      1 /report.pdf
      1 /nonexist
```

`split($2, a, " ")` 把 `GET /index.html HTTP/1.1` 拆进数组 `a`，`a[1]` 是方法、`a[2]` 是路径、`a[3]` 是协议。这是在 awk 里处理"复合字段"的标准手法。

## 七、CSV：筛出离线机器

`hosts.csv` 是逗号分隔的，`awk` 用 `-F,` 指定分隔符：

```text
web01,192.168.1.10,online,CPU:35%,MEM:62%
web02,192.168.1.11,online,CPU:78%,MEM:81%
db01,192.168.1.20,offline,CPU:0%,MEM:0%
cache01,192.168.1.30,online,CPU:12%,MEM:45%
web03,192.168.1.12,offline,CPU:0%,MEM:0%
```

```bash
awk -F, '$3 == "offline" {print $1, $2}' hosts.csv
```

```text
db01 192.168.1.20
web03 192.168.1.12
```

反过来想拿到在线机器名单：

```bash
awk -F, '$3 == "online" {print $1}' hosts.csv | paste -sd' '
```

```text
web01 web02 cache01
```

`paste -sd' '` 把多行合成一行，输出比竖排好看。注意 CSV 里的 `-F,` 只适合"值里不含逗号"的简单 CSV；真的 CSV 会有引号包裹的字段，那时候该用 `python3 -c` 或者专门的工具，别硬用 awk。

## 八、成绩表：分组统计

`grades.txt` 三列：姓名、等级、分数。

```text
xiaoming A 90
xiaohong A 98
xiaohei B 85
xiaofang B 79
xiaolei C 75
xiaoyu C 60
xiaowang C 71
```

按等级数人数：

```bash
awk '{count[$2]++} END {for (g in count) print g, count[g]}' grades.txt | sort
```

```text
A 2
B 2
C 3
```

求总人数和平均分：

```bash
awk '{s += $3; n++} END {printf "人数=%d 平均分=%.2f\n", n, s/n}' grades.txt
```

```text
人数=7 平均分=79.71
```

`END` 块在全部行处理完之后执行，所以累加器写在主块、输出写在 `END`，这是 awk 做统计的固定套路。`printf` 要记得写 `%.2f`，不然会输出一长串小数。

## 九、自定义函数

`max.awk` 里定义了一个求最大值的函数：

```awk
function max(v1, v2) {
    v1 > v2 ? var = v1 : var = v2
    return var
}
BEGIN { a = 3; b = 2; print "最大值是:", max(a, b) }
```

```bash
awk -f max.awk /dev/null
```

```text
最大值是: 3
```

`/dev/null` 是个空文件，可以把它当成"不需要输入文件时"的占位符。函数逻辑用的是三目运算符，一行就能比较赋值。

不过这个写法有个隐患：`var` 没有在参数列表里声明，它在 awk 里就是**全局变量**，多个地方同时用它就会互相污染。awk 的局部变量要靠"多写一个参数"来实现：

```awk
function max(v1, v2,    var) {   # 四个空格后面的是局部变量
    var = (v1 > v2) ? v1 : v2
    return var
}
```

这是 awk 一个很反直觉的设计，但记住了就不会写出串数据的 bug。

## 十、小结

这轮练下来，处理文本日志的固定流程基本清楚了：

1. 先 `head` 看几行，弄清每条记录是什么格式、分隔符是什么
2. 用 `awk -F` 指定分隔符，或者用 `'"'` 避开引号里的空格
3. `sort | uniq -c | sort -rn` 做频次统计
4. 累加类的需求交给 `END` 块和数组
5. 数字字段统一用 `printf` 控制格式

下一篇记录一下这套东西之外的另一步：怎么把这些学习笔记真正发布到网上——在 WSL 里用 Hugo 搭博客的全过程。
