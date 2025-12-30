# 基础使用

## 文件头操作

### 生成文件头

**方式 1: 快捷键**

```
Ctrl+Alt+H
```

**方式 2: 命令面板**

```
Ctrl+Shift+P → "Turbo File Header: Add File Header"
```

### 更新文件头

使用相同的快捷键 `Ctrl+Alt+H`，如果文件头已存在，会自动更新以下字段:

- 修改时间
- 修改人(如果不同)
- 其他非保护字段

> 💡 提示: `description` 字段默认不会被覆盖

### 批量更新

```
Ctrl+Shift+P → "Turbo File Header: Batch Update File Header"
```

根据 `include` 和 `exclude` 配置批量更新多个文件。

## 函数注释

### 生成函数注释

1. 将光标移到函数名所在行或上一行
2. 按 `Ctrl+Alt+/`
3. 自动生成注释模板

**支持的语言:**

- TypeScript / JavaScript
- Java
- Go
- Python
- PHP
- Rust
- C

### 示例

**TypeScript:**

```typescript
// 光标在这里，按 Ctrl+Alt+/
function calculateSum(a: number, b: number): number {
  return a + b;
}
```

自动生成:

```typescript
/**
 * @description
 * @param {number} a
 * @param {number} b
 * @returns {number}
 */
function calculateSum(a: number, b: number): number {
  return a + b;
}
```

## 注释高亮

扩展内置注释高亮功能，自动高亮以下标签:

- `#` - 重要标记(绿色加粗)
- `!` - 警告/错误(红色)
- `?` - 问题/疑问(蓝色)
- `//` - 删除线(灰色)
- `todo` / `to-do` - 待办事项(橙色)
- `*` - 高亮标记(绿色)

示例:

```javascript
// # 重要: 这是关键逻辑
// ! 警告: 这里可能有问题
// ? 疑问: 这个参数是否必需?
// todo: 实现用户登录功能
// * 注意: 这里的逻辑比较复杂
```

## 自动化配置

### 文件创建时自动插入

```json
{
  "turboFileHeader.autoInsertOnCreateFile": true
}
```

### 保存时自动更新

```json
{
  "turboFileHeader.autoUpdateOnSave": true
}
```

## 下一步

- 查看[全局配置](Global-Configuration)自定义设置
- 查看[项目配置](Project-Configuration)团队协作
- 查看[变量参考](Variable-Reference)所有变量
