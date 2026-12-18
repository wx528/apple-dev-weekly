---
title: "使用 App Replacement 将现有用户迁移到新 App"
description: "从 iOS 27.2 和 iPadOS 27.2 起，App Replacement 可让用户将数据与设置迁移到同一用途的新 App，并自动移除原 App。"
pubDate: 2026-12-14
tags: [iOS, 生态, 工具链]
source: https://developer.apple.com/news/migrate-users-with-app-replacement
draft: true
---

Apple 开发者网站发布更新，介绍 App Replacement 功能。从 iOS 27.2 和 iPadOS 27.2 起，开发者可以使用 App Replacement 将现有用户迁移到具有相同用途和功能的新替代 App。新 App 会接管原 App 的图标和主屏幕位置，用户的数据和设置得以保留。

## 用户体验

- 用户首次打开替代 App，例如在 App Store 产品页点击 Open。
- App 会询问用户是否希望从原 App 转移数据和设置。
- 如果用户确认，替代 App 会继承其设置，并替换主屏幕上的原 App 图标。
- 迁移完成后，系统会自动移除原 App。

## 要求

- 两个 App 属于同一个 Apple Developer Program 账户。
- 两个 App 的主要用途和功能实质相同。
- 替代 App 包含 App Replacement Entitlement，该 entitlement 按优先级顺序列出原 App 的标识符。

## 开始使用

提交 App Replacement Request 以获取该 entitlement。在提交 App 发布之前，请在内部和/或通过 TestFlight 外部测试完整的替换与迁移流程。

详见[原文](https://developer.apple.com/news/migrate-users-with-app-replacement)
