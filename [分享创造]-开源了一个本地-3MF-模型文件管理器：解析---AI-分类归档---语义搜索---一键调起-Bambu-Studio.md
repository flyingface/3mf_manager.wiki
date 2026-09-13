起因是 MakerWorld 下载的 3MF 全堆在 Downloads，文件名乱、找不到、重复下。写了自用一段时间，现在整理开源。

主要功能

拖拽上传，字节级解析 3MF（标题/作者/设计 ID/几何规模/打印板），内嵌缩略图直接提取
规则 + 可选 LLM 智能分类，一键归档并按规则重命名；AI 批量整理（进度实时可见，整理计划预览后统一应用）
SHA-256 去重；标签、附件关联、回收站、HEIC 缩略图自动转码
语义搜索 + 多轮对话助手（流式输出，回复里的文件卡片可直接归档/打标）
一键调起 Bambu Studio 切片；macOS 支持 launchd 开机自启
技术点

零第三方运行时依赖：纯 Python 标准库 + SQLite，uv sync 即跑
前端单文件 static/index.html，原生 JS 无构建
LLM 走 OpenAI 兼容端点：Ollama / DeepSeek / 通义均可，不配置也完全可用
GitHub: https://github.com/flyingface/3mf_manager 欢迎 star / issue / PR，尤其想收 Windows/Linux 上的实际使用反馈。