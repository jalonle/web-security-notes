# 反射型 XSS Reflected XSS · 个人心得

[← 返回总目录](../README.md)

---

## Low

- Low：无任何防御构造恶意链接，诱导受害者点击url，可获取cookie等敏感信息

## Medium

- Medium：仅仅将`<script>`替换为空，① 大小写敏感可绕过；② 单次替换可双写绕过；③ 只防 script 标签防不住其他标签的事件属性。这再次印证：过滤 XSS 必须用“输出编码”（htmlspecialchars）而不是“删除关键字”。

## High

- High：High 用正则 /<(.*)s(.*)c(.*)r(.*)i(.*)p(.*)t(.*)/i 过滤，任何包含 s-c-r-i-p-t 字母序列的标签头都会被删（且忽略大小写），script 相关标签被封死。但正则只针对 <...script...> 形式，img/svg/body/iframe/input/a 等标签的 onerror、onload、onfocus、onclick 等事件属性都可以执行 JS

## Impossible

- Impossible：Impossible 使用 htmlspecialchars($name, ENT_QUOTES) 对输出编码：< > & 以及单双引号等字符被转义为实体，浏览器只把它当文本显示，不可能再解析为标签或属性。这是 XSS 防御的标准答案：输入校验（可选）+ 输出编码（必须）。
