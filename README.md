# Origin Profile Plots

通过 Codex 对话引导用户从 Excel 选择工作表、样品组、绘图列、背景区间和颜色，自动导入 Windows Origin 并绘图；可选 EMF 导出和 CorelDRAW 排版。

## 安装

将本仓库下载为 ZIP，解压后把包含 `SKILL.md`、`example.json` 和 `references/` 的文件夹命名为 `origin-profile-plots`，放入个人 Codex skills 目录（Windows 通常为 `%USERPROFILE%\.codex\skills\`）。下一轮对话调用 `$origin-profile-plots`。

## 使用

提供 Excel，然后说：

> 使用 $origin-profile-plots，读取这个Excel，一步步询问我需要的设置，再自动导入Origin画图。

流程：识别数据 → 选择内容 → 是否填充背景 → 输入边界及颜色 → 确认设置 → 导入Origin、绘图和核验。

边界示例：TP1 为 `0 3 7 20 34`，TP2 为 `0 4 8 23 38`。会询问边界代表实际X值、样品编号还是连续序号。

默认同色6号实心圆、完整连续样品标签；CDR采用等比缩放保持圆点正圆，中文宋体、其他字符Times New Roman。

## 环境及状态

需要本地物理 Windows、可调用的 Origin；CDR步骤另需 CorelDRAW。此仓库是代理工作流 skill，不是独立的一键绘图程序，不包含软件或实验数据。规则来源于此前本地绘图实践；新增Excel引导流程尚待完整端到端测试，不能视为所有Excel布局均已验证。

- [Skill规则](SKILL.md)
- [参数示例](example.json)
- [实现注意事项](references/automation.md)
- [需求形成顺序](references/history.md)
