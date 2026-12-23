# 文件上传 File Upload · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：直接上传文件shell.php通过访问这个文件然后在后面加上恶意代码获取信息

## Medium

- Medium：校验content-type，使用bp更改为image/jpeg

## High

- High：校验后缀。使shell.php跟一个图片cat为一个image。上传

## Impossible

- Impossible：白名单 + 内容校验 + 重编码 + 随机文件名 + 上传目录禁止执行脚本。
