# 常见问题

## 快捷键问题

### Q: 快捷键 `Ctrl+Alt+H` 无效?

**可能原因:**

1. 快捷键被其他扩展占用
2. 扩展未正确启用
3. 快捷键配置被修改

**解决方法:**

1. 打开 `设置` → `键盘快捷方式`，搜索 `turbo-file-header`
2. 检查快捷键是否被占用，右键可以重新设置
3. 检查扩展是否启用: `扩展` → 搜索 `turbo-file-header`
4. 查看 `输出` → `Turbo File Header` 通道是否有错误

### Q: 快捷键 `Ctrl+Alt+/` 无反应?

**检查项:**

1. 光标是否在函数定义行或其上一行
2. 该语言是否支持(当前支持: TS/JS/Java/Go/Python/PHP/Rust/C)
3. 函数格式是否规范(建议先格式化代码)
4. 查看输出日志: `输出` → `Turbo File Header`

---

## 文件头问题

### Q: 生成的文件头不是我想要的?

**检查顺序:**

1. **项目配置** - `.fileheader/fileheader.config.yaml` 优先级最高
2. **全局配置** - VS Code 设置中的配置
3. **默认配置** - 扩展内置默认值

**解决方法:**

- 检查项目根目录是否有 `.fileheader/fileheader.config.yaml`
- 检查 VS Code 设置: `设置` → 搜索 `turboFileHeader`
- 使用命令生成配置: `Generate Custom Template Config File`

### Q: 为什么更新文件头时 description 没变?

这是预期行为。`description` 字段默认不会被覆盖，保护你手写的描述内容。

如需修改此行为，设置:

```json
{
  "turboFileHeader.disableLabels": [] // 清空保护字段
}
```

### Q: 批量更新为什么只更新了部分文件?

检查 `include` 和 `exclude` 配置:

```json
{
  "turboFileHeader.include": "**/*",
  "turboFileHeader.exclude": "**/node_modules/**"
}
```

---

## 函数注释问题

### Q: 函数注释无法生成?

**常见原因:**

1. **光标位置不对**

   - ✅ 正确: 光标在函数定义行或其上一行
   - ❌ 错误: 光标在函数内部

2. **函数格式不规范**

   ```typescript
   // ❌ 格式混乱
   function test(a, b, c) {
     return a + b + c;
   }

   // ✅ 格式规范(建议先按 Shift+Alt+F 格式化)
   function test(a, b, c) {
     return a + b + c;
   }
   ```

3. **语言不支持**
   - 当前支持: TypeScript, JavaScript, Java, Go, Python, PHP, Rust, C
   - 其他语言暂不支持自动解析

**排查步骤:**

1. 格式化代码: `Shift+Alt+F`
2. 光标移到函数定义行
3. 按 `Ctrl+Alt+/`
4. 查看输出日志是否有错误

### Q: 函数注释的参数类型不对?

TypeScript/Java 等强类型语言会自动提取类型。  
JavaScript/Python 等动态语言无法自动推断，需要手动补充。

---

## 配置问题

### Q: 项目配置不生效?

**检查清单:**

1. 配置文件位置正确: `.fileheader/fileheader.config.yaml`
2. YAML 语法正确(注意缩进)
3. 重启 VS Code 或重新加载窗口
4. 查看输出日志是否有解析错误

**验证方法:**

```bash
# 检查 YAML 语法
cat .fileheader/fileheader.config.yaml
# 应该没有语法错误
```

### Q: 自定义变量无法使用?

示例配置:

```yaml
customVariables:
  - name: myVar
    value: 'myValue'

fileheader:
  - label: ' * @custom'
    value: '{{myVar}}' # 注意: 必须用 {{}} 包裹
```

### Q: 时间格式如何自定义?

使用 Day.js 格式:

```yaml
fileheader:
  - label: ' * @date'
    value: "{{now 'YYYY-MM-DD'}}" # 2024-12-30
  - label: ' * @time'
    value: "{{now 'HH:mm:ss'}}" # 14:30:00
  - label: ' * @datetime'
    value: "{{now 'YYYY年MM月DD日'}}" # 2024年12月30日
```

---

## Git 集成问题

### Q: 作者信息获取不到?

**检查 Git 配置:**

```bash
git config user.name    # 应该有输出
git config user.email   # 应该有输出
```

**如未配置:**

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

**或在扩展中设置:**

```json
{
  "turboFileHeader.userName": "Your Name",
  "turboFileHeader.userEmail": "your@email.com"
}
```

### Q: 文件创建时间不准确?

文件时间获取优先级:

1. **Git 记录** (最准确)
2. **文件系统** (可能不准)

对于新文件或未提交文件，使用文件系统时间。  
提交到 Git 后会使用 Git 记录的时间。

---

## 性能问题

### Q: 批量更新很慢?

**优化建议:**

1. **缩小范围:**

   ```json
   {
     "turboFileHeader.include": "src/**/*.ts",
     "turboFileHeader.exclude": "**/node_modules/**,**/dist/**"
   }
   ```

2. **使用 patternMultiline:**

   ```json
   {
     "turboFileHeader.patternMultiline": true
   }
   ```

3. **分批处理**: 不要一次更新整个项目，分目录更新

---

## 其他问题

### Q: 如何禁用某个功能?

```json
{
  "turboFileHeader.autoInsertOnCreateFile": false, // 关闭自动插入
  "turboFileHeader.autoUpdateOnSave": false, // 关闭自动更新
  "turboFileHeader.multilineComments": false, // 关闭多行注释高亮
  "turboFileHeader.highlightPlainText": false // 关闭纯文本高亮
}
```

### Q: 如何重置所有配置?

1. 打开设置: `Ctrl+,`
2. 搜索 `turboFileHeader`
3. 点击每个设置右侧的齿轮图标 → `重置设置`

或直接删除 `settings.json` 中相关配置。

### Q: 如何查看日志?

1. 打开输出面板: `Ctrl+Shift+U`
2. 下拉选择 `Turbo File Header`
3. 查看详细日志

---

## 仍有问题?

- 🐛 [提交 Bug](https://github.com/ygqygq2/turbo-file-header/issues/new?template=bug_report.md)
- ❓ [问题咨询](https://github.com/ygqygq2/turbo-file-header/issues/new?template=question.md)
- 💬 [讨论区](https://github.com/ygqygq2/turbo-file-header/discussions)
