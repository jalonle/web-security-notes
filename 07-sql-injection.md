# SQL 注入 SQL Injection · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：无任何过滤，闭合引号后加上想要得到的信息例如‘1=1 #展示所有信息，-1' union select user,password from users#显示用户名密码

## Medium

- Medium：过滤了引号且前端只能选择不能输入，使用bp拦截添加想要知道的信息，再放行即可得到

## High

- High：改变原来的直接输入，改为新窗口输入，并且屏蔽了报错注入，但本质与low一致，不过无法post，get

## Impossible

- Impossible：校验user_token，token 非法直接停止执行，获取 GET 参数id，is_numeric()判断是否为数字，不是数字直接跳过查询，是数字 → intval强制转为整数，PDO 预编译，绑定整型参数执行 SQL，查询返回刚好 1 条记录，才展示姓名信息
