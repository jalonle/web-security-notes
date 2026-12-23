# 跨站请求伪造 CSRF · 个人心得

[← 返回总目录](../README.md)

---

## Low / Medium / High

- Low：直接构造恶意链接：攻击者把上面这个 URL 发给已登录的受害者，受害者一点击，密码就被改成 123456。
- medium：访问会校验referer，使用bp拦截更改Referer: http://127.0.0.1/DVWA/vulnerabilities/csrf/
- High：必须搭配 XSS 存储型漏洞 XSS 在受害者浏览器页面内执行 JS（同域！不受同源策略限制）
        JS 读取当前页面 HTML 里的user_token
        JS 拿到 token + 自带 Cookie，直接发包修改密码
        单独 CSRF 无法攻击，必须 XSS + CSRF 组合利用。

## Impossible

- Impossible：除 token 外，增加旧密码校验。就算 XSS 拿到 token，不知道原密码，依然无法修改密码。


