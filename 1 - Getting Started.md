# 🚀 Getting Started

Welcome to SF Metalinter! This guide will help you get up and running quickly.

## 📦 Installation

SF Metalinter is a Salesforce CLI plugin. Install it using:

```bash
sf plugins install sf-metalinter
```

> ⚠️ **Warning**: Because this plugin is not signed, you will get a warning saying: "This plugin is not digitally signed and its authenticity cannot be verified". This is expected, and you will have to answer y (yes) to proceed.

### Verify Installation
```bash
sf metalinter --version
```

## 🎯 Usage

Run the linter on your Salesforce metadata:

```bash
sf metalinter lint
```

### Available Options

| Option | Short | Description | Required | Default | Available Options |
|--------|-------|-------------|----------|---------|-------------------|
| `--path` | `-p` | Comma-separated list of folders/files to lint | No | `force-app` | - |
| `--rules` | `-r` | Path to custom rules file | No | - | - |
| `--format` | `-f` | Output format for the results | No | - | `json`, `csv` |
| `--severity` | `-s` | Exit with non-zero code when issues of this severity or higher are found | No | `none` | `error`, `warning`, `info`, `none` |

### Usage Examples
```bash
# Lint default force-app directory
sf metalinter lint

# Lint specific directory
sf metalinter lint --path force-app/

# Lint with custom rules file
sf metalinter lint --rules ./my-rules.js

# Lint multiple directories / files
sf metalinter lint --path force-app/main/default/objects/,force-app/main/default/objects/Account/Account.object-meta.xml
```

## ⚙️ Configuring the rules

By default, SF Metalinter comes with a predefined set of rules that enforce common Salesforce best practices. You can view all available built-in rules in the [Built-in Rules](https://github.com/victorgz/sf-metalinter/wiki/2---Built-in-Rules) documentation.

### Rules Configuration file

By creating a rules configuration file and passing it as a parameter (`--rules`), you can:

1. **Configure which rules to execute** - Select which rules will be executed, and their severity levels
2. **Include or exclude files** - Control which files are subject to linting for each rule
3. **Add custom rules** - Create your own linting rules tailored to your organization's needs

To learn how to build custom rules, refer to the [Custom Rules](https://github.com/victorgz/sf-metalinter/wiki/3---Custom-Rules) documentation.

### Example of Rules Configuration File

Create a `my-rules.js` file in your project root:

```javascript
module.exports = {
  // CONFIGURE BUILT-IN RULES
  // Note: only rules included in this file will be executed when metalinter runs
  "missing-description": {
    priority: 1, // 1=error, 2=warning, 3=info
    include: ['**/*.field-meta.xml'] // Rule will be executed only on Field metadata files
  },
  
  "deprecated-api-version": {
    priority: 2
  },
  
  "flow-inactive": {
    priority: 2,
    exclude: ['**/DEPRECATED_*.flow-meta.xml'] // Rule won't be executed on files matching this glob pattern
  },
  
  // CUSTOM RULE EXAMPLE
  "custom-field-missing-help-text": {
    priority: 2,
    description: 'Custom fields should have help text',
    linter: function({ file, report }) {
      const fieldName = file.parsedXml?.get('//fullName')?.text();
      if (fieldName?.endsWith('__c')) {
        const helpText = file.parsedXml?.get('//inlineHelpText')?.text();
        if (!helpText) {
          report('Custom field missing help text');
        }
      }
    }
    include: ['**/*.field-meta.xml']
  }
};
```

### Running with Custom Rules

Once you've created your `my-rules.js` configuration file, you can run the linter with your custom rules:

```bash
# Run linter with custom rules configuration
sf metalinter lint --path force-app/ --rules my-rules.js
```

This command will:
- ✅ Lint all files in the `force-app/` directory
- ✅ Execute only the rules defined in your `my-rules.js` file
- ✅ Apply the custom priority levels and include/exclude patterns you specified
- ✅ Run your custom validation rule bypass check on validation rule files
