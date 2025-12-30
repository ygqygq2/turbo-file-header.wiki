# 最佳实践

团队协作和日常使用的建议。

## 团队协作

### 统一代码规范

**.fileheader/fileheader.config.yaml:**

```yaml
providers:
  - name: 'team-standard'
    languages: ['javascript', 'typescript', 'java', 'go', 'python']
    template: |
      * @file {{filePath}}
      * @author {{authorName}} <{{authorEmail}}>
      * @company {{companyName}}
      * @created {{birthtime}}
      * @modified {{mtime}}
      * @description 

# 只对源码文件生效
findFilesConfig:
  include: 'src/**/*.{ts,tsx,js,jsx,java,go,py,php}'
  exclude: '**/node_modules/**,**/dist/**,**/*.test.*'
```

**.vscode/settings.json** (项目级):

```json
{
  "turboFileHeader.companyName": "YourCompany"
}
```

**提交到 Git:**

```bash
git add .fileheader/
git add .vscode/settings.json
git commit -m "docs: add unified file header config"
```

### Code Review 检查

在 PR 中检查:

- ✅ 所有新文件是否有文件头
- ✅ 文件头格式是否统一
- ✅ 作者信息是否正确

### CI/CD 集成

可以在 CI 中检查文件头是否规范:

```bash
# 检查是否所有文件都有文件头
#!/bin/bash
for file in src/**/*.{js,ts}; do
  if ! grep -q "@file" "$file"; then
    echo "Missing file header: $file"
    exit 1
  fi
done
```

## 个人使用

### 全局配置

在全局 settings.json 中配置个人信息:

```json
{
  "turboFileHeader.userName": "Your Name",
  "turboFileHeader.userEmail": "you@example.com",
  "turboFileHeader.autoInsertOnCreateFile": true
}
```

### 项目覆盖

在特定项目中覆盖配置:

**.vscode/settings.json:**

```json
{
  "turboFileHeader.companyName": "Special Project Inc",
  "turboFileHeader.autoInsertOnCreateFile": false
}
```

## 配置最佳实践

### 1. 保持简洁

❌ **不好:**

```yaml
providers:
  - name: 'verbose'
    languages: ['javascript']
    template: |
      * @file {{filePath}}
      * @filename {{fileName}}
      * @directory {{dirPath}}
      * @author {{authorName}}
      * @email {{authorEmail}}
      * @username {{userName}}
      * @created {{birthtime}}
      * @createdBy {{authorName}}
      * @modified {{mtime}}
      * @modifiedBy {{authorName}}
```

✅ **好:**

```yaml
providers:
  - name: 'concise'
    languages: ['javascript']
    template: |
      * @file {{filePath}}
      * @author {{authorName}} <{{authorEmail}}>
      * @created {{birthtime}}
      * @modified {{mtime}}
```

### 2. 使用变量

❌ **不好 - 硬编码:**

```yaml
providers:
  - name: 'hardcoded'
    languages: ['javascript']
    template: |
      * @company Acme Corporation
      * @version 1.0.0
```

✅ **好 - 使用变量:**

```yaml
providers:
  - name: 'variable-based'
    languages: ['javascript']
    template: |
      * @company {{companyName}}
      * @version {{projectVersion}}
```

在 settings.json 中配置:

```json
{
  "turboFileHeader.companyName": "Acme Corporation",
  "turboFileHeader.customVariables": [
    {
      "name": "projectVersion",
      "value": "1.0.0"
    }
  ]
}
```

### 3. 分语言配置

为不同语言使用不同模板:

```yaml
providers:
  # JavaScript/TypeScript - 详细信息
  - name: 'frontend'
    languages: ['javascript', 'typescript', 'javascriptreact', 'typescriptreact']
    template: |
      * @file {{filePath}}
      * @description 
      * @author {{authorName}}
      * @created {{birthtime}}
      * @modified {{mtime}}

  # Java - 符合 JavaDoc
  - name: 'backend-java'
    languages: ['java']
    template: |
      * @file {{filePath}}
      * @author {{authorName}}
      * @version {{projectVersion}}
      * @since {{birthtime}}

  # Python - 简洁风格
  - name: 'python'
    languages: ['python']
    template: |
      @file {{fileName}}
      @author {{authorName}}
      @created {{birthtime}}

findFilesConfig:
  include: 'src/**/*.{js,ts,java,py}'
  exclude: '**/node_modules/**'
```

### 4. 使用合理的文件匹配

