---
title: "高频：深入《鸣潮》不断演进的世界"
description: "Kuro Games 团队分享《鸣潮》4.0 在 iPhone、iPad 与 Mac 上同步发布、120 fps 战斗与增量更新的技术实践。"
pubDate: 2026-12-23
tags: [iOS, macOS, 生态]
source: https://developer.apple.com/news/high-frequency-inside-the-ever-evolving-world-of-wuthering-waves
draft: true
---

《鸣潮》（Wuthering Waves）以精准闪避、格挡与快速切换角色的战斗为特色。玩家扮演失忆的 Rover，进入名为 Solaris-3 的末世世界。版本 4.0 将玩家带到受美国西部启发的 New Federation，新增 Resonator Anna，与 Shadoris 展开西部对决，并在 iPhone 18 Pro 上支持 120 frames per second、更广泛的间接光照、MetalFX，以及对 iPhone Duo 的支持。开发商 Kuro Games 同时在 iPhone、iPad 和 Mac 上交付了同一段冒险。

## 多平台同步与渲染

移动端渲染负责人 Xiao Qiang 表示，团队意识到无法将 iOS 与 macOS 作为两个独立版本维护，如今 iOS、iPadOS 和 macOS 共享同一套底层系统与开发、排查工作流。团队还重建了移动端的后处理与超分辨率管线，改用更高效的单次渲染方式，在保持流畅的同时控制功耗与内存占用。代码编译、资源处理、打包与并行构建验证也被整合进一条自动化管线，使 New Federation 这样的大版本能在 iOS、iPadOS 和 macOS 上按同一发布节奏与质量标准推进。

4.0 版本中，间接光照的应用范围大幅扩大，提升了场景细节；MetalFX 允许以较低分辨率渲染，同时保持接近高分辨率的画质，从而为其他效果释放算力。每次更新前，团队会运行性能回归测试与图形特性测试，包括着色器预编译兼容性测试，并使用自动化与性能监控工具，在帧率或流畅度低于目标时自动抓帧作为证据。团队还为 Apple 生态自建了调试与自动化工具，可在 Xcode 中排查图形与着色器问题、以无头模式远程运行自动化测试，并将性能数据导出为可视化图表。

## 120 fps 与战斗体验

战斗设计师 Xiao Lai 表示，120 fps 让玩家更能欣赏战斗动作与效果的细节，更清楚地读取敌人攻击与战场信息，从而更快完成连招与应对；这不仅带来视觉流畅度，也增强了战斗节奏感与输入响应。战斗技术总监 Da Chun 强调，高帧率不影响公平性：战斗系统的关键判定不依赖帧率，120 fps 是体验上的巨大升级，而非享受全部战斗内容的前提。

版本 4.0 中，Xiao Lai 最期待玩家尝试的 Resonator 是 Anna，她在战斗中会在长矛与镰刀之间切换风格。为平衡触控、手柄、键盘鼠标等输入方式，团队构建了输入缓冲系统、战斗与探索中的自动镜头修正、探索中的自动翻越障碍，以及较灵活的按键绑定系统。

## 包体与加载优化

为控制移动端应用体积与更新体积，团队采用细粒度增量更新，玩家只下载“实际发生变化的部分”。每次更新使用目录级差分更新工具 HDiffPatch 精确比较新旧文件，未变化的文件被复用并跳过，只下载并合并变化的小部分。

加载方面，团队从“玩家前进时实时查找资源”转为“提前离线生成列表”：开发阶段将相关资源离线整理成列表，游戏运行时在后台静默预加载，使切换角色或使用技能即时响应。

## iPhone Duo 与西部对决

Xiao Qiang 表示，iPhone Duo 为 Apple 生态玩家提供了更灵活的游玩方式，玩家可在外部屏幕随时打开游戏，或展开到内部屏幕获得更大显示，并按偏好自由切换。New Federation 的西部风格也体现在与 Shadoris 的 Boss 战中：Shadoris 属于 Goldrunner 阵营，外形像经典西部牛仔，战斗包含经典牛仔枪战元素，团队为枪战前设计了电影式特写，决胜时刻取决于谁更快、更准。

最后，Da Chun 给新开发者的建议是保持好奇并愿意动手尝试：与团队起步时相比，开发工具、游戏引擎和 Apple 平台硬件能力都已大幅提升，开发者有更多机会实现想法。

详见[原文](https://developer.apple.com/news/high-frequency-inside-the-ever-evolving-world-of-wuthering-waves)
