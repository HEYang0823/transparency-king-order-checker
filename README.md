# Transparency King · Wholesale phone case MOQ checker

[Check an order](https://order.transparencyking.com/) · [Wholesale terms](https://transparencyking.com/en/company/ordering/) · [Clear TPU cases](https://tpu.transparencyking.com/en/wholesale)

For retailers and distributors ordering clear TPU or clear PC cases from Transparency King. Open index.html locally or use the online version. No sign-in, server submission, analytics or spreadsheet upload. The language picker switches between English and Simplified Chinese.

## Paste four columns from a spreadsheet

Use one row per model and camera opening. Separate columns with tabs or commas. Enter positive whole numbers with no thousands separators. Use large or precision for TPU and a dash for PC. Keep model names consistent, including regional versions, 4G/5G and Pro/Pro Max.

```text
Series,Model,Cutout,Quantity
TPU,iPhone 16 Pro,precision,120
TPU,iPhone 16 Pro Max,large,180
PC,iPhone 16,-,300
```

## How many more cases do I need?

- Each series needs 300 units, with at least 10 per model in that series. 150 TPU and 150 PC leave each series 150 short.
- A 290 + 5 order in one series needs 5 more for the second model. Those 5 also fill the series gap. For the current models the minimum addition is the larger of the series gap and the sum of model gaps.
- Repeated rows are grouped and flagged. Combining different cutouts for a model requires sales confirmation. Invalid rows are excluded and prevent a pass. A pass checks arithmetic only. Check fit, availability, packaging, pricing and the latest terms with sales.
- Copy the summary or save a text file with the original list. The TXT file contains your order data. Review it before sharing. Nothing is sent to sales automatically.

## 透明手机壳混款配单检查器

直接用浏览器打开 index.html。按系列、完整机型、孔型、数量粘贴四列。TPU 填大孔或精孔，PC 填短横线。每系列至少 300 件，系列内每机型至少 10 件。两个系列分算，补足单个机型的数量也计入系列合计。同机型不同孔型能否合并由销售确认。检查器不验证库存、价格或真机适配，示例不代表现货。清单只在当前浏览器计算，导出的文本包含原始清单。

Run the calculation tests locally with Node.js using `node check.cjs`. No packages are required.
