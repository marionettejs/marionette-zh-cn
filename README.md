# Marionette 中文入门

Marionette 是为编程智能体（coding agent）设计的 JavaScript 前端框架。你可以先说清楚想改什么、怎样算改对了，再让助手读项目里的代码和对应版本的文档，动手修改，最后在浏览器里演示结果。

拿[待办清单](examples/todo/README.md)来说，`TodoView` 负责显示任务、处理勾选和筛选，`Region` 负责显示和替换这个视图。想改筛选后的统计，先让助手找到 `TodoView` 里计算总数的地方。

## 在项目里安装 Marionette 技能

请先用 Git 克隆本仓库，再进入仓库根目录。示例使用 **Marionette 5.3.0**，下面的命令用 Node.js 24.24.0 和 npm 11.21.3 验证过。

```sh
npx marionette@latest skill
npm --prefix examples/todo ci --ignore-scripts --no-audit --no-fund
node .agents/skills/marionette/scripts/locate.mjs --project examples/todo
```

第一条命令在项目的 `.agents/skills/marionette` 和 `.claude/skills/marionette` 下安装技能加载器，不改应用依赖。要复现本次安装，可将第一条命令换成 `npx marionette@5.3.0 skill`。第二条命令按锁文件安装示例依赖。最后一条命令会列出实际安装的框架版本和技能说明路径 `skillPath`。在自己的项目里，把 `examples/todo` 换成应用所在的目录，按项目原有方式安装依赖。

在 Codex 中输入 `$marionette`，在 Claude Code 中输入 `/marionette`，接上这段话：

> 应用在 `examples/todo`。先核对安装的 Marionette 版本，按该版本的说明运行待办清单。依次添加“写提纲”“校对”“配图”三项任务，勾选“写提纲”，切到“未完成”，给我看为什么列表里只剩两项，统计却仍是“已完成 1 / 共 3 项”。先别改代码。

再让助手做一个小改动：

> 在现有统计旁边另加一行“当前显示 X 项”。让这个数字跟着筛选结果变化，原来的统计仍按全部任务计算。保留输入框里没提交的草稿。补上交互测试，运行构建和检查，说明实际验证了哪些操作。

如果页面已刷新，请重新添加这三项任务并勾选“写提纲”。验收时，在输入框写下“补一张图”，先别提交。依次切换“全部”“未完成”“已完成”，当前显示的数量应为 3、2、1，全局统计始终是 1 / 3，草稿也应保留。这是留给你的练习，仓库里的示例还没有新增这一行。

## 也可以先在浏览器里试

如果助手能操作浏览器，可以直接打开 [Backstage 工作坊](https://marionettejs.com/#playground)，无需在本地安装技能或依赖。

> 请阅读工作坊说明，告诉我实际运行的版本，再用自带的 Marionette 做一个待办清单，支持新增、完成和按状态筛选。只用演示数据，不读取我的文件或账户。请展示应用，实际操作一次，并说明哪些地方还没验证。

2026 年 12 月 26 日，工作坊说明列出 **Marionette 5.3.0** 和 **`@mnjs/html` 2.0.0**。本地示例沿用 Lit 适配器，模板写法有所不同。工作坊里的草稿只保留在当前标签页，刷新会丢失。需要保存时请先下载。免费 CodePen 作品会公开，请勿放入私密内容。

## 示例与验证记录

- [待办示例的运行与检查步骤](examples/todo/README.md)和 [5.3.0 的 12 项 Chromium 检查记录](examples/todo/validation-2026-12-26.json)覆盖了原有的筛选、统计、草稿保留和焦点回退等行为。没有重放上面的助手练习或工作坊流程。
- [按下空格，待办项消失了，键盘焦点去哪儿了？](articles/keyboard-focus.md)使用 5.2.1。请按文中的命令切换到对应提交，从空列表开始，先添加“写提纲”“校对”“配图”三项任务。

合成事件只能检查提交防护逻辑。请用真实中文输入法另行确认选词时按回车不会误提交，确认输入后再按回车只添加一次。

## 查阅对应版本的英文文档

这份中文说明由项目维护者 Paul Falgout 授权的 AI 助手 dot 整理，仅供入门。核心项目和权威文档以英文为准。尚未经过中文母语开发者审校，也未验证中国大陆网络环境下的可访问性。

- [5.3.0 发布记录](https://github.com/marionettejs/marionette/releases/tag/v5.3.0)
- [编程助手与项目技能](https://github.com/marionettejs/marionette/blob/49d1463399088af07495dd2b9ade9616fb008ebf/docs/agents.md#project-skill)
- [5.3.0 快速入门](https://github.com/marionettejs/marionette/blob/49d1463399088af07495dd2b9ade9616fb008ebf/docs/quick-start.md)
- [5.3.0 API 文档](https://github.com/marionettejs/marionette/blob/49d1463399088af07495dd2b9ade9616fb008ebf/docs/api.md)

欢迎在 [Marionette Discussions](https://github.com/marionettejs/marionette/discussions) 分享使用版本、浏览器、复现步骤和遇到的问题。请勿提供密码、令牌或其他私密数据。
