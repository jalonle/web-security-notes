# 存储型 XSS Stored XSS · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：直接在留言框写恶意代码，任何人访问都会触发

## Medium

- Medium：同理反射型xss仅仅替换小写`<script>`

## High

- High：同理反射型xss。不使用script即可，img等都可

## Impossible

- Impossible：Impossible 对 name 和 message 全部使用 htmlspecialchars 转义，且限制长度、校验输入内容（如 XSS 检测正则），入库前后双重把关，存储型 XSS 被彻底消除。
