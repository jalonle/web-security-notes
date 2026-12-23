# DVWA 靶场通关心得（Low → High → Impossible）

> 这份笔记只收录我在 DVWA 靶场实操过程中标记的个人心得，按漏洞模块整理；原文中的口语化表达、个人绕过思路与草稿记录均原样保留。  
> 仅限在已授权的本地靶场环境中使用。

## 目录

- 第4章 暴力破解（Brute Force）
- 第5章 命令注入（Command Injection）
- 第6章 跨站请求伪造（CSRF）
- 第7章 文件包含（File Inclusion）
- 第8章 文件上传（File Upload）
- 第9章 不安全的验证码（Insecure CAPTCHA）
- 第10章 SQL 注入（SQL Injection）
- 第11章 SQL 盲注（Blind SQL Injection）
- 第12章 反射型 XSS（Reflected XSS）
- 第13章 存储型 XSS（Stored XSS）
- 第14章 DOM 型 XSS（DOM Based XSS）
- 第15章 弱会话 ID（Weak Session IDs）
- 第16章 CSP 绕过（Content Security Policy Bypass）

---

## 第4章 暴力破解（Brute Force）

- Low：利用sql注入，用户名写admin' #使得拼接后为user=’admin’#查询后只返回1行admin记录，满足mysqli_num_rows(result)==1
- Medium：转义了单引号。使用bp直接爆破
- High：High 等级加入了 Anti-CSRF token（user_token）。每次请求必须先 GET 登录页拿到本次会话的 token，再带着正确的 token 提交，否则直接拒绝。由于 token 每次刷新，手工爆破不可行，需要“先取 token 再爆破”的自动化脚本burte.py
- Impossible：Impossible 等级展示了正确做法：• 使用 PDO 预编译语句（Prepared Statement），参数与 SQL 结构完全分离，SQL 注入彻底失效；• 登录失败后 sleep(2) 延迟 2 秒，拖慢爆破速度；• 连续失败 3 次锁定账号 15 分钟（LOCK_OUT_TIME），直接终止暴力破解。这三条分别对应面试中的标准答案：参数化查询防注入、速率限制（Rate Limiting）、账号锁定（Account Lockout），再加验证码（CAPTCHA）与多因素认证（MFA）就是完整的认证安全体系。

## 第5章 命令注入（Command Injection）

- Low：无过滤，直接拼接命令，任意分隔符均可注入。
- Medium：黑名单过滤 ; &&，过滤不全，可用 | & || 绕过。
- High：强化黑名单，但只过滤 |+空格，无空格 | 即可绕过。
- Impossible：IP 白名单正则 + 命令参数转义，彻底无法注入。

## 第6章 跨站请求伪造（CSRF）

- Low：直接构造恶意链接：攻击者把上面这个 URL 发给已登录的受害者，受害者一点击，密码就被改成 123456。medium：访问会校验referer，使用bp拦截更改Referer: <http://127.0.0.1/DVWA/vulnerabilities/csrf/High：必须搭配> XSS 存储型漏洞 XSS 在受害者浏览器页面内执行 JS（同域！不受同源策略限制）
- JS 读取当前页面 HTML 里的user_token
- JS 拿到 token + 自带 Cookie，直接发包修改密码
- 单独 CSRF 无法攻击，必须 XSS + CSRF 组合利用。
- Impossible：除 token 外，增加旧密码校验。就算 XSS 拿到 token，不知道原密码，依然无法修改密码。

## 第7章 文件包含（File Inclusion）

- Low：利用目录穿越读取系统任意文件。绝对地址，相对地址均可
- Medium：Medium 把 http://、https://、../、..\ 都替换为空（各自一次）。但 str_replace 只做“一次替换且不递归”，于是双写即可绕过：即….//，hthttp://tp://
- High： if( !fnmatch( "file*", $file ) && $file != "include.php" )，使用file协议直接读取 本地文件
- Impossible：Impossible 用白名单数组：只允许 include.php、file1.php、file2.php、file3.php 四个固定页面，其他一律退出。白名单彻底杜绝了路径与协议的可控性，是文件包含漏洞的标准修复方案。

## 第8章 文件上传（File Upload）

- Low：直接上传文件shell.php通过访问这个文件然后在后面加上恶意代码获取信息
- Medium：校验content-type，使用bp更改为image/jpeg
- High：校验后缀。使shell.php跟一个图片cat为一个image。上传
- Impossible：白名单 + 内容校验 + 重编码 + 随机文件名 + 上传目录禁止执行脚本。

## 第9章 不安全的验证码（Insecure CAPTCHA）

- Low：用bp直接跳转step2.跳过step1验证码
- Medium：用bp直接修改到step2修改passed_captche=ture，使step1的验证码校验失效利用了服务器仅仅保留captche的值
- High：设置了token，避免了csrf攻击。但本身代码中有除了验证码第二个绕过方式，使agent等于reCAPTCHA,添加post。$\_POST[ 'g-recaptcha-response' ] == 'hidd3n_valu3'
- Impossible：校验 CSRF token、强制验证原密码、移除后门、PDO 防 SQL 注入；不存在任何漏洞，无法绕过。

## 第10章 SQL 注入（SQL Injection）

