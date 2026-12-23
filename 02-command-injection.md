# 命令注入 Command Injection · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：无过滤，直接拼接命令，任意分隔符均可注入。

## Medium

- Medium：黑名单过滤 ; &&，过滤不全，可用 | & || 绕过。

## High

- High：强化黑名单，但只过滤 |+空格，无空格 | 即可绕过。

## Impossible

- Impossible：IP 白名单正则 + 命令参数转义，彻底无法注入。
