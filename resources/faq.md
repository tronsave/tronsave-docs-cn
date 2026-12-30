---
description: 关于 TronSave 上定价、能量与带宽以及购买资源的常见问题。
---

# 常见问题

以下是我们最常被问到的问题的解答。如需更深入的背景信息，请参阅 [能量与带宽](../concepts/energy-and-bandwidth.md) 和 [术语表](../concepts/glossary.md)。

## 为什么用机器人购买的价格比网站上更高？

通常有两种原因。

**情况 1 — 目标地址不匹配。** 请仔细核对订单中的 **目标地址**。目标地址的差异可能导致价格不同。

**情况 2 — 不同的撮合策略。** 机器人和网站使用不同的购买流程：

* 在 **网站** 上，你可以设置尽可能低的价格——这意味着订单可能无法 100% 撮合成交。
* 机器人采用 **`MEDIUM`** 定价策略。成交情况取决于可用资源及订单规则，请核对报价和最终订单状态。

比较报价时，请核对资源接收地址、资源数量、租期及定价策略。

{% hint style="info" %}
如果你想自行设置价格（并接受部分成交的可能性），请在网站上购买。使用机器人时，也请核对报价和最终订单状态。
{% endhint %}

## 什么是 TRON 能量和带宽？

TRON 交易消耗带宽，调用智能合约还会消耗能量。地址无需自行质押 TRX，也可通过委托接收能量，包括租赁能量。

* **带宽** 用于满足交易的字节大小需求，可通过每日免费额度、质押 TRX 或租赁获得。
* **能量** 用于执行智能合约，可通过质押 TRX 或接收委托获得。

完整详情请参阅 [能量与带宽](../concepts/energy-and-bandwidth.md)。

估算 USDT TRC-20 转账所需能量时，应以接收地址当前的 USDT 余额为准：余额为零时约需 130,285 能量，大于零时约需 64,285 能量，与该地址过去是否收到过 USDT 无关；实际需求可能变化，发送前请确认当前估算结果，带宽另计。

转账前请使用[手续费计算器](https://tronsave.io/zh-CN/tools/calculator)估算，再到[能量市场](https://tronsave.io/zh-CN/market)查看租赁报价。

## 我如何获得能量？

有三种方式可以获得能量。

### 方法 1 — 燃烧 TRX

如果账户的能量不足以执行智能合约，网络会自动燃烧 TRX 来补足能量缺口。带宽单独计算；租赁能量不会同时获得带宽。

### 方法 2 — 冻结（质押）TRX

打开 TRON 资源管理界面（[https://tronscan.io/#/wallet/resources](https://tronscan.io/#/wallet/resources)），选择你想要的资源类型，并输入要冻结的 TRX 数量。

你获得的能量按以下公式计算：

```
Energy obtained = (frozen TRX / total network frozen TRX) × total network Energy limit
```

能量按你质押用于获取能量的 TRX 占全网同类质押总量的比例分配。

{% hint style="warning" %}
14 天提现等待期从发起解质押后开始计算。如果你需要流动性，请提前做好规划。
{% endhint %}

### 方法 3 — 在 TronSave 上购买能量

你可以通过 [TronSave](https://tronsave.io) 租赁能量，无需自行质押 TRX。租赁 TRON 能量可降低转账成本，实际费用取决于报价、租期及所需资源。带宽另计；转账前请确认发送地址的能量与带宽是否充足。

请参阅 [订单类型](../concepts/order-types.md) 和 [快速开始](../getting-started/quickstart.md) 来开始使用。

## 后续步骤

* [能量与带宽](../concepts/energy-and-bandwidth.md) · [订单类型](../concepts/order-types.md) · [术语表](../concepts/glossary.md)
