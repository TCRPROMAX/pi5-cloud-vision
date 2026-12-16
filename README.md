# pi5-cloud-vision
Raspberry Pi 5 AI Vision System with Qwen and OpenCV
# 🚀 Pi5 Cloud Vision v1.0.0

一个基于树莓派 5 + IMX219 摄像头 + 通义千问
视觉大模型的实时物体识别与智能追踪项目。

通过 Codex 辅助开发，适合零基础新手学习和复现。

## ✨ 核心功能

- 实时物体识别与中文画框
- OpenCV 光流追踪
- 300 帧历史运动补偿
- 智能场景变化识别
- 鼠标框选与局部深度识别
- OCR 文字识别
- 手动、智能、自动三种工作模式
- 离线模拟演示
- 每日调用次数统计

## 🔧 硬件环境

- Raspberry Pi 5
- IMX219 摄像头
- Raspberry Pi OS 64 位桌面系统

## 🧠 使用模型

- qwen3.6-flash
- qwen3-vl-plus

## 📊 实机运行记录

- 实拍预览帧率：29 FPS
- 单次云端识别耗时：2.49 秒
- 本次追踪补偿：75 帧
- 最大追踪历史：300 帧

## 📦 下载与安装

请下载下方 Assets 中的 pi5_cloud_vision.zip。

解压后阅读 README.md，按照中文教程完成安装。

## ⚠️ 使用说明

需要自行申请阿里云百炼 API Key。
云端识别可能产生费用，默认采用手动识别模式。

