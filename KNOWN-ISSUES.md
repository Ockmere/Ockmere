# Known limitations · 已知限制

These notes apply to the 0.19.3 candidate. There is no public download.

- The endpoint and integration fixes cover specific cases. Very narrow, oscillating or poorly scaled features can still escape numerical searches. An inconclusive calculation may return no answer. A blank result does not mean zero. Compare important results against an independent method and check the interval and scale. Four-component vectors have limited support.
- Links now display common fractional values on whole-step sliders. Long decimals may still display fewer digits than the calculation uses.
- Existing web and print exports retain their original labels and headings. Regenerate them and check the language before sharing.
- The website’s small equation editor supports a subset of the desktop tools. Multiline structures, chemistry, equation tags, and diagrams have limitations. The catalog shows all 407 forms.
- Arabic text runs right to left, but the window layout is not mirrored. Screen reader and Windows 10 compatibility need more testing.

## 简体中文

- 本次修正了特定端点极值与积分案例。极窄、快速振荡或尺度悬殊的变化仍可能漏检。无法确认时，计算可能不给出结果，空白不能当作零。重要结论请用其他方法复核，并检查区间和尺度。四分量向量的支持有限。
- 整数步长滑块现在能显示链接设定的常用小数。较长小数的显示位数仍可能少于计算采用的位数。
- 已有的网页和打印文件会保留原来的控件语言和标题。分享前请重新导出并检查文稿语言。
- 官网微型公式编辑器只演示部分工具。多行结构、化学式、公式编号和交换图等有局限。完整目录列出 407 项。
- 阿拉伯文从右到左排版，窗口布局未镜像。读屏软件与 Windows 10 兼容性仍需验证。
