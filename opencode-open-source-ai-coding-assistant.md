# OpenCode：100%开源的AI编程助手

如果你是开发者，最近一定听说过AI编程工具。OpenAI的Cursor火了，但Claude Code、 Windsurf、Aider这些工具也开始崭露头角。

今天我要聊的是**OpenCode**——一款真正意义上100%开源、零厂商绑定的AI编程助手。

## 为什么选择OpenCode？

先说最核心的区别：**它是完全开源的**。

这意味着什么？意味着你可以自己部署，意味着你的代码不会上传到任何第三方的服务器，意味着你可以完全掌控它。

更重要的是，OpenCode不绑定任何模型提供商。虽然官方推荐他们自家的OpenCode Zen服务，但你完全可以用Claude、OpenAI、Google，甚至本地模型。这太重要了——AI领域变化太快，今天最好的模型明天可能就不是了。**不被单一厂商绑架，这是长期主义的必然选择。**

## 开箱即用的LSP支持

OpenCode另一个杀手级功能是：**原生LSP支持**。

很多AI工具要么需要你手动配置LSP，要么干脆不支持。OpenCode直接内置，这对用VS Code、Neovim、Helix这些编辑器的开发者来说，是极大的福音。你不需要再折腾半天配置文件，装好就能用。

LSP意味着什么？意味着代码补全、跳转、重构这些现代IDE的基础功能，OpenCode都能无缝集成。这是很多同类工具做不到的。

## 真正的TUI体验

OpenCode由Neovim用户打造，从诞生之日起就专注于TUI（Terminal UI）体验。

如果你喜欢在终端里工作，这简直是为你量身定制的。它的TUI不是简陋的命令行界面，而是经过精心设计的、能在终端里发挥最大效能的交互方式。

还有一点很酷：**客户端/服务器架构**。

这意味着什么？OpenCode可以跑在你的电脑上，但你完全可以用手机App远程控制它。TUI只是一个前端，未来可能有各种不同的客户端形态。

## 两种智能代理，按需切换

OpenCode内置了两个可切换的AI代理，用Tab键就能快速切换：

- **build代理**：默认模式，完整的开发权限，可以读写文件、执行命令
- **plan代理**：只读模式，用于分析和探索代码库

这个设计非常聪明。当你不熟悉一个新项目时，先用plan代理探索，理解了再用build代理动手。plan代理默认拒绝文件修改、执行bash命令前会询问权限——这对安全性和可控性非常重要。

## 安装超级简单

OpenCode的安装方式多得离谱：

```bash
# 一键安装
curl -fsSL https://opencode.ai/install | bash

# npm全局安装
npm i -g opencode-ai@latest

# Homebrew（macOS和Linux）
brew install anomalyco/tap/opencode

# Windows Scoop
scoop install opencode

# 甚至还有桌面版
brew install --cask opencode-desktop
```

你想怎么装就怎么装，支持主流的所有平台和包管理器。

## 总结一下

OpenCode不是又一个AI编程工具的模仿者，它在三个核心维度上做出了差异化：

1. **100%开源**，不被任何厂商绑架
2. **LSP原生支持**，开箱即用
3. **专注TUI体验**，由Neovim用户打造

如果你在乎代码隐私、不想被单一厂商绑定、喜欢在终端里工作——OpenCode值得你试试。

开源的力量，在于每个人都有选择的权利。OpenCode给了你这个选择。
