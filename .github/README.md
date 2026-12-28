# Chinese Resume in Typst

中文简历排版模板。仓库包含模板 `template.typ` 和可复用的 SVG 图标，不包含真实简历或个人资料。

在项目根目录新建 `local-resume.typ`，例如：

```typst
#import "template.typ": resume

#show: resume.with([= 示例简历], [求职方向：软件开发])

== 项目经历
- 用一句话描述项目目标、个人贡献与可验证的结果。
```

运行 `typst compile local-resume.typ` 生成 PDF。中文排版建议安装 Noto Sans CJK SC；在 macOS 上模板也会尝试使用 PingFang SC。个人简历及其 PDF 默认被 Git 忽略。
