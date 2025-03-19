# Azure OpenAI 紹介


Azure OpenAI 服務提供 **REST API 存取 OpenAI 的強大語言模型，包括 o3-mini、o1、o1-mini、GPT-4o、GPT-4o mini、GPT-4 Turbo with Vision、GPT-4、GPT-3.5-Turbo 和 Embeddings 模型系列**。 這些模型可以輕鬆地適應您的特定工作，包括但不限於內容產生、摘要、影像理解、語意搜尋，以及將自然語言翻譯為程式碼。 用戶可以透過 REST API、 [Python/C#/JS/Java/Go SDK](https://learn.microsoft.com/zh-tw/azure/ai-services/openai/supported-languages) 來存取服務。

| 主要功能   | 聊天完成 (Chat Completions) | AI 助手 (Assistants API) |
|------------|----------------------------|--------------------------|
| **用途**   | 生成基於對話的 AI 回應       | 提供更複雜、可持續的 AI 助手 |
| **交互方式** | 單次請求獲取回應（stateless） | 可管理多輪對話，具有持久性（stateful） |
| **記憶功能** | 需手動傳遞完整對話歷史       | 內建「執行緒」，可記住上下文 |
| **工具使用** | 需自行處理額外功能（如函數調用） | 原生支持工具（如代碼解釋器、文件處理） |
| **適合場景** | **快速生成對話回應，如即時聊天** | 需要**長期對話**、上下文管理或更複雜任務的 AI 助手 。 <br>客戶服務助手、知識庫檢索、**自動化工作流程**等 |
| **模型調用方法** | `client.chat.completions.create` (直接與模型對話)       | `client.beta.threads.create_and_run` (透過 Assistant 互動)      |
| **API 金鑰/端點配置** | 硬編碼 (不安全) 或環境變數                          | 環境變數 (安全), .env                                               |

## 使用 .env 文件（推荐）

**如果你不想手动设置环境变量，可以使用 .env 文件搭配 dotenv 库。**


* 创建 .env 文件（放在项目根目录）

```
AZURE_OPENAI_API_KEY=your-api-key-here
AZURE_OPENAI_ENDPOINT=https://your-endpoint.openai.azure.com
```
* 修改 Python 代码
```
from openai import AzureOpenAI
from dotenv import load_dotenv
import os

# 载入 .env 文件中的环境变量
load_dotenv()

client = AzureOpenAI(
    api_key=os.getenv("AZURE_OPENAI_API_KEY"),
    api_version="2024-08-01-preview",
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT")
)
```

***

| 特性                 | 代碼片段 1 (聊天完成)                                | 代碼片段 2 (Assistants API)                                  |
| :------------------- | :--------------------------------------------------- | :------------------------------------------------------------- |
| **API 版本** | `2025-01-01-preview`                                 | `2024-08-01-preview`                                           |
| **主要功能** | 聊天完成 (Chat Completions)                           | AI 助手 (Assistants API)                                      |
| **模型調用方法** | `client.chat.completions.create` (直接與模型對話)       | `client.beta.threads.create_and_run` (透過 Assistant 互動)      |
| **互動模式** | 標準聊天模型調用                                     | 建立 AI 機器人 (Assistant) 後對話                               |
| **功能範疇** | 簡單問答、基本聊天任務                                 | 工具使用、檔案檢索、對話歷史管理等複雜 AI 助手功能               |
| **API 金鑰/端點配置** | 硬編碼 (不安全) 或環境變數                          | 環境變數 (安全)                                                |
| **主要優勢** | 簡單易用，適用於基本聊天需求                           | 支援更複雜的 AI 助手功能，適用於需要工具整合、長期對話等場景 |
| **主要應用場景** | 簡單的問答系統、聊天機器人                             | 客戶服務助手、知識庫檢索、自動化工作流程等                     |