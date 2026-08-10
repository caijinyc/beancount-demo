# Beancount Blog Demo

这是一个用于博客教学的 Beancount demo。它保留了完整的年度、月度和专项账本结构，但只包含 7 笔虚构示例，不包含真实账单、余额、持仓或身份信息。

## 目录结构

```text
.
├── main.bean
├── accounts/
│   ├── assets.bean
│   ├── expense.bean
│   └── income.bean
├── 2026/
│   ├── 0000.bean
│   ├── monthly/1.bean ... 12.bean
│   ├── 01-income.bean
│   ├── 02-regular.bean
│   ├── 03-investment.bean
│   ├── 07-credit-card-repayment.bean
│   ├── 08-cash.bean
│   └── 09-subscription.bean
├── stocks/0000.bean
├── ledger-profile.md
└── skills/beancount-ledger-import/
```

## 快速开始

```sh
bean-check main.bean
fava main.bean
```

`bean-check` 校验语法、复式记账平衡和余额断言；`fava` 在浏览器中展示流水、资产负债表和损益表。

## 示例分别放在哪里

- 期初余额与余额断言：`2026/02-regular.bean`
- 工资：`2026/01-income.bean`
- 日常消费：`2026/monthly/1.bean`
- 信用卡还款：`2026/07-credit-card-repayment.bean`
- 固定订阅：`2026/09-subscription.bean`

## 换成自己的账本

1. 复制本仓库到一个私有目录。
2. 填写 `ledger-profile.md`，按实际情况修改 `accounts/*.bean`。
3. 删除各账本文件里标为“虚构示例”的交易，再从自己的期初余额开始。
4. 让 Codex 先阅读 `AGENTS.md` 和账单导入 skill，再提供账单。
5. 每次修改后运行 `bean-check main.bean`。

真实账本不要提交到公开 demo，也不要提交原始账单、截图、完整卡号或其他个人信息。
