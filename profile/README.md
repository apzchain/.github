## Hi there 👋

<!--
**apzchain/.github** is a ✨ _special_ ✨ repository because its `profile/README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
# ⛓️ APZ-CHAIN

**شبکه‌ی عمومی غیرمتمرکز تحت برند Asanpardaz Zagros**

## 🚀 چشم‌انداز ما
ایجاد بستری امن، مقیاس‌پذیر و متن‌باز برای انتشار قراردادهای هوشمند، مدیریت دارایی‌های دیجیتال و حکمرانی جامعه‌محور.

## ✨ ویژگی‌های کلیدی
- **هسته‌ی BFT PoS** الهام‌گرفته از Tendermint → نهایی‌سازی سریع و کارمزد پایین
- **ماشین مجازی EVM** پشتیبانی کامل از قراردادهای Solidity (سازگار با اتریوم)
- **توکن بومی APZ** برای کارمزد، پاداش استیک، رأی‌دهی و دسترسی به امکانات ویژه
- **کیف‌پول رسمی** وب‌اکستنشن + موبایل + SDK جاوااسکریپت برای توسعه‌دهندگان
- **ذخیره‌سازی غیرمتمرکز** ارجاع هش در زنجیره به IPFS/Arweave برای فایل‌ها و متادیتا
- **پشتیبانی هوشمند** موتور مبتنی بر DeepSeek AI برای راهنمایی و عیب‌یابی خودکار
- **حکمرانی کاربرمحور** رأی‌گیری روی پیشنهادات و تخصیص خزانه

APZ-Chain یک زنجیره‌ی بلاک‌چینی مبتنی بر اتریوم مجازی (EVM) با توکن بومی APZ، استیکینگ، حاکمیت، API احراز هویت، ایندکسر و رابط کاربری وب است. هدف اصلی، آموزش آسان و ایجاد یک اکوسیستم غیرمتمرکز برای محتوای آموزشی و تعامل کاربران است.

## 📁 ساختار نهایی پروژه
apz-chain/
├── contracts/
│   ├── APZToken.sol
│   ├── Staking.sol
│   ├── Governance.sol
│   ├── hardhat.config.js
│   ├── package.json
│   ├── .echidna.yaml
│   └── test/
│       ├── token.test.js
│       ├── staking.test.js
│       ├── governance.test.js
│       ├── edgecases.test.js
│       ├── fuzz.test.js
│       ├── fuzz.seeded.test.js
│       └── FuzzStaking.t.sol
├── apps/
│   ├── api/
│   │   ├── package.json
│   │   ├── .env.example
│   │   └── src/
│   │       ├── server.js
│   │       └── routes/
│   │           └── tickets.js
│   ├── indexer/
│   │   ├── package.json
│   │   └── src/index.js
│   └── web/
│       ├── package.json
│       ├── README.md
│       └── pages/
│           ├── index.js
│           ├── api/tracks.js
│           ├── videos.js
│           ├── community.js
│           ├── support.js
│           └── register.js
├── docs/
│   ├── philosophy/easy-learning.md
│   └── education/
│       ├── sapnfc.md
│       ├── models.md
│       ├── school.md
│       ├── ticket.md
│       ├── reddit.md
│       ├── discord.md
│       ├── nef.md
│       └── en/
│           ├── sapnfc.md
│           ├── models.md
│           ├── school.md
│           ├── ticket.md
│           ├── reddit.md
│           ├── discord.md
│           └── nef.md
├── scripts/
│   ├── bootstrap-all.sh
│   ├── helm-bootstrap.sh
│   ├── generate-genesis.sh
│   └── bootstrap-validator.sh
├── infra/
│   ├── docker/
│   │   ├── node.Dockerfile
│   │   ├── indexer.Dockerfile
│   │   └── api.Dockerfile
│   ├── helm/
│   │   ├── node/
│   │   ├── indexer/
│   │   └── api/
│   └── devnet/docker-compose.yml
├── systemd/apz-node.service
├── openapi.yaml
├── genesis.json
├── README.md
├── .gitignore
└── .github/workflows/
    ├── contracts-ci.yml
    ├── fuzz-foundry-echidna.yml
    ├── ci-ghcr.yml
    └── ci-dockerhub.yml
