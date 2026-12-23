# DVWA 靶场通关心得（Low → High → Impossible）

> 本仓库只收录我在 DVWA 靶场实操时以**黄色高亮 + 加粗**标记的个人心得，按漏洞模块拆分为独立笔记，存放在 `nodes` 文件夹中，共 **59 段 / 13 个模块**。原文表达均原样保留。  
> 仅限在已授权的本地靶场环境中使用，请勿用于未授权目标。

---

## 模块目录

| #  | 漏洞模块                                                          | 包含分级                            | 条数 |
| -- | ------------------------------------------------------------- | ------------------------------- | -- |
| 01 | [暴力破解 Brute Force](nodes/01-brute-force.md)                   | Low、Medium、High、Impossible      | 4  |
| 02 | [命令注入 Command Injection](nodes/02-command-injection.md)       | Low、Medium、High、Impossible      | 4  |
| 03 | [跨站请求伪造 CSRF](nodes/03-csrf.md)                               | Low/Medium/High、Impossible、补充记录 | 5  |
| 04 | [文件包含 File Inclusion](nodes/04-file-inclusion.md)             | Low、Medium、High、Impossible      | 4  |
| 05 | [文件上传 File Upload](nodes/05-file-upload.md)                   | Low、Medium、High、Impossible      | 4  |
| 06 | [不安全的验证码 Insecure CAPTCHA](nodes/06-insecure-captcha.md)      | Low、Medium、High、Impossible      | 4  |
| 07 | [SQL 注入 SQL Injection](nodes/07-sql-injection.md)             | Low、Medium、High、Impossible      | 4  |
| 08 | [SQL 盲注 Blind SQL Injection](nodes/08-blind-sql-injection.md) | Low、Medium、High、Impossible      | 4  |
| 09 | [反射型 XSS Reflected XSS](nodes/09-reflected-xss.md)            | Low、Medium、High、Impossible      | 4  |
| 10 | [存储型 XSS Stored XSS](nodes/10-stored-xss.md)                  | Low、Medium、High、Impossible      | 4  |
| 11 | [DOM 型 XSS DOM Based XSS](nodes/11-dom-xss.md)                | Low、Medium、High、Impossible      | 4  |
| 12 | [弱会话 ID Weak Session IDs](nodes/12-weak-session-ids.md)       | 补充记录                            | 1  |
| 13 | [CSP 绕过 CSP Bypass](nodes/13-csp-bypass.md)                   | Low、Medium、High、Impossible、补充记录 | 13 |

## 文件清单

```text
web-security-notes/
├── README.md                 # 本页：总目录与索引
└── nodes/
    ├── 01-brute-force.md
    ├── 02-command-injection.md
    ├── 03-csrf.md
    ├── 04-file-inclusion.md
    ├── 05-file-upload.md
    ├── 06-insecure-captcha.md
    ├── 07-sql-injection.md
    ├── 08-blind-sql-injection.md
    ├── 09-reflected-xss.md
    ├── 10-stored-xss.md
    ├── 11-dom-xss.md
    ├── 12-weak-session-ids.md
    └── 13-csp-bypass.md
```
