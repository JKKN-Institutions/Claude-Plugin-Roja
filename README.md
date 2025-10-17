# JKKN Engineering Standards

> **Institutional knowledge as executable infrastructure**

Official Claude Code plugin marketplace for JKKN. Standardized workflows, not scattered documentation.

## 🚀 Quick Start

### 1. Add the Marketplace

```bash
/plugin marketplace add https://github.com/JKKN-Institutions/Claude-Plugin-Roja
```

### 2. Install Plugins

```bash
# Install specific plugins
/plugin install jkkn-engineering-standards:typescript-pro
/plugin install jkkn-engineering-standards:pr-review-checklist
/plugin install jkkn-engineering-standards:jkkn-debug-plugin

# Or browse available plugins
/plugin marketplace browse jkkn-engineering-standards
```

## 📦 Available Plugins

| Plugin | Category | Description |
|--------|----------|-------------|
| **typescript-pro** | Development | Advanced TypeScript with strict typing patterns |
| **pr-review-checklist** | Code Quality | Standardized PR review workflow |
| **jkkn-debug-plugin** | Development | Comprehensive debugging and troubleshooting |
| **myjkkn-dark-mode-plugin** | Theme | Dark mode customization |

## 📖 Documentation

- **[Marketplace Guide](./MARKETPLACE.md)** - Complete plugin catalog and usage
- **[Contributing](./CONTRIBUTING.md)** - Add your own plugins
- **Plugin Docs** - See individual plugin folders for detailed documentation

## 🎯 Use Cases

### For Developers
- Enforce TypeScript best practices with `/typescript-pro`
- Standardize code reviews with PR checklists
- Debug issues systematically with debug plugin

### For Teams
- Consistent code quality standards
- Shared workflows across projects
- Institutional knowledge preservation

## 🏗️ Marketplace Structure

```
Claude-Code-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace registry
├── plugins/
│   ├── typescript-pro/           # TypeScript expert plugin
│   ├── pr-review-checklist/      # PR review standards
│   ├── jkkn-debug-plugin/        # Debugging toolkit
│   └── myjkkn-dark-mode-plugin/  # Theme plugin
├── MARKETPLACE.md                 # Plugin catalog
├── CONTRIBUTING.md                # Contribution guide
└── README.md                      # This file
```

## 🤝 Contributing

Want to add a plugin to the marketplace?

1. Fork this repository
2. Create your plugin in `/plugins/your-plugin-name`
3. Add entry to `.claude-plugin/marketplace.json`
4. Submit a pull request

See [CONTRIBUTING.md](./CONTRIBUTING.md) for detailed guidelines.

## 📊 Marketplace Info

- **Owner**: Roja S (sroja@jkkn.ac.in)
- **Version**: 1.0.0
- **Total Plugins**: 4
- **Categories**: Development, Code Quality, Theme

## 🔗 Links

- **Repository**: https://github.com/JKKN-Institutions/Claude-Plugin-Roja
- **Issues**: https://github.com/JKKN-Institutions/Claude-Plugin-Roja/issues
- **Institution**: JKKN College of Engineering & Technology

## 📄 License

Maintained by JKKN Engineering Team. All plugins follow institutional standards.

---

**Built with** ❤️ **by JKKN Engineering Team**
