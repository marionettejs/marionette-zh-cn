# Marionette 中文入门

这是 Marionette 的可选中文辅助说明，不是第二套实现或独立 API 标准。核心项目与权威文档保持英文；请优先核对安装版本对应的英文说明。

本仓库的[待办示例](examples/todo/README.md)固定使用 **Marionette 5.2.1** 和 Lit 适配器。2026 年 12 月 24 日，官网 [Backstage 工作坊](https://marionettejs.com/#playground)的说明列出 **Marionette 5.2.1** 和 **`@mnjs/html` 1.0.1**。两者的模板写法不同，工作坊版本以打开时的说明为准。

本文由项目维护者 Paul Falgout 授权的 AI 助手 dot 整理。尚未经过中文母语开发者审校，也未验证中国大陆网络环境下的可访问性。

- [5.2.1 发布记录](https://github.com/marionettejs/marionette/releases/tag/v5.2.1)
- [5.2.1 英文快速入门](https://github.com/marionettejs/marionette/blob/5dfdf955d0a05d09dd70413bfed118bc08f9e15e/docs/quick-start.md)
- [5.2.1 英文 API 文档](https://github.com/marionettejs/marionette/blob/5dfdf955d0a05d09dd70413bfed118bc08f9e15e/docs/api.md)

## 从一个小改动开始，而不是先迁移整个项目

Marionette 是一个结构化 JavaScript UI 库，核心不再依赖 Backbone、jQuery 或 Underscore。View 负责内容，Region 管理当前 View 的显示、替换和销毁；CollectionView 用于随数据变化的列表。

打开 [Backstage](https://marionettejs.com/#playground)，让编程助手先做一个小应用，再提出一项改动。这个练习不需要创建本地项目。你的助手需要能够操作并展示浏览器；如果做不到，请让它说明限制，不要把“已生成代码”当作“已验证可用”。

给助手的第一条提示：

“请打开 https://marionettejs.com/#playground，阅读工作坊说明，用工作坊当前自带的 Marionette 做一个简洁的待办清单，并先报告实际运行时版本。支持新增、完成和按状态筛选。只使用演示数据，不读取我的文件或账户。完成后展示应用，并说明实际检查了哪些交互。”

接着提出一个小改动：

“在列表上方显示‘已完成 X / 共 Y 项’。统计全部任务，而不是只统计当前筛选结果。切换筛选或完成任务时，不要清空我正在输入的新任务文字。请实际尝试这些操作，再说明结果。”

验收时可以检查：

1. 新增三项任务，完成其中一项，显示‘已完成 1 / 共 3 项’。
2. 切换到‘未完成’，仍显示同样的总数，而不是把当前可见的两项当作全部任务。
3. 在输入框写一段尚未提交的文字，再操作其他任务，确认草稿没有被意外清空。
4. 使用中文输入法输入新任务，确认选择候选词时的回车不会误提交，确认输入后只添加一次。

以上是原始提示流程的建议验收步骤，不是该流程已经完成的测试结果。工作坊页面说明草稿只保留在当前标签页，刷新会丢失；需要保存时使用下载。不要把私密内容放入演示。若选择导出到 CodePen，请先确认公开分享的内容，因为免费 Pen 是公开的。

## 独立参考示例

[待办参考示例](examples/todo/README.md)提供源码、锁文件和复现命令。示例及检查脚本由 AI 助手 dot 辅助编写，使用官方 `marionette@5.2.1`。

2026 年 12 月 24 日，独立示例的生产构建通过了 [12 项 Chromium 检查](examples/todo/validation-2026-12-24.json)，包括跨筛选统计、草稿保留、焦点回退和普通回车单次提交。合成的输入法事件只能检查提交防护逻辑，真实中文输入法尚未验证。这些检查没有重放上面的工作坊提示流程，也没有评估助手成功率或应用性能。

延伸阅读：[按下空格，待办项消失了，键盘焦点去哪儿了？](articles/keyboard-focus.md)

## 继续开发

复现示例时，请使用仓库中的锁文件。新建项目时，请查阅上方的英文快速入门，并按实际安装版本核对英文 API 文档。

## 报告问题或反馈

如果你完成了练习，欢迎在 [Marionette Discussions](https://github.com/marionettejs/marionette/discussions) 分享使用版本、浏览器、实际完成的操作和遇到的问题。不要提供密码、令牌或其他私密数据。

这份说明不翻译或复制整个文档库，也不另行发布核心代码。后续版本的行为请以对应英文文档为准。
