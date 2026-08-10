# 给接手 AI 的初始化说明

这个目录是用于公开教学的 Beancount demo。请保留现有目录结构，只替换账户配置和虚构示例，不要把真实账单写回公开仓库。

## 初始化步骤

1. 阅读 `AGENTS.md`、`ledger-profile.md` 和 `skills/beancount-ledger-import/SKILL.md`。
2. 把整个目录复制为一个新的私有仓库。
3. 按用户资料调整 `accounts/*.bean` 和 `ledger-profile.md`。
4. 删除年度文件中标为“虚构示例”的交易。
5. 用户提供期初余额后，写入 `YYYY/02-regular.bean`。
6. 运行 `bean-check main.bean`，通过后再处理真实账单。

## 文件职责

- 日常流水：`YYYY/monthly/M.bean`
- 收入：`YYYY/01-income.bean`
- 余额断言与平账：`YYYY/02-regular.bean`
- 投资：`YYYY/03-investment.bean`
- 信用卡还款：`YYYY/07-credit-card-repayment.bean`
- 现金：`YYYY/08-cash.bean`
- 固定订阅：`YYYY/09-subscription.bean`
- 价格：`stocks/0000.bean`

## 交付标准

- `bean-check main.bean` 通过。
- 没有提交原始账单或敏感文件。
- 最终说明覆盖范围、校验结果、待确认项和是否已完整平账。
