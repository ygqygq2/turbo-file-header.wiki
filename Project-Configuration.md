# 项目配置

团队协作的最佳实践 - 使用项目级配置文件。

## 为什么使用项目配置?

✅ **团队统一** - 所有成员使用相同的文件头格式  
✅ **自动同步** - 提交到 Git，团队成员自动生效  
✅ **版本控制** - 配置变更可追溯  
✅ **覆盖全局** - 项目配置优先级高于全局配置

## 快速开始

### 1. 生成配置文件

```bash
Ctrl+Shift+P → "Turbo File Header: Generate Custom Template Config File"
```

会在项目根目录生成: `.fileheader/fileheader.config.yaml`

### 2. 编辑配置

```yaml
companyName: 'Your Company'
userName: ''
userEmail: ''

fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}} <{{authorEmail}}>'
  - label: ' * @company'
    value: '{{companyName}}'
  - label: ' * @date'
    value: '{{birthtime}}'
  - label: ' * @modified'
    value: '{{now}}'
  - label: ' * @description'
    value: '{{description}}'
```

### 3. 提交到 Git

```bash
git add .fileheader/
git commit -m "feat: add unified file header config"
git push
```

### 4. 团队成员使用

团队成员 `git pull` 后，配置自动生效! 无需任何额外操作 ✨

## 配置说明

### 基本配置

```yaml
# 公司名称
companyName: 'Acme Corporation'

# 用户信息(留空则从 Git 获取)
userName: ''
userEmail: ''

# 日期格式
dateFormat: 'YYYY-MM-DD HH:mm:ss'
```

### 文件头模板

```yaml
fileheader:
  - label: ' * @file' # 标签
    value: '{{filePath}}' # 值(支持变量)
  - label: ' * @author'
    value: '{{authorName}}'
  - label: ' * @date'
    value: '{{now}}'
```

### 自定义变量

```yaml
customVariables:
  - key: projectVersion
    value: '1.0.0'
  - key: department
    value: 'R&D'

fileheader:
  - label: ' * @version'
    value: '{{projectVersion}}'
  - label: ' * @department'
    value: '{{department}}'
```

### 批量更新配置

```yaml
# 包含哪些文件
include: 'src/**/*.{ts,js}'

# 排除哪些文件
exclude: '**/node_modules/**,**/dist/**'
```

### 自动化配置

```yaml
# 创建文件时自动插入文件头
autoInsertOnCreateFile: true

# 保存文件时自动更新文件头
autoUpdateOnSave: false
```

### 函数注释配置

```yaml
functionComment:
  # JavaScript/TypeScript
  javascript:
    # 参数名在类型前
    paramNameBeforeType: false
    # 标签配置
    tags:
      description: '@description'
      param: '@param'
      returns: '@returns'

  # Java
  java:
    tags:
      description: '@description'
      param: '@param'
      returns: '@return'
```

## 完整示例

### 开源项目

```yaml
companyName: 'Open Source Community'
dateFormat: 'YYYY-MM-DD HH:mm:ss'

fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}} <{{authorEmail}}>'
  - label: ' * @created'
    value: '{{birthtime}}'
  - label: ' * @modified'
    value: '{{now}}'
  - label: ' * @license'
    value: 'MIT'
  - label: ' * @see'
    value: 'https://github.com/your-org/your-repo'

include: 'src/**/*.{ts,js,tsx,jsx}'
exclude: '**/node_modules/**,**/dist/**,**/*.test.ts'
```

### 企业项目

```yaml
companyName: 'Acme Corporation'
dateFormat: 'YYYY-MM-DD HH:mm:ss'

customVariables:
  - key: projectName
    value: 'Enterprise CRM'
  - key: version
    value: '2.0.0'
  - key: department
    value: 'R&D Department'

fileheader:
  - label: ' * @project'
    value: '{{projectName}}'
  - label: ' * @version'
    value: '{{version}}'
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}} <{{authorEmail}}>'
  - label: ' * @company'
    value: '{{companyName}}'
  - label: ' * @department'
    value: '{{department}}'
  - label: ' * @copyright'
    value: 'Copyright © {{companyName}} 2024-2025. All rights reserved.'
  - label: ' * @created'
    value: '{{birthtime}}'
  - label: ' * @modified'
    value: '{{now}}'
  - label: ' * @description'
    value: '{{description}}'
  - label: ' * @license'
    value: 'Proprietary and confidential'

include: 'src/**/*.{ts,tsx,js,jsx}'
exclude: '**/node_modules/**,**/build/**,**/dist/**'

autoInsertOnCreateFile: true
autoUpdateOnSave: false
```

## 配置优先级

```
项目配置 > 全局配置 > 默认配置
```

即:

1. `.fileheader/fileheader.config.yaml` (最高)
2. VS Code 设置中的 `turboFileHeader.*`
3. 扩展内置默认值

## 常见问题

### Q: 配置文件路径错误?

必须是项目根目录下的 `.fileheader/fileheader.config.yaml`

### Q: 修改配置后不生效?

1. 检查 YAML 语法是否正确
2. 重新加载窗口: `Ctrl+Shift+P` → `Reload Window`
3. 查看输出日志是否有错误

### Q: 如何让某个成员使用不同配置?

团队成员可以在自己的 VS Code 全局设置中覆盖特定字段。

## 最佳实践

1. **简化配置** - 只配置必要字段，其他使用默认值
2. **使用变量** - 避免硬编码，使用变量增加灵活性
3. **版本控制** - 配置文件提交到 Git
4. **文档说明** - 在配置文件顶部添加注释说明
5. **定期审查** - 定期检查配置是否还适用

## 下一步

- 查看[变量参考](Variable-Reference)了解所有变量
- 查看[模板示例](Template-Examples)获取灵感
- 查看[全局配置](Global-Configuration)了解个人设置
