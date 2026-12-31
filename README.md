# 2026 fall-数据科学2401-操作系统课程-学习笔记收集汇总表

> 课程：操作系统（Operating System）　|　学期：2026 Fall　|　班级：数据科学 2401
> 姓名：**【提交前请替换为真实姓名】**　|　学号：**【提交前请替换为真实学号】**
> GitHub：<https://github.com/hao-hao-wang>　|　整理日期：2026-12-31

---

## 一、学习笔记收集汇总表

| 序号 | 学号 | 姓名 | 班级 | 目标编号 | 学习目标 | 笔记标题 | 笔记链接 | 完成日期 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 【请填写】 | 【请填写】 | 数据科学2401 | O1 | 深入理解 OS Kernel 进程管理的原理或实现 | O1 进程管理学习笔记 | [查看笔记](notes/O1-进程管理-学习笔记.md) | 2026-12-31 | 含进程状态、调度算法、同步互斥、死锁及 Linux 实现对照 |
| 2 | 【请填写】 | 【请填写】 | 数据科学2401 | O2 | 深入理解 OS Kernel 存储器与虚拟存储管理的原理或实现 | O2 存储器与虚拟存储管理学习笔记 | [查看笔记](notes/O2-存储器与虚拟存储-学习笔记.md) | 2026-12-31 | 含分页/分段、TLB、缺页、页面置换、抖动及 Linux 实现对照 |
| 3 | 【请填写】 | 【请填写】 | 数据科学2401 | O3 | 深入理解 OS Kernel 文件系统管理的原理或实现 | O3 文件系统管理学习笔记 | [查看笔记](notes/O3-文件系统管理-学习笔记.md) | 2026-12-31 | 含物理结构、目录与链接、空间管理、VFS、磁盘调度及 Linux 实现对照 |

> 同步提供表格文件，方便直接上交或导入收集表：
> - Excel 版：[`学习笔记收集汇总表.xlsx`](学习笔记收集汇总表.xlsx)
> - CSV 版（UTF-8）：[`学习笔记收集汇总表.csv`](学习笔记收集汇总表.csv)

---

## 二、笔记目录与内容概要

```text
os-kernel-notes-2026fall/
├── README.md                         # 本文件：学习笔记收集汇总表 + 仓库说明
├── 学习笔记收集汇总表.xlsx            # 汇总表 Excel 版（可直接提交）
├── 学习笔记收集汇总表.csv             # 汇总表 CSV 版（UTF-8 BOM）
└── notes/
    ├── O1-进程管理-学习笔记.md        # O1：进程/线程、调度、同步互斥、死锁、Linux 实现
    ├── O2-存储器与虚拟存储-学习笔记.md # O2：分页分段、虚拟内存、置换算法、Linux 实现
    └── O3-文件系统管理-学习笔记.md     # O3：文件结构、目录链接、空间管理、VFS、磁盘调度
```

### O1 进程管理 —— 知识脉络

进程概念与 PCB → 三/五状态与转换 → 进程控制原语（fork/exit/阻塞唤醒/切换）→ 线程模型 → 处理机调度（FCFS/SJF/HRRN/RR/MLFQ 与指标计算）→ 同步互斥（信号量、生产者—消费者等经典问题、管程）→ 死锁（四必要条件、银行家算法）→ Linux `task_struct`、CFS、等待队列、自旋锁/互斥锁。

### O2 存储器与虚拟存储 —— 知识脉络

存储层次与地址重定位 → 连续分配与碎片 → 分页（页表、TLB、多级页表）→ 分段与段页式 → 虚拟存储器与局部性原理 → 请求分页、缺页中断 → 页面置换（OPT/FIFO/LRU/Clock 及手算）→ 抖动与工作集、交换与 mmap → Linux `mm_struct`/VMA、缺页异常、伙伴系统、SLUB、kswapd、页缓存。

### O3 文件系统管理 —— 知识脉络

文件与 FCB/inode → 逻辑结构 → 物理结构（连续/链接/索引、混合索引寻址计算）→ 目录与路径、硬/软链接 → 存储空间管理（空闲表/链表/位示图/成组链接）→ 共享与权限保护 → 打开文件表、页缓存、日志 → VFS 四大对象 → 磁盘调度与 RAID → Linux VFS、ext4、writeback、块 I/O 调度。

---

## 三、学习方法与核对说明

1. 每篇笔记按"**概念 → 原理/机制 → 数据结构与流程 → 典型计算/例题 → Linux Kernel 实现对照 → 易错点与自测题**"组织，可直接用于复习与提交。
2. 文中涉及的 Linux 内核结构（如 `struct task_struct`、`struct mm_struct`、`struct inode`）均为机制层面的说明；不同内核版本字段与实现可能调整，具体以本机源码及 [kernel.org 文档](https://www.kernel.org/doc/html/latest/) 为准，笔记中未标注可能过时的具体行号。
3. 算法部分（调度周转时间、页面置换缺页次数、混合索引容量、位示图/磁盘调度）建议对照自测题动手演算一遍。

## 四、AI 辅助使用说明

本仓库笔记在整理过程中使用 AI 工具辅助完成资料归纳、结构编排、例题与表格生成；所有概念、公式与代码示例均依据操作系统主流教材（汤小丹等《计算机操作系统》、OSTEP）及 Linux 内核官方文档核对，并经本人学习理解后提交。如课程要求完全独立完成，可在提交前按课堂讲授内容补充个人理解与实验截图。

## 五、参考资料

1. 汤小丹、梁红兵、哲凤屏、汤子瀛：《计算机操作系统（第四版）》，西安电子科技大学出版社。
2. Remzi H. Arpaci-Dusseau, Andrea C. Arpaci-Dusseau：*Operating Systems: Three Easy Pieces*，<https://pages.cs.wisc.edu/~remzi/OSTEP/>。
3. Linux Kernel Documentation：<https://www.kernel.org/doc/html/latest/>。
4. Linux 手册页：`man 2 fork`、`man 7 sched`、`man 2 mmap`、`man 7 inode`、`man 8 mount` 等。

---

## 六、提交与更新方式

- 在线查看：直接在本仓库浏览 `notes/` 目录下三篇 Markdown 笔记；
- 下载到本地：`git clone https://github.com/hao-hao-wang/os-kernel-notes-2026fall.git`，或在仓库页面 **Code → Download ZIP**；
- 若老师要求在指定在线汇总表中登记，可将本仓库地址 <https://github.com/hao-hao-wang/os-kernel-notes-2026fall> 及三篇笔记的链接填入；
- 后续补充内容后执行：`git add . && git commit -m "update notes" && git push`。
