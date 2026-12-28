# 待办参考示例

这个小示例支持新增任务、完成与撤销、按状态筛选，以及统计全部任务的“已完成 X / 共 Y 项”。操作其他任务或切换筛选时，尚未提交的输入会保留；刷新页面会清空全部数据。请只输入演示数据。

示例及检查脚本由 AI 助手 **dot** 辅助编写。它使用一个 Marionette View、一个 Region 和官方 Lit 适配器，不含框架核心的另一套实现。核心项目与权威文档继续以英文为准；中文内容仅作可选辅助，尚未经过中文母语审校。

## 本地运行

从仓库根目录开始：

```sh
cd examples/todo
npm ci --ignore-scripts --no-audit --no-fund
npm run dev
```

打开 Vite 输出的本地地址。依赖固定为 `marionette`、`@mnjs/utils`、`@mnjs/radio`、`@mnjs/adapters` 各 **5.3.0**，以及 `lit-html` **3.3.3**；锁文件也固定传递依赖。首次安装需要访问 npm registry 或已有缓存。对应版本的[英文快速入门](https://github.com/marionettejs/marionette/blob/49d1463399088af07495dd2b9ade9616fb008ebf/docs/quick-start.md)是权威安装说明。

## 复现检查

记录的环境为 Node **24.24.0**、npm **11.21.3**、Linux x64、Vite **8.3.0**、Playwright **1.63.0** 和无头 Chromium **158.0.8127.0**。

```sh
npm run build
npm test
```

检查脚本自行启动并关闭 `127.0.0.1:4173` 的生产构建预览，请保持该端口空闲。默认使用已安装的 `/usr/bin/chromium`；其他安装位置可以指定：

```sh
CHROMIUM_PATH=/absolute/path/to/chromium npm test
```

脚本启用 Chromium 沙箱。请使用支持沙箱的浏览器和运行环境。仓库不包含浏览器或构建产物。每次运行的结果保存在被 Git 忽略的 `evidence/` 目录下。

## 结果范围

**2026 年 12 月 26 日**，5.3.0 示例的生产构建通过了 [12 项 Chromium 检查](validation-2026-12-26.json)。本次使用 `CHROMIUM_PATH` 指定已安装的 Chromium。可查看[检查脚本](checks.mjs)核对断言。比如，三项任务完成一项后，切换到“未完成”只显示两项，总数仍为三项，草稿输入框仍是原来的 DOM 节点，内容也保持不变。

[5.2.1 的检查记录](validation-2026-12-24.json)对应[键盘焦点教程](../../articles/keyboard-focus.md)使用的版本。[旧版验证说明](VALIDATION.md)和[最早的记录](validation-2026-10-24.json)仅对应 5.0.0。以上检查均未独立重放 Backstage 提示流程，也未评估模型或应用性能。

合成 composition 事件仅检查代码的提交防护逻辑，**不证明真实中文输入法的候选词选择或回车时序正确**。真实中文输入法、中文母语审校及中国大陆可访问性均未验证。

示例自身的许可见 [LICENSE](LICENSE)；依赖的软件许可与通知见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