```yaml
findFilesConfig:
  # 包含: 明确指定文件类型
  include: 'src/**/*.{js,ts,jsx,tsx,java,py,go}'
  
  # 排除: 排除生成和依赖目录
  exclude: '**/{node_modules,dist,build,coverage,target,.venv}/**'
  
  # 限制: 避免处理过多文件
  maxResults: 1000
```

## 日常使用技巧

### 1. 快捷键使用

- **Ctrl+Alt+H** - 插入文件头
- **Ctrl+Alt+I** - 插入函数注释
- **Ctrl+Alt+U** - 更新文件头

### 2. 批量更新

定期批量更新项目文件头:

```bash
Ctrl+Shift+P → "Turbo File Header: Update All Files Header"
```

建议:
- 提交前运行，确保文件头最新
- 大型项目分批处理
- 配合 Git 查看变更

### 3. 新建文件自动插入

启用自动插入:

```json
{
  "turboFileHeader.autoInsertOnCreateFile": true
}
```

### 4. 忽略特定文件

在 `.fileheader/fileheader.config.yaml` 中排除不需要文件头的文件:

```yaml
findFilesConfig:
  include: 'src/**/*.{js,ts}'
  exclude: |
    **/{node_modules,dist}/**
    **/*.config.js
    **/*.test.ts
    **/index.ts
```

## 版本控制

### 提交配置文件

**应该提交:**
- `.fileheader/fileheader.config.yaml` - 团队共享模板
- `.vscode/settings.json` - 项目级设置 (可选)

**不应该提交:**
- 全局 settings.json - 个人配置

**.gitignore:**

```
# 可选: 如果不想共享项目级设置
.vscode/settings.json
```

### 配置变更管理

当修改模板配置时:

1. 先在测试文件上验证
2. 提交前批量更新现有文件
3. 在 PR 中说明变更原因
4. 通知团队成员

## 性能优化

### 1. 限制文件范围

```yaml
findFilesConfig:
  include: 'src/**/*.ts'  # 只处理源码
  exclude: '**/node_modules/**'  # 排除依赖
  maxResults: 500  # 限制数量
```

### 2. 禁用自动保存更新

对大型项目:

```json
{
  "turboFileHeader.autoUpdateOnSave": false
}
```

需要更新时手动运行批量更新。

## 多人协作

### 场景 1: 不同团队成员有不同公司

**团队配置 (.fileheader/fileheader.config.yaml):**

```yaml
providers:
  - name: 'team'
    languages: ['javascript', 'typescript']
    template: |
      * @file {{filePath}}
      * @author {{authorName}}
      * @company {{companyName}}

findFilesConfig:
  include: 'src/**/*.{js,ts}'
  exclude: '**/node_modules/**'
```

**个人配置 (settings.json):**

```json
{
  "turboFileHeader.companyName": "Your Personal Company"
}
```

### 场景 2: 开源贡献者

**项目配置 (.fileheader/fileheader.config.yaml):**

```yaml
providers:
  - name: 'opensource'
    languages: ['javascript', 'typescript', 'python']
    template: |
      * @file {{filePath}}
      * @author {{authorName}}
      * @license MIT

findFilesConfig:
  include: 'src/**/*.{js,ts,py}'
  exclude: '**/node_modules/**'
```

贡献者无需额外配置，扩展会自动获取 Git 配置的用户名和邮箱。

## 常见错误避免

### 1. ❌ 在 YAML 中配置 companyName

```yaml
# 错误! companyName 应该在 settings.json 中
companyName: 'YourCompany'
fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
```

### 2. ❌ template 包含注释符号

```yaml
providers:
  - name: 'wrong'
    languages: ['javascript']
    template: |
      /* 错误! 不要包含注释符号
      * @file {{filePath}}
      */
```

### 3. ❌ customVariables 使用 "key"

```json
{
  "turboFileHeader.customVariables": [
    {
      "key": "version",  // 错误! 应该用 "name"
      "value": "1.0.0"
    }
  ]
}
```

✅ **正确:**

```json
{
  "turboFileHeader.customVariables": [
    {
      "name": "version",
      "value": "1.0.0"
    }
  ]
}
```

## 下一步

- 查看 [Project Configuration](Project-Configuration) 了解配置详情
- 查看 [Template Examples](Template-Examples) 获取模板灵感
- 查看 [Variable Reference](Variable-Reference) 了解所有变量
- 查看 [Q&A](Q&A) 解决常见问题
