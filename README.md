# 招聘资料助手 · T01 发布版

Streamlit 招聘资料助手的内测发布副本。支持按关键词/地点检索招聘资料、查看原文、Excel 批量导入；配置模型接口后可使用 AI 提取与问答。

## 启动

在含 `app.py` 的目录打开终端：

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

首次启动会自动创建空资料库（`data/jobs.db`），无需手工建表。

## 准备教学数据

1. 右上角切换到「资料管理视图」。
2. 打开「Excel 批量导入」，选择 `materials/01_教学模拟招聘资料_20条.xlsx`。
3. 检查预览后点「确认批量导入」，确认新增 20 条。
4. 切回「求职者视图」，搜索「Python」或「助理」验证结果。

只使用已核准的合成教学数据，不要导入真实招聘资料。

## 模型配置（可选）

不配置时，搜索、原文查看和 Excel 导入仍可正常使用；AI 提取和问答会提示缺少配置。

本地在项目根目录新建 `.env`，按 `.env.example` 填写：

```toml
COURSE_API_KEY = "课程提供的测试密钥"
COURSE_BASE_URL = "课程接口地址"
COURSE_MODEL = "课程模型名"
```

云端部署时，在 Streamlit Cloud 的 **Advanced settings → Secrets** 中填入同名三项，代码会自动读取，不需要修改。

真实密钥只放在本地 `.env` 或平台 Secrets 中，不提交到 Git。

## 数据与限制

- 云端 SQLite 文件在应用重启或重新部署后会清空，内测写入不作为永久存储。
- 发布包内只包含合成样例，不含真实数据库和真实招聘资料。

## 文件位置

| 文件 | 负责什么 |
| --- | --- |
| `app.py` | 两种视图、搜索结果、单份录入和历史资料 |
| `core/qa_page.py`、`core/qa.py` | 选资料、看原文、提问和证据校验 |
| `core/excel_page.py`、`core/excel_importer.py` | Excel 预览、校验与确认入库 |
| `core/storage.py` | SQLite 保存、导入和检索 |
| `core/extractor.py` | AI 提取与配置读取 |
