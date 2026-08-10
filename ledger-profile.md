# Ledger Profile（虚构示例）

这份配置只服务于博客 demo。复制仓库建立个人账本后，请先替换成本人的账户映射和分类偏好；不要把真实信息提交回公开 demo。

## 基本信息

- 账本标题：Beancount Blog Demo
- 起账日期：2026-01-01
- 主币种：CNY
- 年度目录：2026
- 数据性质：全部虚构

## 支付账户映射

| 来源显示 | Beancount 账户 | 说明 |
| --- | --- | --- |
| 示例储蓄卡 | Assets:Bank:Primary | 虚构银行账户 |
| 示例信用卡 | Liabilities:CreditCard:Primary | 虚构信用卡 |

## 核心平账账户

- Assets:Bank:Primary
- Liabilities:CreditCard:Primary

## 分类偏好

- 餐饮和咖啡：Expenses:Eating:Normal
- 地铁：Expenses:Traffic:Subway
- 日用品：Expenses:Home:DailyNecessities
- 软件订阅：Expenses:Subscription:EfficiencyTools

## Review 规则

以下情况先询问用户，不直接猜测：

- 看不出真实商品或服务。
- 可能是转账、还款、退款、报销或多人分账。
- 金额异常，或同一笔交易可能重复出现。
- 用户提供的余额与账本计算结果不一致。
