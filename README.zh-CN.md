![Hardware Canvas 硬件画布](banner.png)

[English](README.md) · **简体中文** · [反馈与建议](https://github.com/Kersan-Liang/hardware-canvas/issues)

Hardware Canvas 把设计需求、电路原理图和三维模型放在同一张无限画布上。用一句话向 AI 智能体描述想法，再把每个设计决定放在相关零件和图纸旁边，方便随时对照。

> **项目预览** · 当前仓库仅包含项目介绍和截图，源码尚未发布。

## 画布一览

以滑轨机械臂为例，下面展示项目全貌和三个局部视图。样图仅供参考，实际布局和操作方式可能有所不同。

<p align="center">
  <a href="./workspace.png"><img src="./workspace.png" alt="滑轨机械臂 · 集中视图" width="833"></a><br>
  <sub>滑轨机械臂 · 集中视图</sub>
</p>

<table>
  <tr>
    <td align="center" valign="top" width="25%">
      <a href="./01-requirements.png"><img src="./01-requirements.png" alt="01 需求对齐" width="100%"></a><br>
      <sub>需求对齐</sub>
    </td>
    <td align="center" valign="top" width="37.5%">
      <a href="./02-engineering.png"><img src="./02-engineering.png" alt="02 工程设计" width="100%"></a><br>
      <sub>工程设计</sub>
    </td>
    <td align="center" valign="top" width="37.5%">
      <a href="./03-simulation.png"><img src="./03-simulation.png" alt="03 机电仿真" width="100%"></a><br>
      <sub>机电仿真</sub>
    </td>
  </tr>
</table>

## 首批开源计划

| 组件 | 用途 |
| --- | --- |
| 需求对齐卡片 | 和 AI 智能体逐项澄清问题，记录双方确认的设计约束。 |
| 原理图卡片（Schematic） | 对照硬件结构查看相关电路图。 |
| 演示模型上传卡片 | 将三维模型放到画布上，对照初始需求评估方案。 |

## 你想用它设计什么？

欢迎[提交 Issue](https://github.com/Kersan-Liang/hardware-canvas/issues/new)，写下你想尝试的硬件项目、第一句提示词，以及最希望智能体先和你确认的设计问题。
