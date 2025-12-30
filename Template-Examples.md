# 模板示例

常用文件头模板集合。

## 开源项目模板

### MIT 协议

```yaml
providers:
  - name: 'mit-license'
    languages: ['javascript', 'typescript', 'python', 'go']
    template: |
      * @file {{filePath}}
      * @author {{authorName}} <{{authorEmail}}>
      * @created {{birthtime}}
      * @modified {{mtime}}
      * @license MIT
      * @see https://github.com/your-org/your-repo

findFilesConfig:
  include: 'src/**/*.{js,ts,py,go}'
  exclude: '**/node_modules/**'
```

### Apache 2.0

```yaml
providers:
  - name: 'apache-license'
    languages: ['java', 'javascript', 'typescript']
    template: |
      * @file {{fileName}}
      * @copyright Copyright © {{authorName}}
      * @license Apache-2.0
      *
      * Licensed under the Apache License, Version 2.0
      * http://www.apache.org/licenses/LICENSE-2.0

findFilesConfig:
  include: '**/*.{java,js,ts}'
  exclude: '**/node_modules/**'
```

## 企业项目模板

### 标准企业模板

```yaml
providers:
  - name: 'enterprise-standard'
    languages: ['javascript', 'typescript', 'java']
    template: |
      * @file {{filePath}}
      * @author {{authorName}} <{{authorEmail}}>
      * @company {{companyName}}
      * @copyright Copyright © {{companyName}}
      * @created {{birthtime}}
      * @modified {{mtime}}
      * @description 
      * @license Proprietary and confidential

findFilesConfig:
  include: 'src/**/*.{js,ts,java}'
  exclude: '**/{node_modules,dist,build}/**'
```

对应的 settings.json:

```json
{
  "turboFileHeader.companyName": "YourCompany"
}
```

### 带版本号模板

```yaml
providers:
  - name: 'enterprise-versioned'
    languages: ['javascript', 'typescript']
    template: |
      * @project {{projectName}}
      * @version {{projectVersion}}
      * @file {{fileName}}
      * @author {{authorName}}
      * @date {{birthtime}}
      * @updated {{mtime}}

findFilesConfig:
  include: '**/*.{js,ts}'
  exclude: '**/node_modules/**'
```

对应的 settings.json:

```json
{
  "turboFileHeader.customVariables": [
    {
      "name": "projectName",
      "value": "My Project"
    },
    {
      "name": "projectVersion",
      "value": "1.0.0"
    }
  ]
}
```

## 简洁模板

### 最小模板

```yaml
providers:
  - name: 'minimal'
    languages: ['javascript', 'typescript']
    template: |
      * @author {{authorName}}
      * @date {{birthtime}}

findFilesConfig:
  include: '**/*.{js,ts}'
  exclude: '**/node_modules/**'
```

### 简洁专业模板

```yaml
providers:
  - name: 'simple-professional'
    languages: ['javascript', 'typescript']
    template: |
      * @file {{fileName}}
      * @description 
      * @author {{authorName}}
      * @date {{birthtime}}

findFilesConfig:
  include: '**/*.{js,ts}'
  exclude: '**/node_modules/**'
```

## 多语言模板

### JavaScript/TypeScript

```yaml
providers:
  - name: 'javascript-typescript'
    languages: ['javascript', 'typescript', 'javascriptreact', 'typescriptreact']
    template: |
      * @file {{filePath}}
      * @description 
      * @module {{moduleName}}
      * @author {{authorName}} <{{authorEmail}}>
      * @created {{birthtime}}
      * @modified {{mtime}}

findFilesConfig:
  include: '**/*.{js,jsx,ts,tsx}'
  exclude: '**/{node_modules,dist,build}/**'
```

### Java

```yaml
providers:
  - name: 'java'
    languages: ['java']
    template: |
      * @file {{filePath}}
      * @author {{authorName}}
      * @version {{projectVersion}}
      * @since {{birthtime}}
      * @lastModified {{mtime}}

findFilesConfig:
  include: 'src/**/*.java'
  exclude: '**/target/**'
```

### Python

```yaml
providers:
  - name: 'python'
    languages: ['python']
    template: |
      @file {{fileName}}
      @author {{authorName}} <{{authorEmail}}>
      @created {{birthtime}}
      @modified {{mtime}}
      @description 

findFilesConfig:
  include: '**/*.py'
  exclude: '**/{__pycache__,venv,.venv}/**'
```

### Go

```yaml
providers:
  - name: 'go'
    languages: ['go']
    template: |
      @file {{fileName}}
      @package {{packageName}}
      @author {{authorName}}
      @created {{birthtime}}

findFilesConfig:
  include: '**/*.go'
  exclude: '**/vendor/**'
```

## 特定场景模板

### React 组件

```yaml
providers:
  - name: 'react-component'
    languages: ['javascriptreact', 'typescriptreact']
    template: |
      * @component {{componentName}}
      * @description 
      * @author {{authorName}}
      * @created {{birthtime}}
      * @modified {{mtime}}

findFilesConfig:
  include: 'src/**/*.{jsx,tsx}'
  exclude: '**/node_modules/**'
```

### API 接口

```yaml
providers:
  - name: 'api-interface'
    languages: ['typescript']
    template: |
      * @api {{apiName}}
      * @version {{apiVersion}}
      * @description 
      * @author {{authorName}}
      * @created {{birthtime}}

findFilesConfig:
  include: 'src/api/**/*.ts'
  exclude: '**/node_modules/**'
```

对应的 settings.json:

```json
{
  "turboFileHeader.customVariables": [
    {
      "name": "componentName",
      "value": "MyComponent"
    },
    {
      "name": "apiName",
      "value": "MyAPI"
    },
    {
      "name": "apiVersion",
      "value": "v1"
    }
  ]
}
```

## 最佳实践

1. **选择合适的模板** - 根据项目类型选择合适的模板
2. **保持简洁** - 只包含必要的字段
3. **使用变量** - 使用变量而不是硬编码
4. **分语言配置** - 为不同语言配置不同的 provider
5. **团队统一** - 团队使用统一的模板

## 下一步

- 查看 [Variable Reference](Variable-Reference) 了解所有变量
- 查看 [Project Configuration](Project-Configuration) 了解配置方法
- 查看 [Best Practices](Best-Practices) 了解最佳实践
