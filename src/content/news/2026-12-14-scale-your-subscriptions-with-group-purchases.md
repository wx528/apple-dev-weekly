---
title: "通过 Group Purchases 扩展你的订阅业务"
description: "Apple 推出 Group Purchases，订阅者可通过一次 App 内购买购买多个席位并邀请他人加入。"
pubDate: 2026-12-14
tags: [变现, 生态, iOS]
source: https://developer.apple.com/news/scale-subscriptions-with-group-purchases
draft: true
---

Apple 推出新的 Group Purchases 功能，让开发者可以将 App 的订阅带给更多人。从今天起，订阅者可以通过一次 Apple In-App Purchase 购买自动续期订阅的多个席位，然后邀请他人加入。

该功能面向团队、协作者群体或小型企业的员工，让他们可以一起使用你的 App，也为开发者提供了一种将订阅扩展到更广泛受众的方式。Apple 负责处理邀请流程，因此团体购买者可以根据需要邀请他人并重新分配席位。每位成员随后使用自己的 Apple Account 加入，获得各自的个性化体验。

## 启用与定价

Group Purchases 通过多席位购买（multiseat purchases）启用，该设置在 App Store Connect 中默认开启，除非你此前调整过此设置。你可以设置单一的每席位价格，或提供最多五个批量折扣层级，以更低的席位价格奖励不断扩大的团体。

## 在 App 中支持

要在 App 中展示团体定价并销售订阅席位，需在 Xcode 27.3 或更高版本中采用 StoreKit 2 的多席位 API。

详见[原文](https://developer.apple.com/news/scale-subscriptions-with-group-purchases)
