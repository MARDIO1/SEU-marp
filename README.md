# SEU Marp 东南大学演示文稿模板 v5.1

基于 Marp 的东南大学视觉识别系统主题模板

## ✅ 已修复问题

### 1. 页码格式问题 ✅
**修复前**：显示 `第 $[page] 页 / $[total] 页`（变量未替换）  
**修复后**：使用 Marp 自动页码，页脚显示"作者 | 日期"，右下角显示页码

**解决方案**：
```yaml
---
marp: true
theme: seu
paginate: true
header: '东南大学 | **SEU Presentation**'
footer: '作者：马丢 | 日期：2025.12.18'  # 移除了页码变量
---
```

### 2. 分栏语法问题 ✅
**修复前**：显示原始代码 `::: columns`（Pandoc语法）  
**修复后**：使用 HTML `<div>` 语法，完美渲染分栏布局

**解决方案**：
```markdown
<div class="columns">
<div class="column" style="flex: 6">

#### 左栏内容（60%宽度）
- 列表项1
- 列表项2

</div>
<div class="column" style="flex: 4">

#### 右栏内容（40%宽度）
![图片](url)

</div>
</div>
```

### 3. 内容溢出问题 ✅
**修复前**：表格底部被页脚遮挡  
**修复后**：增加底部 padding 到 80px，所有内容完整可见

## ⚠️ 已知问题

### 校徽显示问题
**状态**：Header 右侧校徽图片未显示

**可能原因**：
1. Marp CLI 在处理 CSS `::after` 伪元素的 `background-image` 时可能存在路径解析问题
2. 相对路径在 HTML 输出中可能无法正确加载

**临时解决方案1 - 使用 HTML 图片**：
```yaml
header: '<span>东南大学 | <strong>SEU Presentation</strong></span><img src="theme/images/seu_logo.png" style="position:absolute;right:50px;height:45px;filter:brightness(0) invert(1);">'
```

**临时解决方案2 - 使用 base64 编码**：
将图片转换为 base64 编码后直接嵌入 CSS：
```css
:root header::after {
  background-image: url("data:image/png;base64,iVBORw0KG...");
}
```

**临时解决方案3 - 不显示校徽**：
如果校徽不重要，可以移除 CSS 中的 `::after` 部分，只保留文字 header

## 🎨 使用方法

### 1. 安装 Marp CLI
```bash
npm install -g @marp-team/marp-cli
```

### 2. 创建演示文稿
参考 `templates/basic.md` 编写您的内容

### 3. 生成 HTML
```bash
cd 美术资源库/东南大学PPT库/SEU-marp
npx @marp-team/marp-cli templates/basic.md --html -o output.html --allow-local-files
```

### 4. 生成 PDF
```bash
npx @marp-team/marp-cli templates/basic.md --pdf -o output.pdf --allow-local-files
```

## 📋 页面类型

### 首页 (homePage)
```markdown
<!-- _class: homePage -->

# 标题
## 副标题
```

### 目录页 (contents)
```markdown
<!-- _class: contents -->

# 目录
1. **章节一** - 描述
2. **章节二** - 描述
```

### 内容页 (contentPage)
```markdown
<!-- _class: contentPage -->

## 章节标题
内容...
```

### 紧凑内容页 (compact)
适用于内容较多的页面
```markdown
<!-- _class: contentPage -->
<!-- _class: compact -->

## 技术细节
内容...
```

### 感谢页 (thanksPage)
```markdown
<!-- _class: thanksPage -->

# 谢谢！
## 问题与讨论
```

## 🎯 特性

- ✅ 东南大学标准配色（绿色 #587558 + 黄色 #FDD000）
- ✅ 完整的页面类型支持
- ✅ HTML 分栏布局
- ✅ 表格、代码块、引用块样式优化
- ✅ 自动页码和页脚
- ✅ 响应式设计
- ⚠️ 校徽显示（需要手动解决）

## 📝 版本历史

### v5.1 (2025.12.18)
- ✅ 修复页码变量语法错误
- ✅ 修复分栏 Markdown 语法（改用 HTML）
- ✅ 修复内容溢出问题
- ⚠️ 校徽显示问题待解决

## 🔧 故障排除

### 问题：生成的 PDF 中文显示异常
**解决**：安装中文字体支持
```bash
# Windows
已内置微软雅黑

# Linux
sudo apt-get install fonts-wqy-microhei
```

### 问题：图片无法显示
**解决**：使用 `--allow-local-files` 参数
```bash
npx @marp-team/marp-cli input.md --pdf --allow-local-files
```

### 问题：分栏不生效
**检查**：
1. 确保使用 HTML `<div>` 语法，不是 Markdown `::: columns`
2. `<div>` 标签前后必须有空行

## 📧 联系方式

如有问题，请参考 Marp 官方文档：https://marpit.marp.app/
