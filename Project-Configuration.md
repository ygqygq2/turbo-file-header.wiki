# 项目配置

团队协作的最佳实践 - 使用项目级模板配置文件。

## 为什么使用项目配置?

✅ **团队统一** - 所有成员使用相同的文件头格式  
✅ **自动同步** - 提交到 Git，团队成员自动生效  
✅ **版本控制** - 配置变更可追溯  
✅ **模板定义** - YAML 定义模板，settings.json 定义变量值

## 快速开始

### 1. 生成配置文件

```bash
Ctrl+Shift+P → "Turbo File Header: Generate Custom Template Config File"
```

会在项目根目录生成: `.fileheader/fileheader.config.yaml`

### 2. 编辑 YAML 模板

```yaml
# 这是项目级模板配置文件
# providers 定义不同语言的文件头模板

providers:
  - name: 'javascript-typescript'
    languages: ['javascript', 'typescript', 'javascriptreact', 'typescriptreact']
    template: |
      * @file          {{filePath}}
      * @description   
      * @author        {{authorName}} <{{authorEmail}}>
      * @createTime    {{birthtime}}
      * @lastModified  {{mtime}}
      * Copyright ©{{companyName}} All rights reserved

  - name: 'java'
    languages: ['java']
    template: |
      * @file          {{filePath}}
      * @author        {{authorName}}
      * @date          {{birthtime}}
      * @modified      {{mtime}}

# 批量更新文件配置
findFilesConfig:
  include: '**/*.{js,ts,tsx,jsx,java}'
  exclude: '**/{node_modules,dist,build}/**'
```

### 3. 配置 settings.json (可选)

在项目级或全局 settings.json 中配置变量值:

```json
{
  "turboFileHeader.companyName": "YourCompany",
  "turboFileHeader.customVariables": [
    {
      "name": "projectVersion",
      "value": "1.0.0"
    }
  ]
}
```

### 4. 提交到 Git

```bash
git add .fileheader/
git commit -m "feat: add unified file header config"
git push
```

### 5. 团队成员使用

团队成员 `git pull` 后，配置自动生效! ✨

## 配置说明

### YAML 配置文件结构

`.fileheader/fileheader.config.yaml` 用于定义文件头**模板**，不定义变量值。

#### providers 配置

```yaml
providers:
  - name: 'provider-name'        # Provider 名称 (必填)
    languages: ['javascript']     # 支持的语言列表 (必填)
    template: |                   # 模板内容，不含注释符号 (必填)
      * @file {{filePath}}
      * @author {{authorName}}
```

**说明:**
- `name`: Provider 名称，自定义
- `languages`: 语言列表，支持 `javascript`, `typescript`, `java`, `python`, `go` 等
- `template`: 模板内容，使用 `{{变量名}}` 插入变量，**不要包含** `/*` `*/` 等注释符号

#### findFilesConfig 配置

```yaml
findFilesConfig:
  include: '**/*.{js,ts}'              # 包含的文件 (必填)
  exclude: '**/node_modules/**'        # 排除的文件 (必填)
  maxResults: 1000                     # 最大结果数 (可选，默认 1000)
```

### VSCode settings.json 配置

用于配置**变量值**和**扩展行为**，不定义模板。

#### 基本配置

```json
{
  "turboFileHeader.companyName": "YourCompany",
  "turboFileHeader.userName": "",
  "turboFileHeader.userEmail": "",
  "turboFileHeader.dateFormat": "YYYY-MM-DD HH:mm:ss"
}
```

#### 自定义变量

```json
{
  "turboFileHeader.customVariables": [
    {
      "name": "projectVersion",
      "value": "1.0.0"
    },
    {
      "name": "department",
      "value": "R&D"
    }
  ]
}
```

在模板中使用: `{{projectVersion}}`, `{{department}}`

#### 自动化配置

```json
{
  "turboFileHeader.autoInsertOnCreateFile": true,
  "turboFileHeader.autoUpdateOnSave": false
}
```

## 完整示例

### 开源项目

**.fileheader/fileheader.config.yaml:**

```yaml
providers:
  - name: 'opensource'
    languages: ['javascript', 'typescript', 'python', 'go']
    template: |
      * @file {{fileName}}
      * @author {{authorName}}
      * @license MIT
      * @see https://github.com/your-org/your-repo

findFilesConfig:
  include: 'src/**/*.{js,ts,py,go}'
  exclude: '**/node_modules/**'
```

**.vscode/settings.json:**

```json
{
  "turboFileHeader.companyName": "Open Source Community"
}
```

### 企业项目

**.fileheader/fileheader.config.yaml:**

```yaml
providers:
  - name: 'enterprise'
    languages: ['javascript', 'typescript', 'java']
    template: |
      * @project      {{projectName}}
      * @file         {{filePath}}
      * @author       {{authorName}} <{{authorEmail}}>
      * @company      {{companyName}}
      * @copyright    Copyright © {{companyName}}
      * @created      {{birthtime}}
      * @modified     {{mtime}}
      * @description  
      * @license      Proprietary and confidential

findFilesConfig:
  include: 'src/**/*.{js,ts,java}'
  exclude: '**/{node_modules,dist,build}/**'
```

**.vscode/settings.json:**

```json
{
  "turboFileHeader.companyName": "YourCompany",
  "turboFileHeader.customVariables": [
    {
      "name": "projectName",
      "value": "Enterprise CRM"
    },
    {
      "name": "department",
      "value": "R&D Department"
    }
  ],
  "turboFileHeader.autoInsertOnCreateFile": true
}
```

## 配置优先级

```
项目 settings.json > 全局 settings.json > 默认配置
```

YAML 配置文件只定义模板，不定义变量值。

## 常见问题

### Q: 为什么要分两个文件配置?

- **YAML 文件** - 定义模板结构，团队共享，提交到 Git
- **settings.json** - 定义变量值和行为，可个人定制

### Q: 修改配置后不生效?

1. 检查 YAML 语法
2. 重新加载窗口: `Ctrl+Shift+P` → `Reload Window`
3. 查看输出日志

### Q: 团队成员能否自定义?

可以！团队成员在自己的 settings.json 中可以覆盖变量值。

## 最佳实践

1. **模板放 YAML** - 团队统一的模板结构
2. **变量放 settings** - 个性化的值
3. **提交 YAML** - 提交到 Git
4. **不提交 settings** - 个人设置加入 .gitignore

## 下一步

- 查看 [Variable Reference](Variable-Reference) 了解所有变量
- 查看 [Template Examples](Template-Examples) 获取更多模板
- 查看 [Best Practices](Best-Practices) 团队协作建议
