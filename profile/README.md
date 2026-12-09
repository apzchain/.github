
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
- [پیشنیازها](#-پیشنیازها)
- [نصب سریع](#-نصب-سریع)
- [قرارداد هوشمند APZToken](#-قرارداد-هوشمند-apztoken)
- [سرویس امنیتی](#-سرویس-امنیتی)
- [اسکریپتها](#-اسکریپتها)
- [CI/CD](#-cicd)
- [استقرار روی Sepolia](#-استقرار-روی-sepolia)
- [گیتهای امنیتی](#-گیتهای-امنیتی)
- [توسعه](#-توسعه)
- [سیاست امنیتی](#-سیاست-امنیتی)
- [مجوز](#-مجوز)

---

## 🌟 معرفی

**APZ Ecosystem** یک پلتفرم یکپارچه برای توکن اقتصادی، سرویس امنیتی، و زیرساخت استقرار خودکار است که با اصول زیر طراحی شده:

| اصل | پیادهسازی |
|---|---|
| 🔐 **امنیت اول** | Environment protection rules، دروازهبان استاتیک، تستهای فاز و invariant |
| 🧪 **تست جامع** | ۱۰٬۰۰۰ اجرای فاز در CI، تستهای امنیتی FastAPI، پوشش Codecov |
| 🚀 **استقرار کنترلشده** | گیت تأیید دستی برای deploy، مسیر خودکار زمانبندیشده با محیط جداگانه |
| 📦 **قابل تکرار** | Docker چندمرحلهای، Foundry با پروفایلهای `ci`/`production` |
| 🔍 **قابل ممیزی** | هر PR توسط `check_workflow_secret_gates.py` اسکن میشود |

---

## 📁 ساختار پروژه


apz-ecosystem/
│
├── 📁 .github/
│   └── 📁 workflows/
│       ├── ci.yml                    # تست‌ها روی هر push/PR
│       └── deploy.yml                # استقرار با گیت تأیید
│
├── 📁 src/
│   └── APZToken.sol                  # قرارداد ERC-20
│
├── 📁 script/
│   └── DeployAPZToken.s.sol          # اسکریپت استقرار Foundry
│
├── 📁 test/
│   └── APZToken.t.sol                # تست‌های فاز و امنیتی
│
├── 📁 security/
│   ├── app.py                        # سرویس FastAPI
│   ├── requirements.txt              # وابستگی‌های Python
│   ├── Dockerfile                    # ایمیج امن چندمرحله‌ای
│   └── 📁 tests/
│       └── test_security.py          # تست‌های امنیتی pytest
│
├── 📁 scripts/
│   ├── deploy-sepolia.sh             # اسکریپت استقرار bash
│   └── check_workflow_secret_gates.py  # دروازه‌بان امنیتی
│
├── 📁 docs/
│   ├── DEPLOYMENT.md                 # راهنمای استقرار
│   └── SECURITY.md                   # سیاست امنیتی
│
├── foundry.toml                      # پیکربندی Foundry
├── remappings.txt                    # ریمپینگ‌های Foundry
├── .env.example                      # نمونهٔ متغیرهای محیطی
├── .gitignore                        # فایل‌های نادیده‌گرفته‌شده
├── LICENSE                           # مجوز MIT
└── README.md                         # همین فایل

```

---

## 🔧 پیش‌نیازها

| ابزار | نسخه | نصب |
|---|---|---|
| **Foundry** | latest | `curl -L https://foundry.paradigm.xyz \| bash` |
| **Python** | 3.11+ | `pyenv install 3.11` یا از وب‌سایت رسمی |
| **Docker** | 24+ | https://docs.docker.com/get-docker/ |
| **Git** | 2.40+ | `apt install git` یا معادل |
| **ETH تستی Sepolia** | — | [sepoliafaucet.com](https://sepoliafaucet.com) |

برای Foundry، پس از نصب:

```bash
foundryup
forge --version  # باید نسخه را چاپ کند
```

---

⚡ نصب سریع

```bash
# ۱. کلون
git clone https://github.com/USERNAME/apz-ecosystem.git
cd apz-ecosystem

# ۲. نصب OpenZeppelin
forge install OpenZeppelin/openzeppelin-contracts --no-commit

# ۳. کپی متغیرهای محیطی
cp .env.example .env
# سپس .env را ویرایش کنید (کلیدها را پر کنید)

# ۴. تست قرارداد
forge test -vvv

# ۵. تست سرویس امنیتی
cd security
pip install -r requirements.txt
pytest tests/ -v
cd ..
```

---

💰 قرارداد هوشمند APZToken

مشخصات

ویژگی مقدار
نام APZ Token
نماد APZ
اعشار ۱۸
سقف عرضه ۱٬۰۰۰٬۰۰۰٬۰۰۰ (۱ میلیارد)
عرضه اولیه ۴۰۰٬۰۰۰٬۰۰۰ (۴۰٪) به مالک اولیه
استاندارد ERC-20 + Burnable + Pausable + Permit
Solidity 0.8.20

قابلیت‌ها

قابلیت تابع دسترسی
انتقال transfer / transferFrom همه
سوزاندن burn / burnFrom همه (با مجوز)
ضرب mint فقط مالک
توقف pause / unpause فقط مالک
امضای بدون گس permit همه

اجرای تست‌ها

```bash
# اجرای کامل
forge test -vvv

# اجرا با پروفایل CI (فاز ۱۰٬۰۰۰ بار)
FOUNDRY_PROFILE=ci forge test -vvv

# فقط تست‌های امنیتی
forge test --match-test "testOnlyOwner|testMintRespectsCap" -vvv

# پوشش کد
forge coverage --report summary
```

آنالیز اندازهٔ قرارداد

```bash
forge build --sizes
# APZToken باید زیر ۲۴ کیلوبایت باشد (محدودیت EIP-170)
```

---

🛡️ سرویس امنیتی

راه‌اندازی محلی

```bash
cd security
pip install -r requirements.txt
uvicorn app:app --reload --port 8081
```

Endpoints

متد مسیر توضیح
GET /health بررسی سلامت سرویس
POST /risk/score محاسبهٔ امتیاز ریسک اپلیکیشن
POST /crypto/encrypt رمزنگاری AES-256-GCM
POST /crypto/hmac امضای HMAC-SHA256

نمونهٔ استفاده

```bash
# بررسی سلامت
curl http://localhost:8081/health

# امتیازدهی ریسک
curl -X POST http://localhost:8081/risk/score \
  -H "Content-Type: application/json" \
  -d '{
    "package_name": "com.evil.app",
    "permissions": ["READ_SMS", "CAMERA", "RECORD_AUDIO"]
  }'
```

اجرا با Docker

```bash
docker build -f security/Dockerfile -t apz-security .
docker run --rm -p 8081:8081 \
  -e SECURITY_AES_KEY=$(openssl rand -hex 32) \
  apz-security
```

---

🔨 اسکریپت‌ها

scripts/deploy-sepolia.sh — استقرار خودکار

```bash
chmod +x scripts/deploy-sepolia.sh
./scripts/deploy-sepolia.sh
```

پیش‌نیاز: .env پر شده و keystore ساخته شده (cast wallet import deployer --interactive).

scripts/check_workflow_secret_gates.py — دروازه‌بان امنیتی

```bash
pip install pyyaml
python scripts/check_workflow_secret_gates.py .
```

قواعد اعمال‌شده:

قاعده شدت توضیح
SG001 🔴 CRITICAL environment شرطی (دور زدن گیت تأیید)
SG002 🟠 HIGH environment خارج از allow-list
SG003 🔴 CRITICAL interpolation ناامن در run:
SG004 🟠 HIGH secrets.* مستقیم در run:
SG005 ℹ️ INFO تله YAML 1.1: on: → True
SG006 🔴 CRITICAL concurrency.group با context غیرمجاز
SG007 🟠 HIGH concurrency بی‌اثر (با github.sha)
SG008 ℹ️ INFO cancel-in-progress: true روی deploy
SG009 🟠 HIGH composite action بدون shell:

خروجی:

· 0 = پاک (بدون یافتهٔ مسدودکننده)
· 2 = یافتهٔ مسدودکننده یافت شد (CI fail می‌شود)

---

🤖 CI/CD

ci.yml — گیت کیفیت (روی هر PR)

```
┌─────────────────────────────────────────────┐
│  Trigger: push به main/develop, PR, manual  │
├─────────────────────────────────────────────┤
│  1. Secret Gate Static Check  (~30s)        │
│  2. Foundry Tests             (~3-5 min)    │
│  3. Security Service Tests    (~1-2 min)    │
│  4. Docker Build Verification (~2-3 min)    │
└─────────────────────────────────────────────┘
```

deploy.yml — گیت استقرار (دستی + cron)

```
┌────────────────────────────────────────────────────┐
│  Trigger: workflow_dispatch, schedule (دوشنبه‌ها)  │
├────────────────────────────────────────────────────┤
│  1. Preflight (تست‌ها قبل از استقرار)              │
│  2. deploy-manual   → environment: sepolia-deploy  │
│                       ⏸ Waiting for review         │
│  3. deploy-scheduled → environment: sepolia-deploy-auto │
│                       ✅ خودکار بدون توقف          │
└────────────────────────────────────────────────────┘
```

اجرای دستی استقرار

```bash
# شبیه‌سازی (بدون ارسال واقعی)
gh workflow run deploy.yml \
  -f confirm=DEPLOY \
  -f initial_owner=0xYourAddress \
  -f git_ref=main

# مشاهده وضعیت
gh run watch
```

---

🚀 استقرار روی Sepolia

گام ۱ — آماده‌سازی keystore

```bash
cast wallet import deployer --interactive
# کلید خصوصی و رمز را وارد کنید
```

گام ۲ — پیکربندی .env

```bash
SEPOLIA_RPC_URL=https://sepolia.drpc.org
ETHERSCAN_API_KEY=your_key
INITIAL_OWNER=0xYourAddress
```

گام ۳ — استقرار

```bash
# شبیه‌سازی اول (بی‌خطر)
forge script script/DeployAPZToken.s.sol:DeployAPZToken \
  --rpc-url sepolia \
  --account deployer

# استقرار واقعی + تأیید Etherscan
forge script script/DeployAPZToken.s.sol:DeployAPZToken \
  --rpc-url sepolia \
  --account deployer \
  --broadcast \
  --verify \
  -vvvv
```

گام ۴ — یافتن آدرس

پس از استقرار، آدرس قرارداد در این فایل است:

```bash
cat broadcast/DeployAPZToken.s.sol/11155111/run-latest.json
```

تنظیمات الزامی GitHub (فقط از طریق وب)

تنظیم مسیر
Environment sepolia-deploy Settings → Environments → New → Required reviewers فعال
Environment sepolia-deploy-auto Settings → Environments → New → بدون reviewer
Secret SEPOLIA_RPC_URL در هر دو محیط
Secret ETHERSCAN_API_KEY در هر دو محیط
Secret DEPLOYER_PRIVATE_KEY در هر دو محیط
Variable SEPOLIA_INITIAL_OWNER Settings → Variables → Actions

⚠️ هشدار: هر دو environment را قبل از اولین اجرای deploy بسازید. در غیر این صورت GitHub آن‌ها را auto-create می‌کند و گیت تأیید بی‌صدا دور زده می‌شود.

---

🔐 گیت‌های امنیتی

پروژه از پنج لایهٔ دفاعی استفاده می‌کند:

```
Layer 1: Branch protection       → هر PR نیازمند review
Layer 2: Required status checks  → CI باید سبز باشد
Layer 3: Secret Gate             → workflowها اسکن می‌شوند
Layer 4: Environment protection  → deploy نیازمند تأیید دستی
Layer 5: Secret isolation        → کلیدها فقط در environment secrets
```

تست لایه‌ها

```bash
# لایه ۳ — دروازه‌بان
python scripts/check_workflow_secret_gates.py .
# انتظار: total: 2 | blocking: 0 (فقط SG005 INFO برای هر فایل)

# لایه ۴ — گیت تأیید
gh workflow run deploy.yml -f confirm=DEPLOY -f initial_owner=0x...
# انتظار: job deploy-manual در وضعیت "Waiting for review"
```

---

🧑‍💻 توسعه

ساختار branching

شاخه کاربرد
main نسخه پایدار، محافظت‌شده
develop ادغام تغییرات
feature/* قابلیت جدید
fix/* رفع باگ

جریان کار

```bash
# ۱. شاخه جدید
git checkout -b feature/my-feature

# ۲. توسعه + تست محلی
forge test -vvv
cd security && pytest tests/ -v && cd ..

# ۳. فرمت
forge fmt

# ۴. اسکن امنیتی
python scripts/check_workflow_secret_gates.py .

# ۵. commit
git add .
git commit -m "feat: add my feature"

# ۶. push و ایجاد PR
git push origin feature/my-feature
```

اجرای کامل CI به‌صورت محلی

```bash
# نصب act (اختیاری)
brew install act  # یا از https://github.com/nektos/act

# اجرای ci.yml
act -j secret-gate-check
act -j foundry-test
act -j security-test
```

پروفایل‌های Foundry

پروفایل کاربرد فاز
default توسعه روزمره ۲۵۶
ci اجرا در CI ۱۰٬۰۰۰
production بیلد نهایی (via-IR) —

```bash
FOUNDRY_PROFILE=ci forge test         # پروفایل CI
FOUNDRY_PROFILE=production forge build  # بیلد بهینه
```

---

🔒 سیاست امنیتی

گزارش آسیب‌پذیری

هرگز آسیب‌پذیری امنیتی را در Issue عمومی گزارش نکنید. به این آدرس ایمیل بزنید:

📧 security@apz-ecosystem.example (PGP key در docs/SECURITY.md)

انتظار می‌رود:

· پاسخ اولیه در کمتر از ۴۸ ساعت
· ارزیابی آسیب‌پذیری در کمتر از ۷ روز
· patch در کمتر از ۳۰ روز (بسته به شدت)

دامنهٔ پوشش

✅ در دامنه:

· قرارداد APZToken.sol
· سرویس FastAPI در security/
· workflowهای CI/CD
· اسکریپت‌های استقرار

❌ خارج از دامنه:

· سرویس‌های شخص ثالث (Etherscan, Codecov)
· زیرساخت GitHub Actions

چک‌لیست امنیتی PR

قبل از ارسال PR، این موارد را بررسی کنید:

☐ هیچ .env یا کلید خصوصی در commit نیست
☐ forge test -vvv پاس می‌شود
☐ pytest tests/ -v پاس می‌شود
☐ python scripts/check_workflow_secret_gates.py . پاس می‌شود
☐ forge fmt --check پاس می‌شود
☐ هیچ print() یا console.log() حاوی secret نیست
☐ اگر workflow تغییر کرد: هیچ environment شرطی اضافه نشده
☐ اگر secret جدید: در environment (نه repository) تعریف می‌شود

جزئیات بیشتر در docs/SECURITY.md.

---

📚 مستندات تکمیلی

سند توضیح
docs/DEPLOYMENT.md راهنمای گام‌به‌گام استقرار
docs/SECURITY.md سیاست امنیتی و PGP key
src/APZToken.sol قرارداد هوشمند (NatSpec کامل)
security/app.py سرویس FastAPI (docstring کامل)

---

🤝 مشارکت

1. Fork کنید
2. شاخه بسازید (feature/amazing-feature)
3. Commit کنید (git commit -m 'feat: add amazing feature')
4. Push کنید (git push origin feature/amazing-feature)
5. Pull Request باز کنید

قبل از PR:

☐ تست‌های محلی پاس می‌شوند
☐ forge fmt اجرا شده
☐ دروازه‌بان امنیتی پاس شده
☐ مستندات به‌روز شده (در صورت نیاز)

---

📄 مجوز

این پروژه تحت مجوز MIT منتشر شده است.

```
MIT License

Copyright (c) 2026 APZ

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

<div align="center">

ساخته شده با ❤️ توسط تیم APZ
