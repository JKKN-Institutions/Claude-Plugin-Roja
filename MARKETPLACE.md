# JKKN Claude Code Plugin Marketplace

> Institutional knowledge as executable infrastructure

## Overview

The JKKN Engineering Standards marketplace provides curated Claude Code plugins that enforce best practices, standardize workflows, and accelerate development across all JKKN projects.

## Installation

### Add the Marketplace

```bash
/plugin marketplace add https://github.com/JKKN-Institutions/Claude-Plugin-Roja
```

### Install Individual Plugins

```bash
# Install a specific plugin
/plugin install jkkn-engineering-standards:plugin-name

# Examples
/plugin install jkkn-engineering-standards:typescript-pro
/plugin install jkkn-engineering-standards:pr-review-checklist
```

## Available Plugins

### 1. PR Review Checklist
**Category**: Code Quality
**Version**: 1.0.0

Standardized PR review workflow that ensures consistent merge criteria across all teams.

**Keywords**: pr, review, quality, standards

**Use Cases**:
- Pre-merge code reviews
- Quality gate enforcement
- Team collaboration standards
- Documentation compliance

**Installation**:
```bash
/plugin install jkkn-engineering-standards:pr-review-checklist
```

---

### 2. TypeScript Pro
**Category**: Development
**Version**: 1.0.0

Advanced TypeScript development with type system mastery and strict typing patterns.

**Keywords**: typescript, types, type-safety, generics, strict-mode

**Features**:
- Advanced type system patterns
- Generic constraints and conditional types
- Strict typing enforcement
- Type inference optimization
- Modern TypeScript best practices

**Installation**:
```bash
/plugin install jkkn-engineering-standards:typescript-pro
```

**Slash Commands**:
- `/typescript-pro` - Activate TypeScript expert mode with strict typing

---

### 3. JKKN Dark Mode Plugin
**Category**: Theme
**Version**: 1.0.0

Dark mode theme customization for JKKN development environment.

**Keywords**: dark-mode, theme, jkkn

**Installation**:
```bash
/plugin install jkkn-engineering-standards:myjkkn-dark-mode-plugin
```

---

### 4. JKKN Debug Plugin
**Category**: Development
**Version**: 1.0.0

Comprehensive debugging plugin for identifying and fixing errors, performance issues, and test failures.

**Keywords**: debug, debugging, error, troubleshooting, testing, performance

**Features**:
- Systematic error diagnosis
- Performance bottleneck detection
- Test failure analysis
- Root cause identification
- Fix recommendations

**Installation**:
```bash
/plugin install jkkn-engineering-standards:jkkn-debug-plugin
```

---

## Plugin Categories

- **Code Quality**: Tools for maintaining code standards and review processes
- **Development**: Developer productivity and language-specific tools
- **Theme**: Visual customization and UI enhancements

## Marketplace Metadata

```json
{
  "name": "jkkn-engineering-standards",
  "owner": {
    "name": "Roja S",
    "email": "sroja@jkkn.ac.in"
  },
  "description": "Official engineering workflows and standards for JKKN",
  "version": "1.0.0",
  "homepage": "https://github.com/JKKN-Institutions/Claude-Plugin-Roja"
}
```

## Contributing

Want to add a plugin to the marketplace? See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## Support

- **Issues**: https://github.com/JKKN-Institutions/Claude-Plugin-Roja/issues
- **Email**: sroja@jkkn.ac.in
- **Institution**: JKKN College of Engineering & Technology

## License

All plugins are maintained by JKKN Engineering team and follow institutional standards.

---

**Maintained by**: JKKN Engineering Team
**Last Updated**: October 2025
