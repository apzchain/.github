<div align="center">

# 🌟 APZ Ecosystem

**اکوسیستم یکپارچه APZ — توکن ERC-20، سرویس امنیتی FastAPI، و زیرساخت استقرار خودکار**

[![CI](https://github.com/USERNAME/apz-ecosystem/actions/workflows/ci.yml/badge.svg)](https://github.com/USERNAME/apz-ecosystem/actions/workflows/ci.yml)
[![Deploy](https://github.com/USERNAME/apz-ecosystem/actions/workflows/deploy.yml/badge.svg)](https://github.com/USERNAME/apz-ecosystem/actions/workflows/deploy.yml)
[![codecov](https://codecov.io/gh/USERNAME/apz-ecosystem/branch/main/graph/badge.svg)](https://codecov.io/gh/USERNAME/apz-ecosystem)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-363636?logo=solidity)](https://soliditylang.org/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Foundry](https://img.shields.io/badge/Built%20with-Foundry-FFDB1C)](https://book.getfoundry.sh/)

</div>

---

## 📖 فهرست

- [معرفی](#-معرفی)
- [ساختار پروژه](#-ساختار-پروژه)
- [پیش‌نیازها](#-پیشنیازها)
- [نصب سریع](#-نصب-سریع)
- [قرارداد هوشمند APZToken](#-قرارداد-هوشمند-apztoken)
- [سرویس امنیتی](#-سرویس-امنیتی)
- [اسکریپت‌ها](#-اسکریپتها)
- [CI/CD](#-cicd)
- [استقرار روی Sepolia](#-استقرار-روی-sepolia)
- [گیت‌های امنیتی](#-گیتهای-امنیتی)
- [توسعه](#-توسعه)
- [سیاست امنیتی](#-سیاست-امنیتی)
- [مجوز](#-مجوز)

---

## 🌟 معرفی

**APZ Ecosystem** یک پلتفرم یکپارچه برای توکن اقتصادی، سرویس امنیتی، و زیرساخت استقرار خودکار است که با اصول زیر طراحی شده:

| اصل | پیاده‌سازی |
|---|---|
| 🔐 **امنیت اول** | Environment protection rules، دروازه‌بان استاتیک، تست‌های فاز و invariant |
| 🧪 **تست جامع** | ۱۰٬۰۰۰ اجرای فاز در CI، تست‌های امنیتی FastAPI، پوشش Codecov |
| 🚀 **استقرار کنترل‌شده** | گیت تأیید دستی برای deploy، مسیر خودکار زمان‌بندی‌شده با محیط جداگانه |
| 📦 **قابل تکرار** | Docker چندمرحله‌ای، Foundry با پروفایل‌های `ci`/`production` |
| 🔍 **قابل ممیزی** | هر PR توسط `check_workflow_secret_gates.py` اسکن می‌شود |

---
