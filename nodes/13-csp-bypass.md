# CSP 绕过 CSP Bypass · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：后端自动包一层 `<script src='输入'></script>`，只能填 URL，不能写完整标签，设置白名单只允许从这些域名加载外部 JS；禁止直接内联脚本`<script>alert(1)</script>`。

## Medium

- Medium：CSP 中nonce（一次性令牌）和unsafe-inline共存：现代浏览器优先废弃 unsafe-inline，内联脚本必须携带匹配 nonce 才能执行，没有令牌脚本不会执行

## High

- High：页面移除前端输入框，但是后端仍然接收 POST 参数 include，存在 HTML 注入。CSP 策略script-src 'self'，禁止外部 JS 和普通内联 script 标签；利用事件处理器注入代码，覆写全局回调函数solveSum，借助页面自   带的 JSONP 调用实现 CSP 绕过。
       只允许加载当前站点（同域）的 JS 脚本；禁止所有外部域名 JS，新版浏览器默认拦截普通内联`<script>alert(1)</script>`（没有unsafe-inline、没有 nonce）。
       点击 Solve the sum 按钮，执行clickButton()
       JS 动态创建`<script>`标签，src指向同域 jsonp.php，回调函数名固定是solveSum
       jsonp.php 返回 solveSum({"answer":"15"})
       浏览器执行solveSum({"answer":"15"})，把 15 写入页面 span
       页面没有输入框，前端无法提交 include 参数；但是后端代码仍然存在if (isset($_POST['include']))，只要 POST 包里带 include 参数，就会把内容拼进页面 HTML。
       使用bp拦截改写为post重写callback，
       `include=<svg onload=solveSum=()=>alert(1)>`
       但并未实现
## Impossible

- Impossible：JSONP 请求写死调用solveSum函数，callback 不再由用户控制；配合严格 CSP 策略，无法注入 JS 执行，不存在 CSP 绕过漏洞。

## 补充记录


