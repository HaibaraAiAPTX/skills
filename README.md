# Skills Marketplace

Claude Code 插件市场。

## 插件

### remote-console

通过手机/浏览器远程访问主机上的 Claude Code。

## 安装

```bash
/plugin marketplace add <github-username>/skills
/plugin install remote-console@skills-marketplace
```

## 目录结构

```
.
├── .claude-plugin/
│   └── marketplace.json
├── remote-console/
│   └── skills/
│       ├── SKILL.md
│       ├── config.json
│       └── scripts/
└── README.md
```
