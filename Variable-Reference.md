# 变量参考

所有可在模板中使用的变量。

## 基础变量

| 变量              | 说明                | 示例                 |
| ----------------- | ------------------- | -------------------- |
| `{{fileName}}`    | 文件名(含扩展名)    | `index.ts`           |
| `{{filePath}}`    | 文件相对路径(POSIX) | `src/utils/index.ts` |
| `{{dirPath}}`     | 目录相对路径(POSIX) | `src/utils`          |
| `{{projectName}}` | 项目名称            | `my-project`         |

## 作者信息

| 变量              | 说明     | 数据源          |
| ----------------- | -------- | --------------- |
| `{{authorName}}`  | 作者姓名 | VCS → userName  |
| `{{authorEmail}}` | 作者邮箱 | VCS → userEmail |
| `{{userName}}`    | 用户名   | 配置            |
| `{{userEmail}}`   | 用户邮箱 | 配置 → VCS      |
| `{{companyName}}` | 公司名称 | 配置            |

## 时间相关

| 变量            | 说明         | 示例                  |
| --------------- | ------------ | --------------------- |
| `{{now}}`       | 当前时间     | `2024-12-30 10:30:00` |
| `{{birthtime}}` | 文件创建时间 | VCS → 文件系统        |
| `{{mtime}}`     | 文件修改时间 | VCS → 文件系统        |

## 自定义格式

### 时间格式化

```yaml
{{now 'YYYY-MM-DD'}}           # 2024-12-30
{{now 'HH:mm:ss'}}             # 10:30:00
{{now 'YYYY年MM月DD日'}}       # 2024年12月30日
```

支持的格式符号参考 [Day.js Format](https://day.js.org/docs/en/display/format)

### 时间计算

```yaml
{{now-1 'MM'}}      # 上个月
{{now+1 'YYYY'}}    # 明年
{{now-7 'DD'}}      # 7 天前
```

## 自定义变量

在配置中定义:

```yaml
customVariables:
  - name: department
    value: 研发部
  - name: version
    value: '1.0.0'
```

使用:

```yaml
{{department}}  # 研发部
{{version}}     # 1.0.0
```

## 完整示例

```yaml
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
  - label: ' * @version'
    value: '{{version}}'
```

生成结果:

```javascript
/**
 * @file src/utils/index.ts
 * @author John Doe <john@example.com>
 * @company YourCompany
 * @date 2024-12-20 09:00:00
 * @modified 2024-12-30 10:30:00
 * @version 1.0.0
 */
```

## 下一步

- 查看[模板示例](Template-Examples)获取更多模板
- 查看[项目配置](Project-Configuration)应用到团队
