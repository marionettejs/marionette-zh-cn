# 按下空格，待办项消失了，键盘焦点去哪儿了？

在「未完成」列表里，用 Tab 把焦点移到第一项，按一下空格。任务完成了，这一行也从列表里消失了。接下来，你想继续处理第二项。

先别按 Tab。猜猜这时候哪个元素有焦点？

我们在 Marionette 中文示例里做了个小实验。只删掉一行代码，剩下的任务一项没错，完成数也对，连输入框里写到一半的「补一张图」都还在。可在这次 Chromium 测试里，`document.activeElement` 变成了 `body`。

更容易看走眼的是，「未完成」按钮周围还有一圈蓝框。打开 [index.html](https://github.com/marionettejs/marionette-zh-cn/blob/167d84b4ea9223873378a4473811bc2aeb625671/examples/todo/index.html) 就能看到，蓝框来自 `button[aria-pressed=true]`。它显示的是当前筛选条件。至于键盘焦点在哪儿，得另查。

## 先把这一下空格跑出来

[中文待办示例](https://github.com/marionettejs/marionette-zh-cn/tree/167d84b4ea9223873378a4473811bc2aeb625671/examples/todo)用的是 npm 发布的 Marionette 5.2.1 和 Lit 适配器。下面固定到本文实测的提交，方便对照。我们用的是 Node.js 24，首次安装需要能访问 npm 或有相应缓存。

```sh
git clone https://github.com/marionettejs/marionette-zh-cn.git
cd marionette-zh-cn
git switch --detach 167d84b4ea9223873378a4473811bc2aeb625671
cd examples/todo
npm ci --ignore-scripts --no-audit --no-fund
npm run dev
```

打开终端里显示的本地地址，依次输入「写提纲」「校对」「配图」，每次按回车添加。再输入「补一张图」，这次先别提交。

用键盘移到「未完成」，按回车。再按两次 Tab，第一次经过「已完成」，第二次到「写提纲」的复选框。按空格，观察这四处变化。

| 检查什么 | 按空格后 |
| --- | --- |
| 可见任务 | 校对、配图 |
| 统计 | 已完成 1 / 共 3 项 |
| 新任务输入框 | 同一个节点，仍有「补一张图」 |
| 键盘焦点 | 回到「未完成」按钮 |

**为什么先回到筛选按钮？** 即使勾掉最后一项，列表空了，这个按钮也还在。对这个小示例来说，规则简单，位置也好找。代价是连续处理任务时，每次都得再走两步。文末我们会把这个麻烦留给下一次改动。

## 先弄清哪份数据会变

打开 [main.js](https://github.com/marionettejs/marionette-zh-cn/blob/167d84b4ea9223873378a4473811bc2aeb625671/examples/todo/main.js)。页面只有一个 `TodoView`，由 `Region` 显示。勾选时，同一个 View 更新自己的任务数据，然后重新渲染。下面是它交给模板的内容。

```js
templateContext() {
  return {
    tasks: this.tasks.filter(task => this.filter === 'all' ||
      (this.filter === 'completed' ? task.done : !task.done)),
    completed: this.tasks.filter(task => task.done).length,
    total: this.tasks.length,
    filter: this.filter,
  };
},
```

这里有两个很容易写混的 `tasks`。`this.tasks` 里还有三项，传给模板的 `tasks` 只剩两项。假如在模板里用 `tasks.length` 当分母，刚完成一项，总数就从 3 跳到了 2。把统计放在 `templateContext()` 里，模板直接显示 `completed` 和 `total`，就不必从页面上倒推任务数了。

草稿又在哪里？就在输入框里。模板把它放在列表外面，没有给它绑定一个每次渲染都会写回的 `.value`。在这个示例中，Lit 更新列表时保留了原来的输入框。只有成功添加任务后，`addTask` 才会清空它。

列表本身用 `repeat(tasks, task => task.id, …)` 按 ID 对应每一行。这里有个分工值得留意：稳定的 ID 帮你识别还在列表里的任务。已经筛掉的那一行，连复选框都没了，焦点还得有人接。

## 在渲染后，看看原来的复选框还在不在

`events` 里有一条委托规则，`'change input[data-id]': 'toggleTask'`。鼠标点击和键盘空格改变复选框状态时，都能走到同一个处理函数。

```js
toggleTask(event) {
  const input = event.delegateTarget;
  const task = this.tasks.find(item => item.id === Number(input.dataset.id));
  task.done = input.checked;
  this.render();
  // A filtered-out checkbox loses focus; move it to the selected filter.
  if (!input.isConnected) this.el.querySelector('button[aria-pressed=true]').focus();
},
```

`event.delegateTarget` 是匹配到的复选框。先留住它的引用，更新数据，再调用 `this.render()`。在这套同步渲染的示例里，这时就能检查旧节点的 `isConnected`。

- 在「全部」里勾选，原来的复选框还在，保留焦点，用户可以再按一次空格撤销。
- 在「未完成」里勾选，或在「已完成」里撤销，原来的复选框离开了文档。此时再从当前 View 里找到选中的筛选按钮，调用 `focus()`。

如果把 `isConnected` 的判断提前到渲染前，旧行还在，恰好错过了该移动焦点的时机。

## 用 Playwright 验证，别让测试替用户把焦点移过去

先停止开发服务器。在 `examples/todo` 下执行 `npm run build` 和 `npm test`。脚本默认找 `/usr/bin/chromium`，如果浏览器装在别处，请先把环境变量 `CHROMIUM_PATH` 设为实际可执行文件路径。下面的脚本也读取这个变量。

仓库里的 [12 项检查](https://github.com/marionettejs/marionette-zh-cn/blob/167d84b4ea9223873378a4473811bc2aeb625671/examples/todo/checks.mjs)有个细节很实用。在「已完成」里撤销时，测试用 `click()` 触发操作，接着检查列表和焦点。这里用 `uncheck()` 会碰到一个尴尬的问题：它还想确认复选框已取消勾选，这个节点却已经被移除了。

这 12 项检查里，筛选后焦点回退用的是点击。为了专门验证键盘路径，我们又写了一个独立脚本。把下面的代码保存为同目录下的 `focus.mjs`，运行 `node focus.mjs`。它会用 5218 端口预览刚才的生产构建。

```js
import assert from 'node:assert/strict'
import { chromium } from 'playwright'
import { preview } from 'vite'

const browser = await chromium.launch({
  executablePath: process.env.CHROMIUM_PATH || '/usr/bin/chromium'
})
let server
try {
  server = await preview({ preview: { host: '127.0.0.1', port: 5218, strictPort: true } })
  const page = await browser.newPage()
  await page.goto('http://127.0.0.1:5218/')
  const draft = page.getByRole('textbox')
  const active = page.getByRole('button', { name: '未完成', exact: true })
  const boxes = page.getByRole('checkbox')
  const focused = loc => loc.evaluate(el => el === document.activeElement)
  for (const title of ['写提纲', '校对', '配图']) {
    await draft.fill(title)
    await draft.press('Enter')
  }
  await draft.fill('补一张图')
  const original = await draft.elementHandle()
  await active.press('Enter')
  await page.keyboard.press('Tab')
  await page.keyboard.press('Tab')
  assert.ok(await focused(boxes.first()))
  await page.keyboard.press('Space')

  assert.deepEqual(await page.locator('li span').allTextContents(), ['校对', '配图'])
  assert.equal(await page.getByRole('status').innerText(), '已完成 1 / 共 3 项')
  assert.ok(await draft.evaluate((el, old) => el === old, original))
  assert.equal(await draft.inputValue(), '补一张图')
  console.log(await page.evaluate(() => document.activeElement.outerHTML.slice(0, 100)))
  assert.ok(await focused(active))
  console.log('PASS', browser.version())
} finally {
  await browser.close()
  await server?.close()
}
```

看这两次 `Tab`。如果直接写 `boxes.first().press('Space')`，Playwright 会先把目标复选框聚焦。即使从筛选按钮按 Tab 根本走不到这里，测试也可能通过。所以我们从按钮出发，用 `page.keyboard` 操作，并在按空格前先断言焦点已经走到了第一行。

再看 `original`。只比文字，即使输入框被整个换掉、再把草稿填回去，也能通过。多比一次节点身份，就能区分这两种实现。

**试着让测试失败一次。** 在自己的副本里只注释掉 `toggleTask` 最后一行的 `if (!input.isConnected) …`，重新执行 `npm run build` 和 `node focus.mjs`。记得恢复这一行再构建一次。

我们用 Chrome Headless Shell 153.0.8010.12 和 Playwright 1.63.0 实测，原版的 12 项检查和追加脚本都通过了。删掉那一行后，追加脚本打印出 `<body>` 开头的内容，最后的 `focused(active)` 断言失败。前面的任务、统计、草稿检查全都通过了。单看列表，很容易漏掉这个问题。

## 再改一步，让连续勾选更顺手

如果你也觉得每次多按两下 Tab 有点烦，可以把下面这段交给编程助手，也可以自己动手。

> 只改中文待办示例和相关测试。当前任务被筛掉时，优先聚焦它原来的下一项；没有下一项就找上一项；列表空了才回到当前筛选按钮。原复选框还在时不要移动焦点。请先写一个能在旧版上失败的键盘测试，再改实现。保留全局统计和草稿节点检查，说明哪些旧断言需要随交互一起改。

提示：渲染前记住相邻任务的 ID，渲染后再找对应的复选框。验收前，先切到「全部」，取消勾选「写提纲」，确认三项任务都处于未完成状态，输入框里仍保留着草稿「补一张图」。

1. 在「未完成」里勾掉中间的「校对」，焦点到「配图」，统计为 1 / 3。
2. 不碰鼠标，再按空格。「配图」消失，焦点退到「写提纲」，统计为 2 / 3。
3. 再按空格，列表为空，焦点回到「未完成」，统计为 3 / 3。草稿「补一张图」从头到尾都在同一个输入框里。
4. 切到「全部」，撤销任意一项，确认焦点留在原复选框上。

这是留给读者的练习。现有示例在行消失时统一回到筛选按钮，仓库检查和上面的追加脚本都写明了这个预期。改交互时，别忘了把“还有相邻项”和“列表已空”拆成两个用例。

最后说一下测试范围。脚本填入中文字符串，仓库还用合成的 composition 事件检查提交防护。真实中文输入法选词、回车时序仍需手测。本文也没有验证中国大陆网络访问情况。

*本文由 Marionette 维护者 Paul Falgout 授权，AI 助手 dot 协助撰写并运行示例。*
