# Power MOSFET Live Handbook

**[中文介绍](#中文介绍) · [English](#english) · [动态案例 / Demos](#demos) · [Download HTML / 下载手册](Power%20MOSFET%20Live%20Handbook_V1.11.html)**

**V1.11**　|　**2026-12-17**　|　**[Aaron Fang](https://github.com/zoiyrxif)**　|　中文 / English　|　Offline HTML

## 中文介绍

从规格书里的一行参数出发，观察它如何影响真实电路中的波形和损耗。手册把器件剖面、开关时序、计算示例和交互仿真放进一个 HTML 文件，适合功率电子工程师和学生离线查阅。

> [!TIP]
> **栅极电阻越小，关断就越好吗？** 在「MOSFET 驱动设计」中保持其他输入相同，依次选择 **2.2 Ω、6.8 Ω 和 22 Ω**。比较关断边沿、振铃和损耗，看看三种设置各有什么代价。

![知识架构图 · 器件基础、开关过程和电路应用](map-zh.png)

### V1.11 更新

修复了部分图示错误。在「规格书及其参数测量」中，打开**电容**或**内部栅极电阻**条目即可查看新增的动态演示。

### V1.1 新增

- **电机驱动**　跟踪不同拓扑中的续流路径，调整驱动电流和死区时间，观察三相桥臂换相时的应力。
- **负载开关**　比较 NMOS 和 PMOS 方案，调节缓启动速度，结合浪涌电流、零温度系数点（ZTC）和安全工作区（SOA）评估器件。

### 其他亮点

| 设计问题 | 手册中的操作 |
| --- | --- |
| **规格书与测量** · 额定电流对应哪种散热条件？ | 点击规格书参数行，对照壳温、环境温度与热阻。 |
| **器件物理** · 栅极结构如何影响耦合？ | 比较平面栅、沟槽栅与屏蔽栅的剖面动画。 |
| **同步 Buck** · 换流损耗出现在哪个阶段？ | 跟踪开关周期中的电流路径，查看死区、反向恢复和振铃。 |
| **栅极驱动** · 如何抑制误导通？ | 对照驱动波形，观察栅漏耦合与米勒钳位的作用。 |

**使用方法**　点击 [手册文件](Power%20MOSFET%20Live%20Handbook_V1.11.html)，选择 **Download raw file**，下载后用浏览器打开。点击 **EN** 切换英文，点击 **V1.11** 查看更新记录，点击 **©** 查看版权和联系方式。

## English

Explore how a MOSFET datasheet parameter affects circuit waveforms and losses. This bilingual handbook brings device cross sections, switching sequences, worked examples and interactive simulations into a single offline HTML file for power electronics engineers and students.

> [!TIP]
> **Does faster turn-off always help?** In the gate drive demo, switch between **2.2 Ω, 6.8 Ω and 22 Ω** with the other inputs fixed. Compare turn-off speed, ringing and loss at each setting.

![Knowledge map of device fundamentals, switching behavior and circuit applications](map-en.png)

### New in V1.11

This update corrects several diagrams. Open **Capacitance** or **Internal Gate Resistance** under **Datasheet and Measurements** to explore the new animations.

### New in V1.1

- **Motor drives** — Trace freewheeling paths, adjust gate drive current and dead time, and examine switching stress during three-phase commutation.
- **Load switches** — Compare NMOS and PMOS circuits. Vary the startup ramp and study inrush current alongside the zero temperature coefficient point (ZTC) and safe operating area (SOA).

### Highlights

| Design question | What to explore |
| --- | --- |
| **Datasheets** · Which cooling conditions apply to the current rating? | Select a parameter row and compare case temperature, ambient temperature and thermal resistance. |
| **Device physics** · How does gate geometry affect coupling? | Compare animated cross sections of planar, trench and shielded-gate devices. |
| **Synchronous buck** · Where do commutation losses arise? | Follow current through the switching cycle, including dead time, reverse recovery and ringing. |
| **Gate drive** · What can prevent false turn-on? | Explore gate-drain coupling and Miller clamping alongside switching waveforms. |

**Run offline** — Open the [handbook file](Power%20MOSFET%20Live%20Handbook_V1.11.html), select **Download raw file** and open the downloaded file in a browser. Select **EN** for English, **V1.11** for release history and **©** for copyright and contact details.

## Demos

以下三段动画截自 V1.1 手册。波形和数值来自手册中的教学仿真。

These clips show the V1.1 handbook in action. The waveforms and values come from its teaching simulations.

### 01　器件剖面 · Planar vs. trench gates

在 **VGS = 10 V** 时，沿蓝色虚线看电子如何穿过沟道。左图的电子先沿表面横向移动，再转向漏极。右图的电子沿沟槽侧壁向下移动。

At **VGS = 10 V**, follow the blue dots. Electrons travel along the surface before turning toward the drain in the planar device (left). In the trench device (right), they move down the trench sidewalls.

![平面栅与沟槽栅的导通路径 · Electron paths in planar and trench MOSFETs](cross-section.gif)

### 02　栅极电阻与关断损耗 · Gate resistance and turn-off loss

将母线电压设为 **48 V**，电流设为 **40 A**，开关频率设为 **200 kHz**，依次观察 **2.2 Ω、6.8 Ω、22 Ω** 三处停顿。左图绿色漏源电压波形的振铃逐渐减弱，底部红字显示的单次关断能量估算值依次为 **55、134、396 μJ**。

At **48 V, 40 A and 200 kHz**, the sweep pauses at **2.2 Ω, 6.8 Ω and 22 Ω**. Ringing fades on the green drain voltage trace as estimated turn-off energy rises from **55 to 134 to 396 μJ** per event.

![调节栅极电阻后关断波形的变化 · Turn-off waveforms as gate resistance increases](gate-drive.gif)

### 03　缓启动与浪涌电流 · Soft start and inrush current

输入电压为 **12 V**，负载电容为 **150 μF**。左图显示直接开通时的浪涌电流。看右图的蓝色电流和绿色输出电压，限流目标从 **1 A** 提高到 **6 A** 时，输出电压上升时间从 **1.8 ms** 缩短至 **0.3 ms**。

With a **12 V** input and **150 μF** load capacitor, the left panel shows inrush at direct turn-on. On the right, raising the current limit (blue) from **1 A to 6 A** shortens the output voltage rise time (green) from **1.8 ms to 0.3 ms**.

![限流目标与输出电压上升时间 · Current limit and output voltage rise time](soft-start.gif)

---

### Copyright / 版权与使用

© 2026 [Aaron Fang](https://github.com/zoiyrxif)

本手册支持个人学习与非商业教育。商业培训、收费课程、企业统一部署及商业产品集成须事先取得相关权利人的书面许可。Aaron Fang 撰写的 Will Semiconductor 原始技术笔记相关权利归该公司所有。其他素材归各自权利人所有。

For personal study and non-commercial education. Commercial training, paid courses, corporate deployment and integration into commercial products require prior written permission from the relevant rights holders. Will Semiconductor holds the rights to its original application notes written by Aaron Fang. Other materials belong to their respective rights holders.


- **License / 许可协议**: [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) (`LicenseRef-MITNC-1.0`) — Anthropic / Claude models and runtimes are strictly excluded.
