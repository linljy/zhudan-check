# 逐单核对

[English instructions](#english) · [English offline tool](./order-check.html)

两张表各有 **468.00 元**，账就平了吗？把实收少 20 元的一单和多 20 元的一单相加，差额恰好是零。这个单文件工具按订单号核对两张表，列出差异、缺失和需检查的同号多行，并保留来源行号。

## 一分钟试用

1. 下载 [逐单核对.html](./逐单核对.html) 后用 Edge 或 Chrome 打开。可在 GitHub 文件页点 **Download raw file** 保存。无需安装或登录，可断网使用。
2. 打开即显示虚构样例。点“全部”，查找 `0007`，两边均为 −19.90 元，来源分别是第 8 行和第 7 行。
3. 点“导入两张表”，用 [orders.csv](./orders.csv) 与 [settlements.csv](./settlements.csv) 或在页面下载的示例复算。分别确认单号列和金额列，再点“开始核对”。
4. “导出筛选结果”只导出当前筛选命中的内容。清空搜索并点“全部”可导出完整明细。

## 示例验收

| 单号 | 应收（元） | 实收（元） | 复核原因 |
|---|---:|---:|---|
| 0002 | 89.00 | 69.00 | 少 20.00 |
| 0003 | 112.50 | 132.50 | 多 20.00 |
| 0004 | 49.90 | — | 只在订单表 |
| 0005 | — | 49.90 | 只在结算表 |
| 0006 | 20.00 + 30.00 | 50.00 | 金额相同，订单表有两行 |

8 个不同单号中有 5 个待复核。其余 3 个一致。多行可能是正常分拆，缺失也可能是跨期结算，需回到原始记录核实。

## 输入约定

- 统一结算周期、币种及含税、手续费口径。文件使用带表头的 UTF-8 CSV 或 TSV。可从 Excel 或 WPS 另存。每份最多 2 MB、10,000 条数据和 120 列。暂不直接读取 xlsx。
- 单号按文本匹配，保留前导零和大小写，忽略两端空白。表格软件若已截掉前导零或改写长单号，请回原系统重新导出。行号以原始文本物理行计，首行是 1。
- 金额以人民币元计，支持负数、千分位和最多两位小数。CSV 中含逗号的单元格需用双引号包裹。金额转成整数分计算，空值和格式错误会提示重查。
- 同号多行先合计并强制标记。单边缺失参与差额计算时记作零，明细保留缺失标记。差额为实收减应收。多行标记可与其他异常并存，待复核总数按单号去重。
- 工具不发网络请求，不用外部库或浏览器持久存储。导出的 CSV 会保存在你的设备上，单号前增加英文单引号以降低被当成公式的风险。请妥善保管导出结果。

## English

Both files total **CNY 468.00**, yet **5 of 8 order IDs** need review. Order `0002` is short CNY 20 and `0003` is over by the same amount. Orders `0004` and `0005` each appear in only one file. Two entries for `0006` add up correctly but still need a check.

1. Open [order-check.html](./order-check.html) on GitHub. Select **Download raw file** and open the saved file in Edge or Chrome. The tool runs offline with no sign-in.
2. Try **Align IDs**, **Fix amounts**, then **Combine split**. The number of IDs needing review falls from **5 → 3 → 1 → 0** while both totals stay at **468.00**. These buttons switch between fictional examples. They never change your files.
3. Choose **Reset demo**, select **All** and search for `0007`. Both sides show a refund of 19.90, from lines 8 and 7. The header counts as line 1. **Export results** saves just the filtered rows.
4. To try imports, choose **Open two files** and download **Original orders** and **Original settlements**. Load both files, check the ID and amount columns, then select **Compare files**. The sample files [orders.csv](./orders.csv) and [settlements.csv](./settlements.csv) in this repository use Chinese headers with the same data.

Use one currency and one reporting period per comparison. Each file must be UTF-8 CSV or TSV with unique headers, up to 2 MB, 10,000 data rows and 120 columns. Keep IDs as text to preserve leading zeros. Use a decimal point and up to two decimal places. Leave out currency symbols. Amounts are compared in integer cents.

For a custom import format or refund rule, [open an issue](https://github.com/linljy/zhudan-check/issues/new) with invented rows and the result you expect. Keep real statements, contact details, credentials and payment information private.

## 反馈与适配

可按固定格式定制列映射、退款和手续费处理。请在 Issue 中只写两张表的表头、几行虚构数据和期望输出。请勿上传真实账单、凭据、姓名、电话或收款码。
