# 文件包含 File Inclusion · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：利用目录穿越读取系统任意文件。绝对地址，相对地址均可

## Medium

- Medium：Medium 把 http://、https://、../、..\ 都替换为空（各自一次）。但 str_replace 只做“一次替换且不递归”，于是双写即可绕过：即….//，hthttp://tp://

## High

- High： if( !fnmatch( "file*", $file ) && $file != "include.php" )，使用file协议直接读取 本地文件

## Impossible

- Impossible：Impossible 用白名单数组：只允许 include.php、file1.php、file2.php、file3.php 四个固定页面，其他一律退出。白名单彻底杜绝了路径与协议的可控性，是文件包含漏洞的标准修复方案。
