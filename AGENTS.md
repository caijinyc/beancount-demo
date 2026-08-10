# Repository Guidelines

## Project Structure & Module Organization

`main.bean` 是入口账本，统一 include `accounts/*.bean`、年度目录和 `stocks/0000.bean`。年度目录由 `0000.bean` 聚合 `monthly/*.bean` 与收入、平账、投资、信用卡还款、现金和订阅等专项文件。`skills/` 放账单处理规则。

## Build, Test, and Development Commands

```sh
bean-check main.bean
fava main.bean
```

## Coding Style

`.bean` 文件使用两空格缩进。账户使用 `Assets:*`、`Liabilities:*`、`Expenses:*`、`Income:*`、`Equity:*` 的层级命名。账本注释使用中文。

## Accounting Rules

- 处理账单前阅读 `ledger-profile.md` 和 `skills/beancount-ledger-import/SKILL.md`。
- 日常流水写入 `YYYY/monthly/M.bean`，专项交易写入对应文件。
- 转账和信用卡还款不是收入或支出。
- 退款优先冲减原支出；无法确认含义的交易先询问用户。
- 不虚构交易，也不用权益账户强行消除未知差额。

## Validation

修改后至少运行 `bean-check main.bean`。有期末余额资料时，用 `balance` 断言核对相关账户；缺少资料时明确说明尚未完整平账。

## Security & Data Hygiene

本公开 demo 只能保留虚构数据。不要提交原始账单导出、PDF、截图、表格、完整卡号、令牌或其他个人信息。真实账本应放在单独的私有仓库。
