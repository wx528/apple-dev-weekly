---
title: "高频战斗：走进不断演进的《鸣潮》世界"
description: "Kuro Games 团队分享《鸣潮》4.0 在 iPhone、iPad 与 Mac 上同步发布、120 fps 与 MetalFX 等跨平台开发经验。"
pubDate: 2026-12-23
tags: [生态, iOS, macOS]
source: https://developer.apple.com/news/high-frequency-inside-the-ever-evolving-world-of-wuthering-waves
draft: true
---

Apple Developer 于 2026 年 12 月 22 日发布开发者故事，介绍 Kuro Games 的《鸣潮》（Wuthering Waves）。玩家扮演失忆的 Rover，进入后末日世界 Solaris-3。Version 4.0 将玩家带到受西部风格启发的 New Federation，新增 Resonator Anna，并带来与 Shadoris 的西部对决、iPhone 18 Pro 上的 120 frames per second、更广泛的间接光照、MetalFX，以及对 iPhone Duo 的支持。开发者同时将同一冒险体验在 iPhone、iPad 和 Mac 上同步交付。

## 跨平台同步与渲染

移动端渲染负责人 Xiao Qiang 表示，团队不再把 iOS 和 macOS 作为两个独立版本维护，而是让 iOS、iPadOS 和 macOS 共享一套底层系统与开发、排查工作流。团队还重建了移动端的后处理与超分管线，改用更高效的单通道渲染方式，在保持流畅的同时控制功耗与内存占用。代码编译、资源处理、打包和并行构建验证也被整合进一条自动化管线，使 New Federation 这样的大版本能在同一发布节奏和质量标准下推进。

在 4.0 更新中，团队更广泛地应用间接光照，提升场景细节与视觉表现力；MetalFX 则让游戏以较低分辨率渲染，同时保持接近高分辨率的画质，从而为其他效果释放算力。每次更新前，团队会进行性能回归测试和图形特性测试，包括着色器预编译兼容性测试，并使用自动化与性能监控工具；当帧率或流畅度低于目标时，系统会自动抓帧作为证据。团队还为 Apple 生态自建了调试与自动化工具，可在 Xcode 中排查图形与着色器问题、以无头模式远程运行自动化测试，并将性能数据导出为可视化图表。

## 120 fps 与战斗体验

战斗设计师 Xiao Lai 表示，在 120 fps 下，玩家能更好地欣赏战斗动作与效果的细节，更清楚地读取敌人攻击和战场信息，从而更快完成连招并作出反应；这不仅带来视觉流畅度，也增强了战斗节奏感和输入响应。战斗技术总监 Da Chun 补充，高帧率不影响公平性：战斗系统的关键判定不依赖帧率，120 fps 是体验上的额外提升，而非享受全部战斗内容的前提。

Version 4.0 新增的 Resonator Anna 是 Xiao Lai 最期待玩家尝试的角色。她进入战斗时会在长矛与镰刀之间切换风格，光刃化为花瓣、金属荆棘，战斗方式危险而迷人。针对触控、手柄、键盘鼠标等不同输入设备，团队构建了输入缓冲系统、战斗与探索中的自动镜头修正、探索中的自动翻越障碍，以及较灵活的按键绑定系统，以平衡不同设备上的操作体验。

## 下载体积、加载与 iPhone Duo

为控制移动端应用体积与更新体积，团队采用细粒度增量更新，让玩家只下载“实际发生变化的部分”。每次更新使用目录级差分更新工具 HDiffPatch 精确比较新旧文件，未变化的文件被复用和跳过，只下载并合并变化的小部分。加载方面，团队将“玩家前进时临时查找资源”改为“离线提前生成资源列表”：相关资源在开发阶段被整理进列表，游戏运行时在后台静默预加载，使切换角色或使用技能即时响应。

Version 4.0 还支持 iPhone Duo。Xiao Qiang 认为，这为 Apple 生态中的玩家提供更灵活的游玩方式，也为移动游戏带来更多选择：玩家可在外屏随时打开游戏，或展开内屏获得更大显示区域，并按偏好自由切换。New Federation 的西部风格也体现在与 Shadoris 的 Boss 战中。Xiao Lai 介绍，Shadoris 属于 Goldrunner 阵营，外形像经典西部牛仔，因此战斗包含经典牛仔枪战元素；团队为枪战前设计了电影式特写，决胜时刻则取决于谁更快、更准。

最后，Da Chun 给刚入行的开发者建议：保持好奇并愿意动手尝试。与团队起步时相比，开发工具、游戏引擎和 Apple 平台硬件能力都已大幅提升，开发者有更多机会实现想法；如果有想法，就去尝试，并在构建过程中持续学习和打磨。

详见[原文](https://developer.apple.com/news/high-frequency-inside-the-ever-evolving-world-of-wuthering-waves)
