# 如何使用 Azure OpenAI 的 key

Azure OpenAI 服務提供了一個強大的 API，讓用戶可以**通過特定的 endpoint（端點）訪問 OpenAI 的模型**，例如 gpt-4o-mini。

以下將詳細介紹**如何使用提供的 endpoint 和 API Key 與 Azure OpenAI 服務進行互動，並提供兩種使用方式的具體範例**。

## Endpoint 詳情

Endpoint 是 Azure OpenAI 服務的 URL，用於發送和接收請求。完整的 endpoint 包含以下部分：

* 基本端點：https://aclassopenai.openai.azure.com/

* 部署路徑：/openai/deployments/gpt-4o-mini/chat/completions
API 版本：2025-01-01-preview（以查詢參數形式指定）

### 完整的 endpoint URL 為：

```
https://aclassopenai.openai.azure.com/openai/deployments/gpt-4o-mini/chat/completions?api-version=2025-01-01-preview
```

## API Key

API Key 是用於驗證請求的密鑰，確保只有授權用戶可以訪問服務。提供的 API Key 為：

```
6b4bxxxxxxxxxxxxxxxxxb36daniel
```

注意：API Key 應妥善保管，避免在公開場合或不安全的環境中暴露。

## 使用方法

您可以使用以下兩種方法與 Azure OpenAI 的 gpt-4o-mini 模型互動：

1 .直接發送 HTTP 請求：適用於使用工具如 curl 或 Python 的 requests 庫。

2 .使用 OpenAI Python 庫：更方便，特別適合開發複雜應用。

## 方法 1：直接 HTTP 請求

這種方法直接使用完整的 endpoint URL 發送 HTTP POST 請求。需要設置以下內容：

### 請求標頭（Header）：

* **api-key**：API Key 的值（6b4bxxxxxxxxxxxxxxxxxb36daniel）

* **Content-Type**：application/json

* **請求主體（Body）**：JSON 格式的訊息

### 使用 curl 的範例

在終端機中執行以下命令：

```
curl -X POST \
"https://aclassopenai.openai.azure.com/openai/deployments/gpt-4o-mini/chat/completions?api-version=2025-01-01-preview" \
-H "api-key: 6b4bxxxxxxxxxxxxxxxxxb36daniel" \
-H "Content-Type: application/json" \
-d '{
  "messages": [
    {"role": "system", "content": "你是一個有用的助手。"},
    {"role": "user", "content": "你好，你好吗？"}
  ]
}'
```
這個命令會發送一個聊天請求，問模型「你好，你好吗？」，並以助手身份回應。

### 使用 Python 的 requests 庫 
[官方的參考](https://learn.microsoft.com/zh-tw/azure/ai-services/openai/assistants-reference-runs?tabs=python#create-thread-and-run)

以下是 Python 的範例程式碼：

```
import requests

endpoint = "https://aclassopenai.openai.azure.com/openai/deployments/gpt-4o-mini/chat/completions?api-version=2025-01-01-preview"
api_key = "6b4bxxxxxxxxxxxxxxxxxb36daniel"
headers = {
    "api-key": api_key,
    "Content-Type": "application/json"
}
data = {
    "messages": [
        {"role": "system", "content": "你是一個有用的助手。"},
        {"role": "user", "content": "你好，你好吗？"}
    ]
}

response = requests.post(endpoint, headers=headers, json=data)
print(response.json())
```
執行後，您將看到模型的回應。

關於 endpoint：在這種方法中，提供的完整 endpoint 已包含部署名稱（gpt-4o-mini）和 API 版本（2025-01-01-preview），因此無需更動即可使用。

## 方法 2：使用 OpenAI Python 庫

OpenAI 提供了一個 Python 庫，讓您可以更方便地配置和使用 Azure OpenAI 服務。這種方法需要：

* 提供基本端點：https://aclassopenai.openai.azure.com/

* 單獨指定 API 版本和部署名稱

### 範例程式碼

```
from openai import AzureOpenAI

client = AzureOpenAI(
    azure_endpoint="https://aclassopenai.openai.azure.com/",
    api_key="6b4bxxxxxxxxxxxxxxxxxb36daniel",
    api_version="2025-01-01-preview"
)

response = client.chat.completions.create(
    model="gpt-4o-mini",  # 部署名稱
    messages=[
        {"role": "system", "content": "你是一個有用的助手。"},
        {"role": "user", "content": "你好，你好吗？"}
    ]
)
```

print(response.choices[0].message.content)
關於 endpoint 的更動：在使用 OpenAI Python 庫時，應僅提供基本端點（https://aclassopenai.openai.azure.com/），因為庫會根據 model（部署名稱）和 api_version 自動構建完整的請求路徑。因此，完整的 endpoint URL 在此情況下需要調整。

### 注意事項

1 . Endpoint 的更動：

 * 直接 HTTP 請求：使用完整 endpoint，無需調整。

 * OpenAI Python 庫：僅使用基本端點，部署路徑和 API 版本由庫處理。

2 . 安全性：API Key 應保持機密，避免在代碼中硬編碼或公開分享。

3 . API 版本：

 * 確保使用的 API 版本（2025-01-01-preview）與服務相容。

 * 請注意，這是一個預覽版本，未來可能會有變更。


***

### Bearer Token

```
 'Authorization': 'Bearer eyJhbG...'
```

**Authorization 头部的格式严格要求 Bearer 和 Token 之间 只能有 一个空格**，不能有其他字符或换行，例如：

✅ 正确格式（"Bearer" 后面一个空格，然后是 Token）
