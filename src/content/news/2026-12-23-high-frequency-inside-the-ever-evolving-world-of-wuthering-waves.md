---
title: "高频战斗：走进不断演进的《鸣潮》世界"
description: "Kuro Games 团队分享《鸣潮》4.0 在 iPhone、iPad 与 Mac 上同步发布、120 fps 战斗与 MetalFX 等跨平台开发经验。"
pubDate: 2026-12-23
tags: [iOS, macOS, 生态]
source: https://developer.apple.com/news/high-frequency-inside-the-ever-evolving-world-of-wuthering-waves
draft: true
---

Apple Developer 发布开发者故事，介绍 Kuro Games 的《鸣潮》（Wuthering Waves）如何在 iPhone、iPad 与 Mac 上同步推出同一版本。玩家扮演失忆的 Rover，进入 Solaris-3 这一后末日世界。Version 4.0 将玩家带到受美国西部启发的 New Federation，新增名为 Anna 的 Resonator，并加入与 Shadoris 的西部对决；该版本在 iPhone 18 Pro 上支持 120 frames per second，扩大间接光照范围，采用 MetalFX，并支持 iPhone Duo。

## 跨平台同步开发

移动端渲染负责人 Xiao Qiang 表示，团队意识到无法将 iOS 与 macOS 作为两个独立版本维护，因此 iOS、iPadOS 与 macOS 现在共享同一底层系统与同一开发、排查工作流。团队还重建了移动端的后处理与超分辨率管线，改用更高效的单通道渲染方式，以在保持流畅的同时控制功耗与内存占用。

代码编译、资源处理、打包与并行构建验证已被整合进一条自动化管线，使 New Federation 这样的大版本能在 iOS、iPadOS 与 macOS 上按同一发布计划与质量标准推进。

## 测试与性能

每次更新前，团队会运行性能回归测试与图形特性测试，包括着色器预编译兼容性测试，以减少玩家开始游玩后可能遇到的卡顿。团队还使用自动化与性能监控工具，当帧率或流畅度低于目标时自动截帧作为证据。为更快修复 iPhone、iPad 与 Mac 上的问题，团队自建了面向 Apple 生态的调试与自动化工具，可在 Xcode 中排查图形与着色器问题、以无头模式远程运行自动化测试，并将性能数据导出为可视化图表。

## 120 fps 与战斗体验

战斗设计师 Xiao Lai 表示，120 fps 让玩家更能欣赏战斗动作与特效的细节，更清楚地读取敌人攻击与战场信息，从而更快完成连招与应对攻击，并带来更好的战斗节奏感与输入响应。战斗技术总监 Da Chun 强调，高帧率不影响公平性：战斗系统的关键判定不依赖帧率，120 fps 是体验升级而非享受全部战斗内容的前提。

Version 4.0 新增的 Resonator Anna 可在长矛与镰刀之间切换风格。团队还构建了输入缓冲系统、战斗与探索中的自动镜头校正、探索中的自动翻越障碍以及较灵活的按键绑定系统，以平衡触控、手柄与键鼠等不同输入设备。

## 下载体积与资源加载

为控制移动端应用体积与更新体积，团队采用细粒度增量更新，玩家只下载“实际发生变化的部分”。每次更新使用目录级差分更新工具 HDiffPatch 精确比较新旧文件，未变化的文件被复用并跳过，只下载并合并发生变化的小部分。

团队还重建了预加载系统，将相关资源在开发阶段离线整理成列表，游戏运行时在后台静默预加载，使切换角色或使用技能即时响应。

## iPhone Duo 与西部对决

Xiao Qiang 表示，iPhone Duo 为 Apple 生态玩家提供更灵活的游玩方式：既可在外屏随时打开游戏，也可展开到内屏获得更大显示，按偏好与需要自由切换。

Xiao Lai 介绍，与 Shadoris 的 Boss 战包含西部决斗这一特殊机制。Shadoris 属于 Goldrunner 阵营，外形像经典西部牛仔，因此 Rover 与他的战斗融入了经典牛仔枪战元素，并在枪战前设计了电影式特写镜头，最终取决于谁射击更快、更准。

最后，Da Chun 给刚起步的开发者建议：保持好奇并愿意动手尝试；与团队起步时相比，开发工具、游戏引擎与 Apple 平台硬件能力都已大幅提升，开发者有更多机会实现想法。

详见[原文](https://developer.apple.com/news/high-frequency-inside-the-ever-evolving-world-of-wuthering-waves)
