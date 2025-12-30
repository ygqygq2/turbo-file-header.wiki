# 最佳实践

团队协作和日常使用的建议。

## 团队协作

### 统一代码规范

```yaml
# .fileheader/fileheader.config.yaml
companyName: 'Your Company'

fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}} <{{authorEmail}}>'
  - label: ' * @company'
    value: '{{companyName}}'
  - label: ' * @created'
    value: '{{birthtime}}'
  - label: ' * @modified'
    value: '{{now}}'
  - label: ' * @description'
    value: '{{description}}'

# 只对源码文件生效
include: 'src/**/*.{ts,tsx,js,jsx,java,go,py,php}'
exclude: '**/node_modules/**,**/dist/**,**/*.test.*'
```

**提交到 Git:**

```bash
git add .fileheader/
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
# 检查是否所有源文件都有文件头
find src -name "*.ts" -exec grep -L "@file" {} \;
```

## 日常使用技巧

### 快捷键记忆

```
Ctrl + Alt + H  (Header)     - 文件头
Ctrl + Alt + /  (Comment)    - 函数注释
```

### 自动化工作流

**方案 1: 创建时自动插入**

```json
{
  "turboFileHeader.autoInsertOnCreateFile": true,
  "turboFileHeader.include": "src/**/*.{ts,js}"
}
```

**方案 2: 保存时自动更新(谨慎使用)**

```json
{
  "turboFileHeader.autoUpdateOnSave": true
}
```

> ⚠️ 注意: `autoUpdateOnSave` 可能影响性能，建议只在小项目使用

### 批量操作技巧

**场景 1: 新项目初始化**

```bash
1. 生成配置文件
2. 设置 include/exclude
3. 批量更新: Ctrl+Shift+P → "Batch Update File Header"
```

**场景 2: 更新特定目录**

修改配置:

```yaml
include: 'src/utils/**/*.ts' # 只更新 utils 目录
```

然后批量更新。

## 配置策略

### 最小配置

只配置必要信息:

```yaml
companyName: 'Your Company'

fileheader:
  - label: ' * @author'
    value: '{{authorName}}'
  - label: ' * @date'
    value: '{{now "YYYY-MM-DD"}}'
```

### 完整配置

包含所有常用信息:

```yaml
companyName: 'Your Company'
customVariables:
  - key: version
    value: '1.0.0'

fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}} <{{authorEmail}}>'
  - label: ' * @company'
    value: '{{companyName}}'
  - label: ' * @version'
    value: '{{version}}'
  - label: ' * @created'
    value: '{{birthtime}}'
  - label: ' * @modified'
    value: '{{now}}'
  - label: ' * @description'
    value: '{{description}}'
```

选择适合团队的配置复杂度。

## 不同场景

### 开源项目

重点: 许可证、贡献者、项目链接

```yaml
fileheader:
  - label: ' * @file'
    value: '{{fileName}}'
  - label: ' * @author'
    value: '{{authorName}}'
  - label: ' * @license'
    value: 'MIT'
  - label: ' * @see'
    value: 'https://github.com/your-org/your-repo'
```

### 商业项目

重点: 版权、保密性、公司信息

```yaml
fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}}'
  - label: ' * @company'
    value: '{{companyName}}'
  - label: ' * @copyright'
    value: 'Copyright © {{companyName}} {{now "YYYY"}}'
  - label: ' * @license'
    value: 'Proprietary and confidential'
```

### 个人项目

重点: 简洁、个人风格

```yaml
fileheader:
  - label: '//'
    value: 'Author: {{authorName}} | Date: {{now "YYYY-MM-DD"}}'
```

## 函数注释最佳实践

### 格式化后再生成

```typescript
// 1. 先写函数
function calculateTotal(items, tax) {
  return items.reduce((sum, item) => sum + item.price, 0) * (1 + tax);
}

// 2. 格式化代码 (Shift+Alt+F)
function calculateTotal(items: Item[], tax: number): number {
  return items.reduce((sum, item) => sum + item.price, 0) * (1 + tax);
}

// 3. 光标移到函数定义行，按 Ctrl+Alt+/
/**
 * @description
 * @param {Item[]} items
 * @param {number} tax
 * @returns {number}
 */
function calculateTotal(items: Item[], tax: number): number {
  return items.reduce((sum, item) => sum + item.price, 0) * (1 + tax);
}

// 4. 补充描述
/**
 * @description 计算商品总价(含税)
 * @param {Item[]} items - 商品列表
 * @param {number} tax - 税率
 * @returns {number} 含税总价
 */
```

### 保持注释更新

函数签名变更时:

1. 删除旧注释
2. 重新按 `Ctrl+Alt+/` 生成
3. 补充描述

## 性能优化

### 合理设置 include/exclude

```yaml
# ❌ 范围太大
include: '**/*'

# ✅ 精确范围
include: 'src/**/*.{ts,tsx,js,jsx}'
exclude: '**/{node_modules,dist,build}/**'
```

### 使用 patternMultiline

对于大型项目:

```json
{
  "turboFileHeader.patternMultiline": true
}
```

可以提升批量更新性能。

## 避免常见错误

### ❌ 错误做法

1. **过度使用自动保存更新**

   ```json
   // 可能导致频繁修改文件
   "turboFileHeader.autoUpdateOnSave": true
   ```

2. **配置文件语法错误**

   ```yaml
   # 缺少引号导致解析失败
   fileheader:
     - label: * @file
   ```

3. **在函数体内生成注释**
   ```typescript
   function test() {
     // ❌ 光标在这里按 Ctrl+Alt+/ 无效
     console.log('test');
   }
   ```

### ✅ 正确做法

1. **手动触发更新**

   ```
   需要时按 Ctrl+Alt+H
   ```

2. **检查 YAML 语法**

   ```yaml
   fileheader:
     - label: ' * @file' # 带引号
       value: '{{filePath}}'
   ```

3. **光标定位在函数定义行**
   ```typescript
   // ✅ 光标在函数名这行
   function test() {
     console.log('test');
   }
   ```

## Git 工作流

### 初始化项目

```bash
# 1. 生成配置
Ctrl+Shift+P → "Generate Custom Template Config File"

# 2. 编辑配置
vim .fileheader/fileheader.config.yaml

# 3. 批量添加文件头
Ctrl+Shift+P → "Batch Update File Header"

# 4. 提交
git add .
git commit -m "docs: add file headers"
```

### 新成员加入

```bash
# 1. 克隆项目
git clone <repo>

# 2. 安装扩展
code --install-extension ygqygq2.turbo-file-header

# 3. 直接使用，无需配置 ✨
```

## 总结

**核心原则:**

1. 🎯 **配置简单化** - 只配置必要内容
2. 📦 **版本控制** - 项目配置提交到 Git
3. 🔄 **定期维护** - 定期检查更新配置
4. 👥 **团队沟通** - 配置变更提前通知团队
5. ⚡ **性能优先** - 合理设置范围和自动化

**推荐工作流:**

```
个人使用: 全局配置 + 手动触发
团队协作: 项目配置 + 自动创建 + 手动更新
```
