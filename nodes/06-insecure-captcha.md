# 不安全的验证码 Insecure CAPTCHA · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：用bp直接跳转step2.跳过step1验证码

## Medium

- Medium：用bp直接修改到step2修改passed_captche=ture，使step1的验证码校验失效利用了服务器仅仅保留captche的值

## High

- High：设置了token，避免了csrf攻击。但本身代码中有除了验证码第二个绕过方式，使agent等于reCAPTCHA,添加post。$_POST[ 'g-recaptcha-response' ] == 'hidd3n_valu3'

## Impossible

- Impossible：校验 CSRF token、强制验证原密码、移除后门、PDO 防 SQL 注入；不存在任何漏洞，无法绕过。
