---
title: "Linux 文件与目录管理实验：硬链接、备份与数据清洗"
date: 2026-10-18T20:30:00+08:00
draft: false
summary: "在 Ubuntu 上练熟 mkdir/cp/mv/ln 和输出重定向：用 inode 与链接数证明硬链接和软链接的差别，用备份目录验证 cp -r 的实际行为，最后用 awk + sort 把原始成绩表清洗成一份可用的高分名单。"
categories: ["Linux 实验"]
tags: ["Linux", "文件管理", "硬链接", "Shell", "awk"]
---

这篇是「Linux 基础及应用」第一次文件管理实验的记录。实验内容不复杂，但有几个点光看讲义很难记住：硬链接到底是不是复制、`cp -r` 复制的到底是目录本身还是目录里面的东西、重定向和管道差在哪。下面按我实际敲过的顺序写一遍，命令和输出都是真的跑过的。

## 一、实验目的

- 熟练使用 `mkdir`、`touch`、`cp`、`mv`、`rm`、`ln` 完成日常文件操作
- 通过 `inode` 和链接数理解硬链接与软链接的本质区别
- 掌握输出重定向 `>`、`>>` 与管道 `|` 的用法
- 学会用 `awk`、`sort`、`uniq` 对原始数据做一次简单清洗

## 二、实验环境

- 系统：Ubuntu 26.04 LTS（WSL2）
- Shell：bash
- 工作目录：`~/file_experiment`

## 三、实验步骤与结果

### 1. 建立目录结构

```bash
cd ~
mkdir -p file_experiment/{dir1,dir2,dir3}
cd file_experiment
```

`mkdir -p` 的好处是一次能建多层，目录已存在也不会报错。

接着往各目录里放文件，并记录一开始的目录树：

```bash
echo "hello dir1" > dir1/file1.txt
echo "this is file2 in dir1" > dir1/file2.txt
echo "this is file2 in dir2" > dir2/file2.txt
echo "Error: test log" > dir3/error.log
ls -liR
```

`ls -li` 里的 `-i` 是关键，它会打印 inode 号。后面判断硬链接就靠这个数字。

### 2. 硬链接与软链接的区别

```bash
cd dir1
ln file1.txt hard_link_file1      # 硬链接
ln -s file1.txt soft_link_file1   # 软链接
ls -li
```

输出是这样的：

```text
44927 -rw-r--r-- 2 lokix lokix 12 file1.txt
44932 -rw-r--r-- 1 lokix lokix 14 file2.txt
44927 -rw-r--r-- 2 lokix lokix 12 hard_link_file1
86291 lrwxrwxrwx 1 lokix lokix  9 soft_link_file1 -> file1.txt
```

三条信息值得记住：

1. `file1.txt` 和 `hard_link_file1` 的 **inode 号都是 44927**，说明它们根本就是同一份数据，只是多了个名字；而 `soft_link_file1` 的 inode 是 86291，是一个独立的新文件。
2. 第二列是**链接数**：硬链接让链接数从 1 变成 2，软链接则是 1。
3. 软链接的权限位是 `lrwxrwxrwx`，大小只有 9 字节 —— 因为它存的只是目标路径 `file1.txt` 这 9 个字符，不是文件内容。

用 `stat` 看得更清楚：

```bash
stat -c '%i %h %s %F %n' file1.txt hard_link_file1 soft_link_file1
```

```text
44927 2 12 regular file file1.txt
44927 2 12 regular file hard_link_file1
86291 1  9 symbolic link soft_link_file1
```

结论：**硬链接是同一份数据的第二个名字，删掉其中一个不影响另一个；软链接是一个指向路径的快捷方式，目标文件删了它就成了断链。**

### 3. 备份与 `cp -r` 的行为

```bash
cd ~/file_experiment
cp student_scores.txt student_scores.txt.bak   # 改数据前先留一份
cp -r dir1 dir1_backup
```

备份完之后 `dir1_backup` 里是什么？

```text
dir1_backup/
├── dir1/
│   └── file1.txt
└── file1.txt
```

注意 `dir1_backup/file1.txt` 和 `dir1_backup/dir1/file1.txt` 同时存在，这是因为 `cp -r dir1 dir1_backup` 在 `dir1_backup` 已存在时，会把 `dir1` 整个目录**放进** `dir1_backup` 里面。想要"复制成另一个名字"，得写 `cp -r dir1 dir1_copy`（目标不存在时才会被当成新名字）。

