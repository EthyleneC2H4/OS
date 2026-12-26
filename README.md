# x86 操作系统实验

**从引导扇区到读者与写者**　2023 春季 · x86 汇编 · C · C++

[引导加载](Lab1/LAB1/) · [磁盘镜像](Lab2/LAB2/Lab2/) · [终端](Lab3/LAB3/kernel/) · [进程同步](Lab4/LAB4/src/kernel/)

四次实验逐步把关注点从机器启动转向内核如何管理输入输出与共享资源。每次实验都保留独立的目录和工具链配置。

## 源码阅读路线

| 实验 | 先打开 | 再追踪 |
| --- | --- | --- |
| 01 · 引导 | [boot.asm](Lab1/LAB1/t2/boot.asm) | [loader.asm](Lab1/LAB1/t2/loader.asm) 如何接手 |
| 02 · 文件系统 | [main.cpp](Lab2/LAB2/Lab2/main.cpp) | [my_print.asm](Lab2/LAB2/Lab2/my_print.asm) 如何输出目录与文件 |
| 03 · 键盘输入 | [keyboard.c](Lab3/LAB3/kernel/keyboard.c) | [tty.c](Lab3/LAB3/kernel/tty.c) 与 [console.c](Lab3/LAB3/kernel/console.c) 如何分工 |
| 04 · 读写同步 | [main.c](Lab4/LAB4/src/kernel/main.c) | [proc.c](Lab4/LAB4/src/kernel/proc.c) 如何调度进程 |

## 构建前先确认工具链

镜像使用 32 位 x86 目标。第二次实验需要 NASM 和支持 `-m32` 的 C++ 编译器，后续内核实验还需要 GCC、GNU ld 与 Bochs。可以先预览构建命令。

```bash
make -C Lab2/LAB2/Lab2 -n Main
make -C Lab4/LAB4/src -n everything
```

[Lab 2 Makefile](Lab2/LAB2/Lab2/makefile) · [Lab 3 Makefile](Lab3/LAB3/Makefile) · [Lab 4 Makefile](Lab4/LAB4/src/Makefile) · [Bochs 配置](Lab4/LAB4/src/bochsrc)

运行模拟器前请核对本机路径，并为磁盘镜像保留一份可恢复的副本。
