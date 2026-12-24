# 操作系统实验

2023 春季 · Operating Systems · x86 汇编、C 与 C++

四次实验从引导程序开始，逐步进入磁盘文件访问、终端输入输出和进程同步。

| 实验 | 内容 | 代码入口 |
| --- | --- | --- |
| 1 | 观察引导扇区如何加载下一阶段程序 | [boot.asm](Lab1/LAB1/t2/boot.asm) · [loader.asm](Lab1/LAB1/t2/loader.asm) |
| 2 | 读取磁盘镜像，结合 C++ 和汇编输出目录与文件 | [main.cpp](Lab2/LAB2/Lab2/main.cpp) · [my_print.asm](Lab2/LAB2/Lab2/my_print.asm) |
| 3 | 跟踪按键如何传入终端并输出到控制台 | [keyboard.c](Lab3/LAB3/kernel/keyboard.c) · [tty.c](Lab3/LAB3/kernel/tty.c) |
| 4 | 观察读者和写者如何竞争共享资源 | [进程入口](Lab4/LAB4/src/kernel/main.c) · [调度逻辑](Lab4/LAB4/src/kernel/proc.c) |

实验保留了当时的工具链和模拟器配置。复现第四次实验时，请先阅读 [Makefile](Lab4/LAB4/src/Makefile) 和 [Bochs 配置](Lab4/LAB4/src/bochsrc)，按本机环境核对路径。
