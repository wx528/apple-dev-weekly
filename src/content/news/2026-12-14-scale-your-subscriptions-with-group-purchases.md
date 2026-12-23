---
title: "通过 Group Purchases 扩展你的订阅业务"
description: "Apple 推出 Group Purchases，订阅者可一次购买多个席位并邀请他人加入，开发者可设置按席位定价与最多五档批量折扣。"
pubDate: 2026-12-14
tags: [变现, 生态, iOS]
source: https://developer.apple.com/news/scale-subscriptions-with-group-purchases
draft: true
---

Apple 于 2026 年 12 月 14 日发布 Group Purchases 功能，让订阅者通过一次 Apple In-App Purchase 购买自动续期订阅的多个席位，然后邀请他人加入。团队、协作小组或小型企业的员工可以共同使用你的 App，这也为开发者提供了将订阅开放给更广泛受众的方式。

Apple 负责处理邀请流程，购买者可以根据需要邀请成员并重新分配席位。每位成员使用自己的 Apple Account 加入，从而获得各自的个性化体验。

## 启用与定价

Group Purchases 通过多席位购买（multiseat purchases）启用，该设置在 App Store Connect 中默认开启，除非你此前调整过此项设置。你可以设置单一的按席位价格，或提供最多五档批量折扣层级，以更低的席位价格奖励不断扩大的团队。

## 在 App 中支持

要在 App 中展示团体定价并销售订阅席位，需使用 Xcode 27.3 或更高版本，在 StoreKit 2 中采用 multiseat API。

详见[原文](https://developer.apple.com/news/scale-subscriptions-with-group-purchases)