这个坑我在实验里踩过一次，多出来的那层目录很容易让人以为备份错了。

### 4. 重定向与管道

```bash
# 覆盖写入
echo "Error: test log" > dir3/error.log

# 追加写入（不会清空原内容）
echo "Error: another log" >> dir3/error.log

# 把命令结果存成文件
ls -l > dirlist.txt

# 管道：前一个命令的输出直接当后一个的输入
awk '{print $9}' /home/lokix/lab/access.log | sort | uniq -c | sort -rn
```

`>` 会清空文件再写，`>>` 是追加，这两个写反过一次，把已经写好的日志清掉了。

## 四、数据清洗：从原始成绩表到高分名单

原始数据 `student_scores.txt` 格式不太规整（姓名 分数 性别 专业）：

```text
zhang3 85 Man CS
li4 92 feMan Geomatics
wang5 78 Man GEOLOGY
o6 65 feMan Surveying
gao9 99 Man Linux
wang5 78 Man GEOLOGY
wang5 78 Man GEOLOGY
wang5 78 Man GEOLOGY
gao9 99 Man Linux
gao9 99 Man Linux
gao9 99 Man Linux
chen8 95 Female CS
huang9 70 Female ComputerScience
lin10 82 Female Geology
```

第一步，筛出 85 分及以上的：

```bash
awk '$2 >= 85' student_scores.txt > high_scores.txt
```

第二步，发现有重复行：

```bash
sort student_scores.txt | uniq -d
```

```text
gao9 99 Man Linux
wang5 78 Man GEOLOGY
```

第三步，去重后再输出：

```bash
awk '$2 >= 90' student_scores.txt | sort -u
```

```text
chen8 95 Female CS
gao9 99 Man Linux
li4 92 feMan Geomatics
```

到这里名单就能用了。但按专业统计平均分时又冒出一个问题：

```bash
awk '{sum[$4]+=$2; cnt[$4]++} END {for (m in sum) printf "%-18s %d 人  平均 %.2f\n", m, cnt[m], sum[m]/cnt[m]}' student_scores.txt | sort
```

```text
CS                 2 人  平均 90.00
ComputerScience    1 人  平均 70.00
GEOLOGY            4 人  平均 78.00
Geology            1 人  平均 82.00
Geomatics          1 人  平均 92.00
Linux              4 人  平均 99.00
Surveying          1 人  平均 65.00
```

同一个地质专业被拆成了 `GEOLOGY`（4 人）和 `Geology`（1 人）两组，`CS` 和 `ComputerScience` 也是同一个专业的不同写法。这是录入时不统一大小写造成的，用 `toupper()` 归一化就能解决：

```bash
awk '{m=toupper($4); sum[m]+=$2; cnt[m]++} END {for (x in sum) printf "%-18s %d 人  平均 %.2f\n", x, cnt[x], sum[x]/cnt[x]}' student_scores.txt | sort
```

清洗数据之前先看一眼有没有这种"大小写不一致、空格不一致、全半角不一致"，能省掉后面很多莫名其妙的统计错误。

## 五、遇到的问题

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `ln` 之后以为文件被复制了一份，占了双倍空间 | 硬链接不占额外数据块 | 用 `ls -li` 看 inode 是否相同 |
| `cp -r dir1 dir1_backup` 多出一层目录 | 目标目录已存在 | 目标写成不存在的名字，或改用 `cp -r dir1/. dir1_backup/` |
| 统计结果里专业被拆成好几组 | 大小写不统一 | `toupper()` / `tolower()` 归一化 |
| `>` 把原文件清空了 | `>` 是覆盖 | 需要保留原内容就用 `>>` |

## 六、总结

这次实验真正记住的其实就三件事：**inode 是文件的身份证**，硬链接和软链接的区别看它一眼就能分清；**`cp -r` 的结果取决于目标存不存在**；**数据清洗前先做一致性检查**，比事后 debug 划算得多。

下一篇会接着用 `awk` 处理 `access.log` 这种半结构化的日志，那里面字段的位置还会变，比成绩表更麻烦。
