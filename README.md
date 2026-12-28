# SharedSpendLedger 记账算钱

**在线使用 / Live app:** https://bohanliu.github.io/SharedSpendLedger/

[中文](#中文) · [English](#english)

---

## 中文

一个简单的多人记账算钱工具：记录每笔开支和返现，最后算出谁该给谁转多少钱。

### 功能
- 添加参与人（通常两人，也支持多人）
- 记录开支：金额、日期、付款人，四种分摊方式
  - **平分**：在选中的人之间平均分
  - **只算某一个人的**：例如帮对方付的东西
  - **每人金额不同**：金额合计和总额不一样时（例如税、小费），按比例换算到总额
  - **个人物品 + 其余平分**：例如一起去超市，逐个输入每人的个人物品，剩下的自动平分
- 返现关联到某笔开支，按这笔开支的分摊比例分配；可以填金额或百分比（如 `5%`）
- 结算：显示每人的已付、应摊、净额，并给出最少次数的转账方案
- 导出账单图片（PNG）和 PDF
- 导出 / 导入 JSON，方便发给别人核对
- 中英文界面，自动跟随系统语言，也可以手动切换

### 使用
- 直接打开上面的在线链接，或者下载 `index.html` 用浏览器打开
- 不需要安装，也不需要联网
- 数据只保存在你自己浏览器的 localStorage 中，不会上传到任何地方

---

## English

A simple tool for splitting shared expenses: record expenses and cashback, then see who owes whom and how much.

### Features
- Add people (usually two, but any number works)
- Record expenses with amount, date, payer, and one of four split modes
  - **Split equally** among selected people
  - **All for one person**, e.g. you paid for something that's theirs
  - **Different amounts** per person; if they don't add up to the total (e.g. tax or tip), they're scaled proportionally
  - **Personal items + split the rest**, e.g. a supermarket trip: enter each person's own items and the remainder is split equally
- Cashback is attached to an expense and shared in the same proportions; enter an amount or a percentage (e.g. `5%`)
- Settlement shows each person's paid, share, and net amounts, plus the fewest transfers needed to settle up
- Export the bill as an image (PNG) or PDF
- Export / import JSON to send to others for review
- Chinese and English UI, follows the system language, with a manual toggle

### Usage
- Open the live link above, or download `index.html` and open it in a browser
- Nothing to install and no network needed
- Data stays in your own browser's localStorage and is never uploaded
