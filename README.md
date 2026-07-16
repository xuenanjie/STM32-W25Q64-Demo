# STM32 软件SPI驱动W25Q64 Flash存储工程
## 项目简介
基于STM32F103裸机C开发，使用GPIO模拟SPI时序驱动W25Q64 Flash，不占用硬件SPI外设；分层驱动架构，底层时序与上层业务解耦，可快速移植至其他Cortex-M单片机。
## 核心功能
1. 软件模拟SPI模式0完整时序，独立封装底层读写函数
2. W25Q64全功能驱动：读取设备ID、扇区擦除、页写入、连续多段数据读写
3. 数据校验机制，防止Flash写入出错
4. 简易日志分区管理，均衡擦写寿命，降低Flash损耗
5. UART串口实时打印运行日志，调试直观
## 技术栈
STM32F103、GPIO模拟SPI、W25Q64 Flash、裸机C、UART串口通信
## 仓库地址
https://github.com/xuenanjie/STM32-W25Q64-Demo
