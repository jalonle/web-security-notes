# SQL 盲注 Blind SQL Injection · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：借用ASCII，substr，length判断猜测想知道的信息，可借用py脚本或bp爆破，例如Blind.py

## Medium

- Medium：字符型改为数字型只能选择不能输入，使用bp即可，同理10章sql注入，用脚本的话需要修改为post请求

## High

- High：将真正的参数放在cookie，post的id迷惑。采用新页面输入，增加随机sleep不能时间盲注，但本质与low一致

## Impossible

- Impossible：增加 CSRF 令牌验证，使用is_numeric与intval强校验输入为数字，采用 PDO 预编译语句绑定参数，用户输入无法参与 SQL 语句构造，彻底防御布尔盲注与 SQL 注入。
