# 模板示例

常用文件头模板集合。

## 开源项目模板

### MIT 协议

```yaml
companyName: 'Open Source Community'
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
```

### Apache 2.0

```yaml
fileheader:
  - label: ' * @file'
    value: '{{fileName}}'
  - label: ' * @copyright'
    value: 'Copyright © {{authorName}} {{now "YYYY"}}'
  - label: ' * @license'
    value: 'Apache-2.0'
  - label: ' *'
    value: ''
  - label: ' * Licensed under the Apache License, Version 2.0'
    value: 'http://www.apache.org/licenses/LICENSE-2.0'
```

## 企业项目模板

### 标准企业模板

```yaml
companyName: 'Acme Corporation'
fileheader:
  - label: ' * @file'
    value: '{{filePath}}'
  - label: ' * @author'
    value: '{{authorName}} <{{authorEmail}}>'
  - label: ' * @company'
    value: '{{companyName}}'
  - label: ' * @copyright'
    value: 'Copyright © {{companyName}} {{now "YYYY"}}'
  - label: ' * @created'
    value: '{{birthtime}}'
  - label: ' * @modified'
    value: '{{now}}'
  - label: ' * @description'
    value: '{{description}}'
  - label: ' * @license'
    value: 'Proprietary and confidential'
```

### 带版本号模板

```yaml
customVariables:
  - key: projectVersion
    value: '1.0.0'

fileheader:
  - label: ' * @project'
    value: '{{projectName}}'
  - label: ' * @version'
    value: '{{projectVersion}}'
  - label: ' * @file'
    value: '{{fileName}}'
  - label: ' * @author'
    value: '{{authorName}}'
  - label: ' * @date'
    value: '{{birthtime "YYYY-MM-DD"}}'
  - label: ' * @updated'
    value: '{{now "YYYY-MM-DD HH:mm"}}'
```

## 简洁模板

### 最小模板

```yaml
fileheader:
  - label: ' * @author'
    value: '{{authorName}}'
  - label: ' * @date'
    value: '{{now "YYYY-MM-DD"}}'
```

### 单行模板

```yaml
fileheader:
  - label: '//'
    value: 'Author: {{authorName}} | Date: {{now "YYYY-MM-DD"}} | File: {{fileName}}'
```

## 特殊语言模板

### Python (使用 """)

```yaml
fileheader:
  - label: '"""'
    value: ''
  - label: '@file'
    value: '{{fileName}}'
  - label: '@author'
    value: '{{authorName}}'
  - label: '@date'
    value: '{{now}}'
  - label: '"""'
    value: ''
```

### Shell/Ruby (使用 #)

```yaml
fileheader:
  - label: '#'
    value: 'File: {{fileName}}'
  - label: '#'
    value: 'Author: {{authorName}}'
  - label: '#'
    value: 'Date: {{now "YYYY-MM-DD"}}'
```

## 中文模板

```yaml
companyName: '你的公司'
fileheader:
  - label: ' * @文件'
    value: '{{filePath}}'
  - label: ' * @作者'
    value: '{{authorName}}'
  - label: ' * @公司'
    value: '{{companyName}}'
  - label: ' * @创建时间'
    value: '{{birthtime "YYYY年MM月DD日"}}'
  - label: ' * @修改时间'
    value: '{{now "YYYY年MM月DD日 HH:mm"}}'
  - label: ' * @描述'
    value: '{{description}}'
```

## 下一步

- 将模板保存到 `.fileheader/fileheader.config.yaml`
- 提交到 Git 让团队使用
- 查看[项目配置](Project-Configuration)了解更多
