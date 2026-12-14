# STM32 固件复现说明

第一阶段归档范围为赛题分析、技术方案和硬件选型。后续将固件工程放在 `software/linetrack_car/`，保留 `Core/`、`Drivers/`、`cmake/`、工程预设、启动文件、链接脚本和 CubeMX 的 `.ioc` 配置。

## 开发环境

| 工具或依赖 | 项目使用版本 |
| --- | --- |
| 主控与时钟 | STM32F103C8T6，72 MHz |
| 固件库 | STM32Cube FW_F1 V1.8.7，含 HAL 与 CMSIS |
| 构建工具 | CMake 4.4.3 和 Ninja 1.13.2 |
| 交叉编译工具 | GNU Tools for STM32 15.3.1 |

## 工程归档后的编译与烧录

1. 在 STM32CubeIDE for Visual Studio Code 中打开 `software/linetrack_car/`。使用已加载上述工具链的终端。
2. 进入包含 `CMakePresets.json` 的目录，依次运行以下命令。

```sh
cmake --preset Debug
cmake --build --preset Debug
```

3. 确认生成 `build/Debug/linetrack_car.elf`。将车轮架空，通过 ST-Link V2 连接 SWD，用 STM32CubeProgrammer 下载该文件并校验。
4. 记录实际烧录的提交版本、构建配置与测试条件，将测试结果归档到 [test_data](../test_data/)。
