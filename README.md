# 🧾 OCR-Extract-UIEX

> 基于 PaddleOCR + UIE-X 的发票关键信息抽取工具 —— 完全本地化、无限量免费、高精度、导出 Excel

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)]()
[![PaddleOCR](https://img.shields.io/badge/PaddleOCR-2.6+-green)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)]()

## 📋 项目背景

**业务痛点**：财务部门每月需要处理 200+ 张增值税发票，人工录入一张需要 3-5 分钟，每月耗费 8+ 小时重复劳动，且容易出错。

**解决方案**：开发自动化 OCR 识别工具，批量处理发票图片/PDF，自动提取关键字段并导出 Excel，将处理时间从 8 小时缩短到 30 分钟。

## ✨ 核心特性

- **完全本地化** —— 基于 PaddleOCR + UIE-X 模型，无需联网，保障企业数据隐私
- **高精度识别** —— 采用 UIE-X 跨模态文档抽取模型，标准发票识别准确率达 95%+
- **批量处理** —— 支持 PNG/JPG/BMP/PDF 等常见格式，无调用次数限制
- **智能兜底** —— 内置正则兜底逻辑，自动补充大写金额、校验码等易漏字段
- **一键导出** —— 识别结果自动汇总为结构化 Excel 表格

## 📊 识别字段

| 字段 | 说明 |
|------|------|
| 发票代码 | 12位数字 |
| 发票号码 | 8位数字 |
| 开票日期 | 如 2024年01月15日 |
| 校验码 | 6位数字/字母 |
| 价税合计(小写) | 如 1130.00 |
| 价税合计(大写) | 如 壹仟壹佰叁拾元整 |
| 购买方名称/税号 | 公司全称、统一社会信用代码 |
| 销售方名称/税号 | 公司全称、统一社会信用代码 |

## 🚀 快速开始

### 环境要求
- Python 3.8 / 3.9 / 3.10（推荐 3.9）
- 内存：建议 8GB 以上（UIE-X 模型需约 4GB 空闲内存）

### 安装

```bash
git clone https://github.com/Anita-zq9jv/OCR-work.git
cd OCR-work
pip install -r requirements.txt
```

### 使用

```bash
# 将发票图片放入 invoices 文件夹
python OCR_to_excel.py

# 结果将保存为 发票识别结果_UIEX.xlsx
```

## ⚙️ 配置

```python
IMAGE_FOLDER = "./invoices"           # 发票存放目录
OUTPUT_EXCEL = "./发票识别结果_UIEX.xlsx"  # 输出文件路径
GPU_ENABLED = False                   # 是否启用 GPU 加速
```

## 📁 项目结构

```
.
├── OCR_to_excel.py        # 主程序脚本
├── OCR_to_excel2.py       # 优化版本
├── requirements.txt       # 依赖列表
└── README.md              # 项目说明文档
```

## ❓ FAQ

**首次运行下载模型很慢？**
```bash
# 设置 HuggingFace 镜像
set HF_ENDPOINT=https://hf-mirror.com  # Windows
export HF_ENDPOINT=https://hf-mirror.com  # Linux/Mac
```

**识别结果某些字段为空？**
- 检查发票图片是否清晰
- 确认发票格式是否为标准版式
- 尝试调整图片对比度

## 📄 License

MIT License
