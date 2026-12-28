# AXTUT 插件索引

这是发布者维护的第三方索引，只列出 AXTUT 的八款 DSH 插件。索引本身不安装插件，也不替换已有的社区索引。

在 DSH 的「插件」中打开「发现」。如果没有这个标签页，在「实验性插件」中开启「自定义插件索引」。点击「添加索引源」，粘贴下面这一行：

```text
https://raw.githubusercontent.com/AXTUT/dsh-first-run/market/index.json
```

选择「AXTUT 插件」，搜索中文名称或包名。核对卡片中的来源和兼容性，再点「安装」并确认。DSH 会将索引推荐的确切版本交给包管理器，无需自己填版本号。已有同名插件时请先查看「已安装」中的来源及可用版本，不要重复安装。已通过本地文件或 GitHub 地址安装的副本不会自动切换到 npm。

| 搜索名称 | 发行说明 | npm | GitHub 直链 |
| --- | --- | --- | --- |
| 新手导航 | [0.2.4](https://github.com/AXTUT/dsh-first-run/releases/tag/v0.2.4) | [@axtut/dsh-first-run](https://www.npmjs.com/package/@axtut/dsh-first-run) | [安装包](https://github.com/AXTUT/dsh-first-run/releases/download/v0.2.4/dsh-first-run-0.2.4.tgz) · [SHA-256](https://github.com/AXTUT/dsh-first-run/releases/download/v0.2.4/dsh-first-run-0.2.4.tgz.sha256) |
| 阅读书签夹 | [1.1.4](https://github.com/AXTUT/dsh-reading-bookmark/releases/tag/v1.1.4) | [dsh-reading-bookmark](https://www.npmjs.com/package/dsh-reading-bookmark) | [安装包](https://github.com/AXTUT/dsh-reading-bookmark/releases/download/v1.1.4/dsh-reading-bookmark-1.1.4.tgz) · [SHA-256](https://github.com/AXTUT/dsh-reading-bookmark/releases/download/v1.1.4/dsh-reading-bookmark-1.1.4.tgz.sha256) |
| 公式输入助手 | [0.1.4](https://github.com/AXTUT/dsh-latex-input/releases/tag/v0.1.4) | [dsh-latex-input](https://www.npmjs.com/package/dsh-latex-input) | [安装包](https://github.com/AXTUT/dsh-latex-input/releases/download/v0.1.4/dsh-latex-input-0.1.4.tgz) · [SHA-256](https://github.com/AXTUT/dsh-latex-input/releases/download/v0.1.4/dsh-latex-input-0.1.4.tgz.sha256) |
| 学习工作台 | [0.2.7](https://github.com/AXTUT/dsh-study-tools/releases/tag/v0.2.7) | [dsh-study-tools](https://www.npmjs.com/package/dsh-study-tools) | [安装包](https://github.com/AXTUT/dsh-study-tools/releases/download/v0.2.7/dsh-study-tools-0.2.7.tgz) · [SHA-256](https://github.com/AXTUT/dsh-study-tools/releases/download/v0.2.7/dsh-study-tools-0.2.7.tgz.sha256) |
| 结束检查 | [1.0.3](https://github.com/AXTUT/dsh-completion-check/releases/tag/v1.0.3) | [dsh-completion-check](https://www.npmjs.com/package/dsh-completion-check) | [安装包](https://github.com/AXTUT/dsh-completion-check/releases/download/v1.0.3/dsh-completion-check-1.0.3.tgz) · [SHA-256](https://github.com/AXTUT/dsh-completion-check/releases/download/v1.0.3/dsh-completion-check-1.0.3.tgz.sha256) |
| 动作进度 | [1.7.1](https://github.com/AXTUT/dsh-action-progress/releases/tag/v1.7.1) | [dsh-action-progress](https://www.npmjs.com/package/dsh-action-progress) | [安装包](https://github.com/AXTUT/dsh-action-progress/releases/download/v1.7.1/dsh-action-progress-1.7.1.tgz) · [SHA-256](https://github.com/AXTUT/dsh-action-progress/releases/download/v1.7.1/dsh-action-progress-1.7.1.tgz.sha256) |
| 双机传输 · DualTransfer | [0.2.17](https://github.com/AXTUT/dsh-plugin-dualtransfer-trial/releases/tag/v0.2.17) | [dsh-plugin-dualtransfer](https://www.npmjs.com/package/dsh-plugin-dualtransfer) | [安装包](https://github.com/AXTUT/dsh-plugin-dualtransfer-trial/releases/download/v0.2.17/dsh-plugin-dualtransfer-0.2.17.tgz) · [SHA-256](https://github.com/AXTUT/dsh-plugin-dualtransfer-trial/releases/download/v0.2.17/dsh-plugin-dualtransfer-0.2.17.tgz.sha256) |
| 手势控制 | [0.1.10](https://github.com/AXTUT/dsh-gesture-control/releases/tag/v0.1.10) | [dsh-gesture-control](https://www.npmjs.com/package/dsh-gesture-control) | [安装包](https://github.com/AXTUT/dsh-gesture-control/releases/download/v0.1.10/dsh-gesture-control-0.1.10.tgz) · [SHA-256](https://github.com/AXTUT/dsh-gesture-control/releases/download/v0.1.10/dsh-gesture-control-0.1.10.tgz.sha256) |

如果网络访问不到此索引，可右键复制表中的「安装包」链接，在「插件 → 添加插件」的「包名或地址」中粘贴。不要选 GitHub 自动生成的源码压缩包。部分 pnpm 配置会暂缓选择刚发布的版本，直接使用包名时请核实实际安装版本。

本批在 DSH Web 0.2.2-rc.5、0.3.0-rc.1 至 rc.5 和 0.4.0-rc.1 上完成合装测试。手势控制取决于宿主和系统相机权限；DualTransfer 为免费评估试用版，不用于生产。各项目的运行条件与许可见各自的发行说明。
