# cc-pocket-marketplace

[English](./README.md) | [简体中文](./README.zh-CN.md)


**cc-pocket-marketplace** 是一个 Claude Code 插件市场，提供一系列插件来提升开发生产力。

目前，cc-pocket-marketplace 包含以下插件：

- **[iconify](/plugins/iconify/README.md)**：在 Claude Code 中直接搜索和发现 [Iconify](https://iconify.design/) 图标库的图标

## 安装

### 前置要求

已安装并配置 [Claude Code CLI](https://claude.com/claude-code)

### 注册市场

在 Claude Code 中执行：

```bash
/plugin marketplace add cbingb666/cc-pocket-marketplace
```

### 安装插件

在 Claude Code 中执行：

```bash
/plugin install <插件名称>@cc-pocket-marketplace
```

例如：

```bash
/plugin install iconify@cc-pocket-marketplace
```

## 贡献

欢迎贡献！以下是参与方式：

### 添加新插件

1. 按照[创建插件](https://code.claude.com/docs/en/plugins)指南创建你的插件
2. 将插件放置在 `plugins/` 目录中
3. 在 `.claude-plugin/marketplace.json` 中更新插件元数据
4. 使用 `./scripts/validate.sh` 测试你的插件
5. 提交拉取请求

### 开发指南

- 遵循现有的代码结构和命名约定
- 在插件清单中添加适当的权限
- 记录你的插件的功能和用法

### 参考资料

- [创建插件](https://code.claude.com/docs/en/plugins)

- [创建和分发插件市场](https://code.claude.com/docs/en/plugin-marketplaces#optional-metadata)

- [技能编写最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件。
