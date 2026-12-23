# 已验证的实现要点与故障边界

- 本机曾验证物理Windows、Origin2025b、originpro1.1.15、CorelDRAW2024 COM。新机器需重新验证，不假定相同路径或安装环境。
- 优先使用已安装editaplot的独立Origin实例与当前用户权限检查。遵守其启动/清理失败停止规则，不修改注册表、DCOM或Origin安装。不得重置用户正在编辑的工程。
- 原文件先复制到独立临时路径打开，避免保留实例占用源路径。记录来源哈希，不修改源数据。
- 对象写入：`layer.set_float('plot1.symbol.size', 6)`；读取`layer.get_float('plot1.symbol.size')`。每条曲线分别写入，重开最终OPJU后再次读取，不能仅凭`get dataset -z`声称界面已变6。
- 实心圆LabTalk已有成功路径为`set dataset -k 2; set dataset -kf 0;`。线色`-c`，填充色`-csf`，边缘色`-cse`；三个颜色均核验。用当前图`layer.plotN.name$`读取真实dataset，不拼接假设的工作表数据集名。
- `DataPlots.Count`验证曲线数。某些保存工程的`plot_list()`可能为空，不能据此判断没有图。复制多曲线图后`layer -e %C`只删当前一条，不能无限循环等待全删；优先干净模板。
- `g.save_fig(path,type='emf',ratio=100)`导出EMF。所有保存返回值必须检查；`op.open`失败不代表文件损坏，停止并诊断占用与实例状态。
- 横轴TicksByData使用1…N，标签type10和string$保存真实样品名。单独核验遗漏样品与不存在的补造样品。
- 参考线使用Axis.Reflines和Refline.Value/FillToNext/FillColor；不同模板自动起止参考线索引可能不同，不能盲用固定索引，必须读回并看预览。
- Corel COM导入用完整ImportEx选项对象和Finish，保存用CreateStructSaveAsOptions。18.0输出使用Version18并核对保存成功。
- CDR先识别背景色块再修改，避免误改曲线、点和文字。根据颜色、尺寸和位置组合筛选，核对修改色块计数。
- CDR导入后按原始宽高比缩放；替换字体后重新检查尺寸和排版，不做非等比拉伸。圆点必须另检查实际对象几何，不能仅以外层组等宽高推断其为正圆。

本包不附带硬编码用户路径的历史脚本，也不宣称提供通用一键CLI；代理依此工作流针对当前文件执行并核验。
