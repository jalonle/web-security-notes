# 暴力破解 Brute Force · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：利用sql注入，用户名写admin' #使得拼接后为user=’admin’#查询后只返回1行admin记录，满足mysqli_num_rows(result)==1

## Medium

- Medium：转义了单引号。使用bp直接爆破

## High

- High：High 等级加入了 Anti-CSRF token（user_token）。每次请求必须先 GET 登录页拿到本次会话的 token，再带着正确的 token 提交，否则直接拒绝。由于 token 每次刷新，手工爆破不可行，需要“先取 token 再爆破”的自动化脚本burte.py

## Impossible

- Impossible：Impossible 等级展示了正确做法：• 使用 PDO 预编译语句（Prepared Statement），参数与 SQL 结构完全分离，SQL 注入彻底失效；• 登录失败后 sleep(2) 延迟 2 秒，拖慢爆破速度；• 连续失败 3 次锁定账号 15 分钟（LOCK_OUT_TIME），直接终止暴力破解。这三条分别对应面试中的标准答案：参数化查询防注入、速率限制（Rate Limiting）、账号锁定（Account Lockout），再加验证码（CAPTCHA）与多因素认证（MFA）就是完整的认证安全体系。
