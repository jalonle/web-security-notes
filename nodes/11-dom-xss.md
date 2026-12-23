# DOM 型 XSS DOM Based XSS · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：同理前面

## Medium

- Medium：过滤大小写script，但可通过其他标签

## High

- High：白名单校验仅仅可以通过已设定的四个，利用 URL 片段#（fragment），# 后的内容不会传递给后端 PHP 做校验，但浏览器前端 JS 可以读取地址栏的哈希部分。

## Impossible

- Impossible：更换前端安全 API，无论什么 payload，标签都不会被解析，DOM XSS 彻底修复。
