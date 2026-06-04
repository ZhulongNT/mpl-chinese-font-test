# matplotlib+seaborn 中文字体 tofu 问题验证

## 项目目的

验证 matplotlib 和 seaborn 中文字体显示问题（tofu/方块）的各种社区解决方案。

## 验证方法

- 使用 GitHub Actions 在三个平台（Windows、macOS、Linux）上运行
- 使用 Python 3.14
- 通过 nbconvert 转为 webpdf 供人工验证

## 方案列表

1. rcParams 临时设置法
2. 修改 matplotlibrc 文件（永久配置）
3. FontProperties 指定字体路径
4. fontManager.addfont() 添加字体
5. 系统字体检测（跨平台适配）
6. 下载开源字体 Noto Sans CJK（跨平台一致）

## 使用方法

1. Fork 本仓库
2. 触发 GitHub Actions 运行
3. 下载 artifacts（webpdf 文件）
4. 人工验证 PDF 中文字体显示
