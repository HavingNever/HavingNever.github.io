# 电路原理 · 公式实验与动画

《电路原理》（原书第 10 版）学习笔记。用公式实验理解数量关系，用物理量页面核对单位，再用原理动画观察微观过程。每个 HTML 文件内置样式和脚本，可以独立离线打开。

在线访问：<https://havingnever.github.io/>

## 页面

| 页面 | 内容 |
| --- | --- |
| [学习主页](index.html) | 按教材章节和小节浏览，所有章节默认折叠。可搜索知识点、图号或公式，也可按类型筛选 |
| [第 2 章综合实验](formulas/2-voltage-current-power.html) | 固定总能量 50 J，对照电压、电流和功率 |
| [电荷量与库仑](quantities/charge.html) · [能量与焦耳](quantities/energy.html) · [电流与安培](quantities/current.html) | 量符号、数值、单位、常用词头换算 |
| [式 2-1](formulas/2-01-charge.html) | 电荷量大小与电子数，区分大小和正负号 |
| [式 2-2](formulas/2-02-voltage.html) | V = W/Q，每库仑转移的能量 |
| [式 2-3](formulas/2-03-current.html) | I = Q/t，净电荷通过导线截面 |
| [电荷](components/symbols.html#charge) · [电压](components/symbols.html#voltage) · [电流](components/symbols.html#current) | 2.2–2.4 的物理量、符号与仪表接法，比较理想电压源和电流源 |
| [电压与伏特](quantities/voltage.html) · [电阻与电导](quantities/resistance.html) | 电压、电阻和电导的单位换算 |
| [式 2-4](formulas/2-04-conductance.html) | G = 1/R，双向换算、倍数与倒数曲线 |
| [固定电阻](components/fixed-resistors.html) · [可变电阻](components/variable-resistors.html) | 图 2-23 至 2-26 的外形、剖面和图 2-33 至 2-36 的接法、特性及传感器 |
| [工具](index.html#tools) · [色环电阻计算器](tools/resistor-colors.html) | 按四环或五环计算阻值、公差和范围，可把结果传入电导实验 |
| [基本电路](circuit-switches.html) · [机械开关](circuit-switches.html?part=b) · [晶体管开关](circuit-switches.html?part=c) | 2.6 电路的三个动画阶段。手动选择七种机械开关、NPN 或 NMOS，观察电流与灯泡 |
| [式 2-5、2-6](formulas/2-06-wire-resistance.html) | 圆导线截面积与电阻计算器，支持 AWG、英制和公制 |
| [地与参考电位](components/ground.html) | 图 2-47、2-48 的地符号、节点电压与回流路径 |
| [万用表接线练习](components/multimeter.html) · [数字表](components/multimeter.html#digital) · [模拟表](components/multimeter.html#analog) | 2.7 图 2-49 至 2-57，模拟接线与表笔反接、3½ 位分辨率和例 2-9 的指针读数 |
| [式 3-1 至 3-3](formulas/3-01-ohms-law.html) | 欧姆定律和电流随电压变化的图线 |
| [LTspice 仿真 · 例 3-1 / E03-01](ltspice/e03-01.html) | 图 3-3 的 LTspice 工程文件（`.op` 与 10–40 V 直流扫描）和交互动画，对照 2.13、6.38、8.51 mA |
| [LTspice 仿真 · 3.2 电流的计算 / E03-03](ltspice/e03-03.html) | 图 3-6 至 3-9 的电流计算与公制词头（`.op` 与 `.step` 220/330 Ω），串联电流表 / 并联电压表测量动画，对照 0.455 A、0.303 A |
| [式 4-1、4-3](formulas/4-03-power.html) | 电功率 P = W/t = VI，恒定直流下的累计能量 |
| [第 2 章](notes/chapter-02.html) · [Markdown](notes/chapter-02.md) | 电压、电流和电阻，物理量对照表与联动实验 |
| [第 3 章](notes/chapter-03.html) · [Markdown](notes/chapter-03.md) | 欧姆定律、单位换算和自测 |
| `atom-shells-bands.html` | 图 2-1 原子壳层与能带（原子电离、能带形成、同尺度带隙、电场与漂移、硅掺杂） |
| `hcl-ion-formation.html` | 图 2-7 正、负离子形成过程（HCl + H₂O → H₃O⁺ + Cl⁻） |
| `cu-zn-cell.html` | 图 2-10 铜锌电池（原电池、外电路电子流向、盐桥离子迁移） |

## 本地使用

直接用浏览器打开任意 HTML 文件即可；也可以在本目录运行 `python -m http.server 8000`，然后访问 <http://localhost:8000/>。

## 公式实验与笔记

- 图解放在 `components/`，独立工具放在 `tools/`。工具入口放在对应小节，用 `data-type="tools"`，公式实验也可加 `data-tool` 让同一条目同时出现在“工具”中。
- LTspice 工程放在 `ltspice/`，对应动画与下载页放在同一目录的英文 kebab-case HTML；首页条目用 `data-type="ltspice"`，筛选入口为 `index.html#ltspice`，条目也要有对应的 `data-numbers` 图号或例号。
- 用 `index.html#section-25` 定位 2.5 电阻，用 `formulas/2-04-conductance.html?ohms=4700` 传入以 Ω 为单位的正阻值。

- 目录用 `index.html#chapter-2` 定位章节。旧的分类链接会打开相应筛选，`index.html#demo` 会转到独立的综合实验页。
- 第 2 章末尾的综合实验固定总能量 50 J，拖动电荷量和时间，比较电压、电流和功率。各组输入代表独立实验，负载可以改变。
- 带时间轴的实验页面可以调参数、拖进度、变速、重播和恢复初值。用空格播放或暂停，R 从头播放。地址加 `?t=1` 可在第 1 秒暂停，加 `?t=1&play=1` 可继续播放。
- 图号和式号各自编号。新增实验用 `formulas/章号-两位式号-英文名.html`，注明教材位置、单位、条件和动画比例，提供一个可以反算的例题。
- 章节笔记用 `notes/chapter-XX.md` 记录，更新时同步同名 HTML 阅读页和相关链接。站点使用 `.nojekyll`，直接发布静态文件。

## 原理动画

- 2.6 的机械开关与晶体管入口会循环演示对应阶段。操作开关后保持手动状态，选择“自动演示”恢复播放。按住常开或常闭按钮，松手自动复位。图上的速度用于示意。

- 图 2-1 在 19 秒进入能带对比，24 秒切换到漂移演示。可选断开、正接、反接，或返回自动演示。实验区可切换氢的 1s 电子云，查看硅的温度曲线。图中仅带隙比较使用共同纵轴比例。
- 图 2-7 用 H₃O⁺ 表示水合质子。图 2-10 外电路的金色箭头表示常规电流，蓝色电子向相反方向漂移。

- 空格：播放 / 暂停；R：重播；1 / 2 / 3：切换阶段
- 点击阶段名称跳转，拖动时间轴定位，也可选中时间轴后用左右方向键微调。
- 手机默认聚焦当前阶段，可切换完整视图、全屏、重看本段，或展开要点与原理讲解。选择“循环本段”可反复播放当前阶段。
- 页面通过相对链接连接。离线浏览整个站点时保留各子目录和根目录的相对位置。
- 地址栏加 `?t=秒数` 可直接定位到某一时刻（例如 `cu-zn-cell.html?t=15`）
