# Contributing to JKKN Plugin Marketplace

Thank you for your interest in contributing to the JKKN Claude Code plugin marketplace! This guide will help you create and submit plugins that follow our institutional standards.

## 🎯 Plugin Guidelines

### Quality Standards

Your plugin should:
- Solve a specific, well-defined problem
- Follow JKKN coding standards
- Include comprehensive documentation
- Have clear installation and usage instructions
- Be tested and working properly

### Plugin Categories

Choose the appropriate category for your plugin:
- **Development**: Language tools, frameworks, productivity
- **Code Quality**: Linting, testing, review processes
- **Theme**: Visual customization, UI enhancements
- **Documentation**: Docs generation, standards enforcement
- **DevOps**: CI/CD, deployment, infrastructure
- **Security**: Security scanning, vulnerability checks

## 📋 Plugin Structure

Every plugin must follow this structure:

```
plugins/your-plugin-name/
├── plugin.json              # Required: Plugin metadata
├── README.md                # Required: Plugin documentation
├── .claudeignore            # Optional: Files to ignore
└── [plugin files]           # Your plugin implementation
```

### Required Files

#### 1. plugin.json

```json
{
  "name": "your-plugin-name",
  "version": "1.0.0",
  "description": "Clear, concise description of what your plugin does",
  "author": {
    "name": "Your Name",
    "email": "your.email@jkkn.ac.in"
  },
  "homepage": "https://github.com/JKKN-Institutions/Claude-Plugin-Roja",
  "keywords": ["keyword1", "keyword2", "keyword3"],
  "category": "development",
  "commands": [
    {
      "name": "command-name",
      "description": "What this command does"
    }
  ]
}
```

**Required Fields**:
- `name`: Lowercase, hyphenated plugin name
- `version`: Semantic versioning (e.g., "1.0.0")
- `description`: Clear description (max 200 characters)
- `author`: Your name and JKKN email
- `keywords`: 3-6 relevant keywords for discoverability

**Optional Fields**:
- `homepage`: GitHub repository URL
- `category`: Plugin category (see above)
- `commands`: Slash commands provided by the plugin

#### 2. README.md

Your plugin README should include:

```markdown
# Plugin Name

> Brief tagline

## Description
Clear explanation of what the plugin does and why it's useful.

## Installation

```bash
/plugin install jkkn-engineering-standards:your-plugin-name
```

## Usage

### Basic Usage
[Examples of basic usage]

### Advanced Features
[Advanced usage examples]

### Commands (if applicable)
- `/command-name` - Description

## Configuration
[If your plugin has configuration options]

## Examples
[Real-world usage examples]

## Troubleshooting
Common issues and solutions

## Author
Your Name (your.email@jkkn.ac.in)
```

## 🚀 Submission Process

### Step 1: Fork & Clone

```bash
# Fork the repository on GitHub
# Then clone your fork
git clone https://github.com/YOUR-USERNAME/Claude-Code-plugins.git
cd Claude-Code-plugins
```

### Step 2: Create Your Plugin

```bash
# Create plugin directory
mkdir -p plugins/your-plugin-name
cd plugins/your-plugin-name

# Create required files
touch plugin.json README.md
```

### Step 3: Implement Your Plugin

- Write your plugin code
- Create comprehensive documentation
- Test thoroughly

### Step 4: Register in Marketplace

Add your plugin to `.claude-plugin/marketplace.json`:

```json
{
  "name": "your-plugin-name",
  "source": "./plugins/your-plugin-name",
  "version": "1.0.0",
  "description": "Your plugin description",
  "category": "development",
  "keywords": ["keyword1", "keyword2"],
  "author": {
    "name": "Your Name",
    "email": "your.email@jkkn.ac.in"
  },
  "homepage": "https://github.com/JKKN-Institutions/Claude-Plugin-Roja"
}
```

**Important**: Add your entry to the `plugins` array, ensuring proper JSON formatting (commas, brackets, etc.)

### Step 5: Test Your Plugin

```bash
# Test plugin loading
/plugin add ./plugins/your-plugin-name

# Test functionality
[Run your plugin commands and verify they work]
```

### Step 6: Submit Pull Request

```bash
# Create a new branch
git checkout -b add-your-plugin-name

# Add your changes
git add .

# Commit with descriptive message
git commit -m "Add your-plugin-name plugin: brief description"

# Push to your fork
git push origin add-your-plugin-name
```

Then create a Pull Request on GitHub with:
- Clear title: "Add [Plugin Name] Plugin"
- Description of what the plugin does
- Screenshots/demos if applicable
- Testing instructions

## ✅ Pull Request Checklist

Before submitting, ensure:

- [ ] `plugin.json` has all required fields
- [ ] `README.md` is comprehensive and well-formatted
- [ ] Plugin is added to `.claude-plugin/marketplace.json`
- [ ] Plugin has been tested and works correctly
- [ ] Code follows JKKN coding standards
- [ ] No sensitive information (API keys, passwords) included
- [ ] All files are properly formatted
- [ ] Commit messages are clear and descriptive

## 🔍 Review Process

1. **Automated Checks**: PR will be checked for JSON validity and structure
2. **Code Review**: Maintainers will review your code and documentation
3. **Testing**: Plugin will be tested for functionality
4. **Approval**: Once approved, your plugin will be merged
5. **Publication**: Plugin becomes available in the marketplace

## 📝 Naming Conventions

### Plugin Names
- Use lowercase with hyphens: `my-awesome-plugin`
- Be descriptive but concise
- Prefix with `jkkn-` if JKKN-specific

### File Names
- Use lowercase with hyphens
- Be consistent with plugin name

### Command Names
- Use forward slash: `/command-name`
- Be intuitive and memorable
- Document all commands clearly

## 🐛 Reporting Issues

Found a bug in an existing plugin?

1. Check existing issues first
2. Create detailed issue report with:
   - Plugin name and version
   - Steps to reproduce
   - Expected vs actual behavior
   - Error messages/screenshots

## 💡 Plugin Ideas

Need inspiration? Consider creating plugins for:

- Code generation templates
- Testing frameworks integration
- API documentation generators
- Database schema validators
- Git workflow automation
- Deployment checklists
- Architecture pattern enforcers
- Performance profiling tools

## 📚 Resources

- [Claude Code Documentation](https://docs.claude.com/claude-code)
- [Plugin Development Guide](https://docs.claude.com/claude-code/plugins)
- [JKKN Coding Standards](./docs/coding-standards.md)
- [Example Plugins](./plugins/)

## 🤝 Community

- **Questions**: Open a GitHub Discussion
- **Bugs**: Create an Issue
- **Email**: sroja@jkkn.ac.in
- **Institution**: JKKN College of Engineering & Technology

## 📄 License

By contributing, you agree that your plugins will be maintained as part of JKKN Engineering Standards and follow institutional guidelines.

---

**Thank you for contributing to JKKN Engineering Standards!** 🎉

Your plugins help build institutional knowledge as executable infrastructure.