- Low：无任何过滤，闭合引号后加上想要得到的信息例如‘1=1 #展示所有信息，-1' union select user,password from users#显示用户名密码
- Medium：过滤了引号且前端只能选择不能输入，使用bp拦截添加想要知道的信息，再放行即可得到
- High：改变原来的直接输入，改为新窗口输入，并且屏蔽了报错注入，但本质与low一致，不过无法post，get
- Impossible：校验user_token，token 非法直接停止执行，获取 GET 参数id，is_numeric()判断是否为数字，不是数字直接跳过查询，是数字 → intval强制转为整数，PDO 预编译，绑定整型参数执行 SQL，查询返回刚好 1 条记录，才展示姓名信息

## 第11章 SQL 盲注（Blind SQL Injection）

- Low：借用ASCII，substr，length判断猜测想知道的信息，可借用py脚本或bp爆破，例如Blind.py
- Medium：字符型改为数字型只能选择不能输入，使用bp即可，同理10章sql注入，用脚本的话需要修改为post请求
- High：将真正的参数放在cookie，post的id迷惑。采用新页面输入，增加随机sleep不能时间盲注，但本质与low一致
- Impossible：增加 CSRF 令牌验证，使用is_numeric与intval强校验输入为数字，采用 PDO 预编译语句绑定参数，用户输入无法参与 SQL 语句构造，彻底防御布尔盲注与 SQL 注入。

## 第12章 反射型 XSS（Reflected XSS）

- Low：无任何防御构造恶意链接，诱导受害者点击url，可获取cookie等敏感信息
- Medium：仅仅将`<script>`替换为空，① 大小写敏感可绕过；② 单次替换可双写绕过；③ 只防 script 标签防不住其他标签的事件属性。这再次印证：过滤 XSS 必须用“输出编码”（htmlspecialchars）而不是“删除关键字”。
- High：High 用正则 /<(.*)s(.*)c(.*)r(.*)i(.*)p(.*)t(.\*)/i 过滤，任何包含 s-c-r-i-p-t 字母序列的标签头都会被删（且忽略大小写），script 相关标签被封死。但正则只针对 <...script...> 形式，img/svg/body/iframe/input/a 等标签的 onerror、onload、onfocus、onclick 等事件属性都可以执行 JS
- Impossible：Impossible 使用 htmlspecialchars($name, ENT_QUOTES) 对输出编码：< > & 以及单双引号等字符被转义为实体，浏览器只把它当文本显示，不可能再解析为标签或属性。这是 XSS 防御的标准答案：输入校验（可选）+ 输出编码（必须）。

## 第13章 存储型 XSS（Stored XSS）

- Low：直接在留言框写恶意代码，任何人访问都会触发
- Medium：同理反射型xss仅仅替换小写`<script>`
- High：同理反射型xss。不使用script即可，img等都可
- Impossible：Impossible 对 name 和 message 全部使用 htmlspecialchars 转义，且限制长度、校验输入内容（如 XSS 检测正则），入库前后双重把关，存储型 XSS 被彻底消除。

## 第14章 DOM 型 XSS（DOM Based XSS）

- Low：同理前面
- Medium：过滤大小写script，但可通过其他标签
- High：白名单校验仅仅可以通过已设定的四个，利用 URL 片段#（fragment），# 后的内容不会传递给后端 PHP 做校验，但浏览器前端 JS 可以读取地址栏的哈希部分。
- Impossible：更换前端安全 API，无论什么 payload，标签都不会被解析，DOM XSS 彻底修复。

## 第15章 弱会话 ID（Weak Session IDs）

- 猜规律

## 第16章 CSP 绕过（Content Security Policy Bypass）

- Low：后端自动包一层 `<script src='输入'></script>`，只能填 URL，不能写完整标签，设置白名单只允许从这些域名加载外部 JS；禁止直接内联脚本`<script>alert(1)</script>`。
- Medium：CSP 中nonce（一次性令牌）和unsafe-inline共存：现代浏览器优先废弃 unsafe-inline，内联脚本必须携带匹配 nonce 才能执行，没有令牌脚本不会执行
- High：页面移除前端输入框，但是后端仍然接收 POST 参数 include，存在 HTML 注入。CSP 策略script-src 'self'，禁止外部 JS 和普通内联 script 标签；利用事件处理器注入代码，覆写全局回调函数solveSum，借助页面自带的 JSONP 调用实现 CSP 绕过。
- High：只允许加载当前站点（同域）的 JS 脚本；禁止所有外部域名 JS，新版浏览器默认拦截普通内联`<script>alert(1)</script>`（没有unsafe-inline、没有 nonce）。
- 点击 Solve the sum 按钮，执行clickButton()
- JS 动态创建`<script>`标签，src指向同域 jsonp.php，回调函数名固定是solveSum
- jsonp.php 返回 solveSum({"answer":"15"})
- 浏览器执行solveSum({"answer":"15"})，把 15 写入页面 span
- 页面没有输入框，前端无法提交 include 参数；但是后端代码仍然存在if (isset($\_POST['include']))，只要 POST 包里带 include 参数，就会把内容拼进页面 HTML。
- 使用bp拦截改写为post重写callback，
- `include=<svg onload=solveSum=()=>alert(1)>`
- 但并未实现
- Impossible：JSONP 请求写死调用solveSum函数，callback 不再由用户控制；配合严格 CSP 策略，无法注入 JS 执行，不存在 CSP 绕过漏洞。
