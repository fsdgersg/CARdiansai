# 噜噜队的自主巡线与指令定位小车

第三届 E² 杯电子设计竞赛参赛仓库。小车沿白底红线自主行驶，在田字格内根据蓝牙指令完成定点停车和车身转向，再返回中心点待命。

| 基本信息 | 内容 |
| --- | --- |
| 赛题 | 控制类《自主巡线与指令定位小车》 |
| 组别 | 老生竞技组 |
| 第 1 周进展 | 团队已完成赛题分析、技术方案确定、硬件选型及采购 |
| 第 2 周进展 | 完成 STM32F103C8T6 的引脚分配，核对外设复用和开发板排针 |
| 定稿版本 | 开发中，预约测评前记录定稿标签或完整提交哈希 |

## 成员分工

| 姓名 | 学号 | GitHub 账号 | 第 1 周 | 第 2 周 |
| --- | --- | --- | --- | --- |
| 陈沛川（队长） | 公开版省略 | [@fsdgersg](https://github.com/fsdgersg) | [赛题分析和技术方案分析](docs/weekly_reports/陈沛川/2026-12-06_第01周_陈沛川.md) | [引脚分配](docs/weekly_reports/陈沛川/2026-12-13_第02周_陈沛川.md) |

## 仓库导航

| 目录 | 资料 |
| --- | --- |
| [hardware](hardware/) | [主要物料及选型依据](hardware/BOM.md)，后续补充原理图与结构资料 |
| [software](software/) | STM32 固件的开发环境、编译与烧录说明 |
| [test_data](test_data/) | 原始数据的记录方法与归档位置 |
| [docs/weekly_reports](docs/weekly_reports/) | [陈沛川的个人学习周报](docs/weekly_reports/陈沛川/) 和 [个人周报模板](docs/weekly_reports/个人学习周报模板.md) |
| [docs/design_report](docs/design_report/) | [LaTeX 源文件](docs/design_report/第三届E2杯_作品设计报告.tex)、[配图](docs/design_report/figures/) 和 [阶段稿 PDF](docs/design_report/第三届E2杯_作品设计报告.pdf) |

每位成员按本人实际分工填写周报，在每周日 22:00 前提交至 `docs/weekly_reports/姓名/`。文件名使用当周周日日期、周次和姓名。预约前按[定稿与预约自检清单](docs/定稿与预约自检清单.md)核对材料。

## 环境与复现

### 硬件

系统采用 12 V 供电。TB6612 四路驱动板分别驱动四台 MG310 电机，左前轮 A 和右前轮 D 的霍尔编码器提供两侧速度反馈。主控与驱动模块共地，使用 ST-Link V2 的 SWD 接口下载程序。接口分配见[硬件说明](hardware/README.md)。

### 固件

开发环境为 STM32CubeMX 和 STM32CubeIDE for Visual Studio Code。工程使用 STM32CubeF1 HAL、CMSIS、CMake、Ninja 和 GNU Tools for STM32。固件源码和实测日志尚未归档。[软件说明](software/README.md)列出了工程归档后的构建步骤。

### 设计报告

从仓库根目录运行两遍 XeLaTeX，第二遍用于更新图表编号和交叉引用。

```sh
cd docs/design_report
xelatex -halt-on-error 第三届E2杯_作品设计报告.tex
xelatex -halt-on-error 第三届E2杯_作品设计报告.tex
```

定稿时一并提交生成的 PDF、对应的 `.tex` 源文件和 `figures/` 目录。

## 外部资源与 AI 使用

工程采用 ST 的 [STM32CubeF1](https://github.com/STMicroelectronics/STM32CubeF1) 固件包。报告和周报沿用组委会提供的模板。团队使用 ChatGPT 和 Codex 辅助梳理赛题、比较硬件方案、开发与排查固件问题、整理记录和配置仓库。具体使用范围见设计报告第 7 节。
