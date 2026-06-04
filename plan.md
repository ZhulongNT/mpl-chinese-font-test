<!-- EXECUTION PROTOCOL (每轮必读，这是你的执行指南)
1. file_read(plan.md)，找到第一个 [ ] 项
2. 该步标注了SOP → file_read 该SOP的🔑速查段
3. 执行该步骤 + Mini验证产出
4. file_patch 标记 [ ] → [✓]+简要结果，然后回到步骤1继续下一个[ ]
5. 所有步骤（包括验证步骤）标记完成后 → 终止检查：file_read(plan.md)确认0个[ ]残留
⚠ 禁止凭记忆执行 | 禁止跳过验证步骤 | 禁止未经终止检查就结束 | 禁止停下来输出纯文字汇报
💡 搬砖活（读大量代码/文件/网页/重复操作）优先委托subagent，保持主agent上下文干净
-->
# matplotlib+seaborn 中文字体 tofu 问题验证

需求：搜索社区方案，为每种方法创建 Jupyter notebook，通过 GitHub Actions 验证（Windows+Mac+Linux, Python 3.14），nbconvert 转 webpdf 供人工验证

约束：
- 仅限 matplotlib 或 matplotlib+seaborn 方案
- Python 3.14
- GitHub Actions 验证三个平台
- nbconvert 转 webpdf（需 playwright install）
- 用户人工验证 PDF 中文字体是否正确显示

## 探索发现

从 Google 搜索结果（CSDN、知乎、博客园、腾讯云、菜鸟教程、HackMD、GitHub Pages）整理的社区方案：

### 方案1：rcParams 临时设置法（最常见）
```python
import matplotlib.pyplot as plt
plt.rcParams['font.sans-serif'] = ['SimHei']  # 或 'Microsoft YaHei', 'PingFang SC', 'WenQuanYi Micro Hei'
plt.rcParams['axes.unicode_minus'] = False
```
- 来源：CSDN、知乎、博客园、腾讯云、菜鸟教程
- 问题：依赖系统已安装的中文字体，跨平台需要不同字体名

### 方案2：修改 matplotlibrc 文件（永久配置）
- 步骤：找到 matplotlib 字体目录 → 复制中文字体 → 修改 matplotlibrc → 删除缓存
- 来源：GitHub Pages（chengjun）、CSDN、知乎
- 问题：需要手动操作，不适合自动化

### 方案3：font_manager.FontProperties 指定字体路径
```python
from matplotlib.font_manager import FontProperties
font = FontProperties(fname='/path/to/font.ttf')
plt.title('中文标题', fontproperties=font)
```
- 来源：知乎、CSDN
- 问题：需要每次指定，不够方便

### 方案4：font_manager.fontManager.addfont() 添加字体（推荐）
```python
import matplotlib.font_manager as fm
fm.fontManager.addfont('/path/to/font.ttf')
plt.rcParams['font.sans-serif'] = ['FontName']
plt.rcParams['axes.unicode_minus'] = False
```
- 来源：Stack Overflow（英文社区推荐）
- 优点：添加字体后可全局使用

### 方案5：使用系统已安装字体（不同系统不同字体名）
- Windows: SimHei, Microsoft YaHei
- macOS: PingFang SC, Heiti TC
- Linux: WenQuanYi Micro Hei, Noto Sans CJK
- 问题：需要先检测系统可用字体

### 方案6：下载开源中文字体（如 Noto Sans CJK）
```python
# 下载字体文件
# 添加到 matplotlib
fm.fontManager.addfont('NotoSansSC-Regular.ttf')
plt.rcParams['font.sans-serif'] = ['Noto Sans SC']
```
- 来源：Stack Overflow、GitHub
- 优点：跨平台一致，不依赖系统字体

### 不确定点
- Python 3.14 的 matplotlib 兼容性（需验证）
- GitHub Actions 各平台的中文字体支持情况
- nbconvert webpdf 中文字体渲染效果

## 执行计划

1. [✓] 创建 GitHub 仓库结构
   - 创建 .github/workflows/ 目录
   - 创建 requirements.txt（matplotlib, seaborn, jupyter, nbconvert, playwright）
   - 创建 notebooks/ 目录
   - 创建 README.md

2. [D] 搜索 Stack Overflow 和 matplotlib 官方文档，补充更多方案
   - 访问 Stack Overflow 搜索结果页面
   - 访问 matplotlib 官方字体文档
   - 记录到 exploration_findings.md

3. [✓] 创建 notebook 1：方案1 - rcParams 临时设置法
   - 创建 method1_rcParams.ipynb

4. [✓] 创建 notebook 2：方案2 - 修改 matplotlibrc 文件
   - 创建 method2_matplotlibrc.ipynb

5. [✓] 创建 notebook 3：方案3 - FontProperties 指定字体路径
   - 创建 method3_font_properties.ipynb

6. [✓] 创建 notebook 4：方案4 - fontManager.addfont()
   - 创建 method4_addfont.ipynb

7. [✓] 创建 notebook 5：方案5 - 系统字体检测
   - 创建 method5_system_fonts.ipynb

8. [✓] 创建 notebook 6：方案6 - 下载开源字体（Noto Sans CJK）
   - 创建 method6_noto_sans.ipynb

9. [ ] 创建 GitHub Actions workflow
   - 创建 .github/workflows/test-fonts.yml
   - 矩阵策略：Windows, macOS, Linux
   - Python 3.14
   - 步骤：checkout → setup-python → install dependencies → playwright install → run notebooks → nbconvert to webpdf → upload artifacts

10. [ ] 创建 nbconvert 转 webpdf 脚本
    - 创建 convert_to_webpdf.py
    - 使用 nbconvert 的 WebPDFExporter
    - 需要 playwright install chromium

11. [ ] 提交到 GitHub 仓库
    - git init
    - git add .
    - git commit
    - gh repo create
    - git push

12. [ ] 触发 GitHub Actions 运行
    - 检查 workflow 状态
    - 等待运行完成
    - 下载 artifacts

13. [ ] 整理验证结果
    - 创建验证报告
    - 记录每种方法在各平台的表现
    - 供用户人工验证

---

## 验证检查点

14. [ ] **[VERIFY] 用户人工验证**
     - 用户下载 artifacts（webpdf 文件）
     - 检查每种方法的 PDF 中文字体是否正确显示
     - 记录验证结果

---
