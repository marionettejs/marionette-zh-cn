# Marionette 中文入门

这是 Marionette 的可选中文辅助说明，不是第二套实现或独立 API 标准。核心项目与权威文档保持英文；请优先核对安装版本对应的英文说明。

版本范围：本仓库的独立参考示例固定为 **5.0.0**；截至 **2026 年 11 月 17 日**，官网 Backstage 使用 **5.1.1**。这两个环境的版本与验证范围不同。

本文由项目维护者 Paul Falgout 授权的 AI 助手 dot 整理。尚未经过中文母语开发者审校，也未验证中国大陆网络环境下的可访问性。原始 Backstage 提示流程尚未独立重放；另有一个独立参考示例于 2026 年 10 月 24 日通过 12 项 Chromium 检查，范围与限制见下文。这不代表助手成功率或性能承诺。

- [当前 Backstage 对应的 5.1.1 发布记录](https://github.com/marionettejs/marionette/releases/tag/v5.1.1)
- [5.1.1 英文快速入门](https://github.com/marionettejs/marionette/blob/8e4b36dbb9b926a733cd4f2aebd68ed19fb15288/docs/quick-start.md)
- [5.1.1 英文 API 文档](https://github.com/marionettejs/marionette/blob/8e4b36dbb9b926a733cd4f2aebd68ed19fb15288/docs/api.md)
- [参考示例对应的 5.0.0 发布记录](https://github.com/marionettejs/marionette/releases/tag/v5.0.0)
- [5.0.0 英文快速入门](https://github.com/marionettejs/marionette/blob/0f2284ad4bbfe8c82ce82714471697a68c2acaeb/docs/quick-start.md)
- [5.0.0 英文 API 文档](https://github.com/marionettejs/marionette/blob/0f2284ad4bbfe8c82ce82714471697a68c2acaeb/docs/api.md)

## 从一个小改动开始，而不是先迁移整个项目

Marionette 是一个结构化 JavaScript UI 库，核心不再依赖 Backbone、jQuery 或 Underscore。View 负责内容，Region 管理当前 View 的显示、替换和销毁；CollectionView 用于随数据变化的列表。

可以先打开官网的 Backstage 工作坊，让你的编程助手做一个很小的应用，再提出一个具体改动。截至 2026 年 11 月 17 日，这个入口内置 Marionette 5.1.1，不需要先创建本地项目；请以实际打开时的工作坊说明与运行时版本为准。你的助手需要能够操作并展示浏览器；如果做不到，请让它说明限制，不要把“已生成代码”当作“已验证可用”。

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

[待办参考示例](examples/todo/README.md)提供可运行源码、固定依赖的锁文件、复现命令和[验证记录](examples/todo/VALIDATION.md)。示例及检查脚本由 AI 助手 dot 辅助编写，直接使用官方 `marionette@5.0.0`，不复制或另行实现框架核心。它未升级到 5.1.1；2026 年 10 月 24 日的检查仅覆盖这个 5.0.0 参考示例。

2026 年 10 月 24 日，这个独立参考示例通过了 12 项 Chromium 检查，包括跨筛选的总数、草稿保留、反复完成与撤销，以及普通回车只提交一次。这个结果没有独立重放上面的 Backstage 提示流程，也不是独立模型基准结果。合成 composition 事件仅检查防护逻辑，不能证明真实中文输入法可用；中文母语审校及中国大陆可访问性仍未验证。

## 继续开发

复现本仓库参考示例时，请使用它的锁文件与固定的 5.0.0 依赖；新建项目时，请阅读上方当前 5.1.1 的英文快速入门。无论使用哪个版本，都以安装版本对应的英文 API 文档为准；中文说明只作为辅助入口，不维护第二套实现。


## 报告问题或反馈

如果你完成了练习，欢迎在 [Marionette Discussions](https://github.com/marionettejs/marionette/discussions) 分享使用版本、浏览器、实际完成的操作和遇到的问题。不要提供密码、令牌或其他私密数据。

这份说明不翻译或复制整个文档库，也不另行发布核心代码。后续版本的行为请以对应英文文档为准。
