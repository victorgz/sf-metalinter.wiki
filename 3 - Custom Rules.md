# 🛠️ Custom Rules

Learn how to create powerful custom linting rules tailored to your Salesforce project's specific needs.

## 🎯 Why Custom Rules?

While SF Metalinter comes with many built-in rules, every Salesforce org is unique. Custom rules help you:

- **Enforce org-specific standards** (naming conventions, required fields)
- **Prevent common mistakes** in your team
- **Automate code reviews** for repetitive checks
- **Maintain consistency** across large projects

## 📋 Rule Anatomy

Every custom rule follows this structure:

```javascript
module.exports = {
  'rule-name': {
    priority: 1,                    // 1=Error, 2=Warning, 3=Info
    description: 'Rule description', // Human-readable explanation
    include: ['**/*.cls-meta.xml'], // File patterns to check (optional)
    exclude: ['**/Test*.xml'],      // File patterns to skip (optional)
    linter: function({ file, report }) {
      // Your rule logic here
      if (violation) {
        report('Error message', lineNumber);
      }
    }
  }
};
```

## 🚀 Quick Start

### 1. Create Your Rules File

Create `custom-rules.js` in your project root:

```javascript
module.exports = {
  'my-first-rule': {
    priority: 2,
    description: 'Custom fields should have help text',
    linter: function({ file, report }) {
      // Check if this is a custom field
      const fieldName = file.parsedXml?.get('//fullName')?.text();
      if (fieldName?.endsWith('__c')) {
        // Check for help text
        const helpText = file.parsedXml?.get('//inlineHelpText')?.text();
        if (!helpText) {
          report('Custom field missing help text', 1);
        }
      }
    }
  }
};
```

### 2. Use Your Custom Rules

```bash
sf metalinter lint --path force-app --rules ./custom-rules.js
```

## 🔍 Rule Context

Your linter function receives a context object with useful properties:

```javascript
linter: function({ file, report, config }) {
  // file.path         - Full file path
  // file.name         - File name
  // file.content      - Raw file content
  // file.parsedXml    - Parsed XML object (if XML file)
  // file.type         - Metadata type (e.g., 'ApexClass', 'CustomField')
  
  // report(message, line) - Report an issue
  // config            - Rule configuration
}
```

## 📝 XML Parsing

SF Metalinter uses XPath for XML querying. Here are common patterns:

### Basic Queries
```javascript
// Get single element
const apiVersion = file.parsedXml?.get('//apiVersion')?.text();

// Get multiple elements
const methods = file.parsedXml?.find('//methods');

// Check if element exists
const hasDescription = file.parsedXml?.get('//description') != null;

// Get element with specific attribute
const activeField = file.parsedXml?.get('//fields[fullName="Status__c"]');
```

### Advanced Queries
```javascript
// Elements with specific text content
const passwordAuth = file.parsedXml?.get('//protocol[text()="Password"]');

// Elements with child conditions
const requiredFields = file.parsedXml?.find('//fields[required="true"]');

// Parent-child relationships
const flowElements = file.parsedXml?.find('//Flow//elements');

// Attribute queries
const publicMethods = file.parsedXml?.find('//methods[@access="public"]');
```


## 📊 Best Practices

### ✅ Do's
- **Keep rules focused** - One rule, one responsibility
- **Use descriptive names** - `apex-class-naming` not `rule1`
- **Provide clear messages** - Help developers understand the issue
- **Include line numbers** - Makes issues easy to find
- **Test thoroughly** - Test with various metadata types
- **Document your rules** - Explain why the rule exists

### ❌ Don'ts
- **Don't make rules too broad** - Avoid catch-all rules
- **Don't ignore performance** - Complex XPath queries can be slow
- **Don't hardcode values** - Use configuration when possible
- **Don't forget edge cases** - Test with minimal/maximal examples
- **Don't break on missing elements** - Always check if elements exist

## 🚀 Performance Tips

### Efficient XPath Queries
```javascript
// ✅ Good - Specific path
const apiVersion = file.parsedXml?.get('//ApexClass/apiVersion');

// ❌ Slow - Searches entire document
const apiVersion = file.parsedXml?.get('//apiVersion');
```

## 📚 Resources

### XPath Reference
- [XPath Syntax](https://www.w3schools.com/xml/xpath_syntax.asp)
- [XPath Functions](https://www.w3schools.com/xml/xpath_functions.asp)
- [XPath Tester](http://xpather.com/)

### Salesforce Metadata
- [Metadata API Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/)
- [Metadata Types Reference](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_types_list.htm)

## 💡 Rule Ideas

Need inspiration? Here are common custom rule use cases:

- **Naming Conventions**: Enforce consistent naming across metadata
- **Security Standards**: Check for dangerous permissions or configurations
- **Documentation Rules**: Ensure proper descriptions and help text
- **Compliance Rules**: Meet industry-specific requirements (GDPR, HIPAA, etc.)