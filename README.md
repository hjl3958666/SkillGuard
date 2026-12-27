# SkillGuard — 技能守卫 · 先审后装

**Audit any AI agent skill for malware, trojans and viruses before you install it.**
**安装任何 AI 技能前，先审一遍有没有木马病毒恶意程序。**

## Support / 支持作者

SkillGuard is free and open source. If it helped you avoid a malicious skill, you can buy the author a coffee — completely voluntary, thank you!
SkillGuard 免费开源。如果它帮你避开了一个带毒的技能，欢迎请作者喝杯咖啡，完全自愿，感谢支持！

| Alipay / 支付宝 | WeChat Pay / 微信支付 |
| :---: | :---: |
| <img src="./alipay-qr.jpg" alt="Alipay QR code" width="180"> | <img src="./wechat-pay-qr.jpg" alt="WeChat Pay QR code" width="180"> |

## What it does / 这是干什么的

Many skills on GitHub / skills.sh now hide credential stealers, cookie/wallet theft, keyloggers, miners, ransomware, reverse shells, download-and-execute payloads, obfuscated code and hidden prompt injection. This skill makes your agent audit first, install later:

1. Check the source (author, stars, age, typosquatting, supply-chain signals)
2. Read the full SKILL.md — including hidden Unicode / prompt injection
3. Scan every file against a malware signature library: credential & cookie & wallet theft, keylogging, screenshots, mining, ransomware, reverse shell/C2, supply-chain & typosquat packages, postinstall scripts, obfuscation/encoding, binaries & macros, download-and-execute, persistence, privilege escalation / UAC bypass, disabling antivirus
4. Run read-only grep scans; hash binaries (SHA-256) and look hashes up on VirusTotal
5. Check dependencies and match permissions to claimed features
6. Sandbox-test with fake data and dynamic observation (processes, network, file changes, CPU)
7. Risk score → verdict: **Safe / Suspicious / Reject**
8. Install only after user approval

从 GitHub 下载的 skill 可能藏窃密、cookie/钱包窃取、键盘记录、截屏、挖矿、勒索、反弹 shell/C2、供应链投毒、远程下载执行、二进制/宏、持久化、提权绕 UAC、关杀软、混淆代码和隐藏提示注入。这个技能让助手先查来源、全文读、按恶意特征库逐个审、机扫+哈希查毒、查依赖权限、沙箱动态观察，给出风险评分和「安全 / 可疑 / 拒绝」结论，你批准才安装。

## Install / 安装用法

Copy `SKILL.md` into your agent's custom skills folder, e.g.:

```
custom-skills/skill_security_audit/SKILL.md
```

Then tell your agent: *"Audit this skill before installing: <repo URL>"*
然后对助手说：「装这个 skill 前先按安全审计查一遍：<仓库地址>」

## Files / 文件

- `SKILL.md` — the skill itself / 技能本体
- `README.md` — this file
- `LICENSE` — MIT

## License
MIT — free to use, copy, and modify.
