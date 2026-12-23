---
title: "使用 App Replacement 将现有用户迁移到新 App"
description: "从 iOS 27.2 和 iPadOS 27.2 起，App Replacement 可将现有用户迁移到功能相同的新 App，并保留数据与设置。"
pubDate: 2026-12-14
tags: [iOS, 生态, 审核]
source: https://developer.apple.com/news/migrate-users-with-app-replacement
draft: true
---

## 功能概述

Apple 发布更新，介绍 App Replacement 功能。从 iOS 27.2 和 iPadOS 27.2 起，App Replacement 可让开发者将现有用户迁移到具有相同用途和功能的新替换 App。新 App 会接管原 App 的图标和主屏幕位置，用户的数据与设置得以保留。

## 用户体验流程

- 用户首次打开替换 App（例如在 App Store 产品页点击 Open）。
- App 询问用户是否希望从原 App 转移数据与设置。
- 用户确认后，替换 App 继承其设置，并替换主屏幕上的原 App 图标。
- 迁移完成后，系统自动移除原 App。

## 要求

- 两个 App 属于同一个 Apple Developer Program 账户。
- 两个 App 的主要用途和功能实质相同。
- 替换 App 包含 App Replacement Entitlement，该 entitlement 按优先级顺序列出原 App 的标识符。

## 开始使用

提交 App Replacement Request 以获取该 entitlement。在提交 App 发布前，请在 TestFlight 中于内部和/或外部测试完整的替换与迁移流程。

详见[原文](https://developer.apple.com/news/migrate-users-with-app-replacement)
