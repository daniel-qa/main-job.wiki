# Design to Code


**把 Figma 结合 Locofy 来加速 Vue 3 项目的开发，整个流程大概是这样：**

* 1 . 在 [Figma](https://github.com/daniel-qa/main-job/wiki/Figma) 设计 UI

先用 Figma 设计你的页面或组件，确保结构清晰。

使用 Auto Layout，这样生成的代码更干净、易维护。

使用 命名规范（符合 camelCase）避免 Locofy 生成难以阅读的类名。

* 2 . 安装 Locofy 插件

在 Figma 插件市场搜索 Locofy 并安装。

选中设计稿，打开插件，登录 Locofy 账号。

* 3 . 标记组件 & 交互

标记组件（Mark Components）：可以将常用的 UI 设定为 Vue 组件，方便复用。

设置交互（Set Interactions）：定义点击、悬停、导航等行为。

调整响应式（Set Responsiveness）：Locofy 支持 Flexbox 和 Grid，可以调节布局。

* 4 . 生成 Vue 代码

Locofy 支持 Vue 3 + Composition API，你可以选择 Vue + Tailwind CSS 或 Vue + CSS Modules。

下载生成的代码，并集成到你的 Vue 3 项目中。

* 5 . 在 VS 2022 进行优化

调整代码结构，优化组件的命名，符合你的项目规范。

优化 API 调用，用 axios 连接后端。

根据 Element Plus 组件优化，比如替换按钮、表单等组件。