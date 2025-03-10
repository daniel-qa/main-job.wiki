# FastAPI

https://fastapi.tiangolo.com

FastAPI 是後端技術，用來處理並回應來自前端的請求，與處理資料庫、認證、以及處理業務邏輯的後端工作相關。如果你在開發一個後端服務，它是個非常快速且現代化的方案。

* 1 首先，確保安裝了 FastAPI 和 Uvicorn，Uvicorn 是一個用來運行 FastAPI 應用的 ASGI 伺服器。

```
pip install fastapi uvicorn
```

* 2 創建 FastAPI 應用

假設你創建一個名為 main.py 的檔案來定義後端應用，內容如下：

```
# main.py
from fastapi import FastAPI
from pydantic import BaseModel

# 創建 FastAPI 應用
app = FastAPI()

# 定義請求數據模型
class Item(BaseModel):
    name: str
    description: str = None
    price: float
    tax: float = None

# 設計一個簡單的 GET 端點
@app.get("/")
def read_root():
    return {"message": "Hello, World!"}

# 設計一個帶參數的 GET 端點
@app.get("/items/{item_id}")
def read_item(item_id: int, q: str = None):
    return {"item_id": item_id, "q": q}

# 設計一個 POST 端點，接收 JSON 數據
@app.post("/items/")
def create_item(item: Item):
    return {"name": item.name, "price": item.price}
```

* 3 . 啟動應用

在命令行中，使用 uvicorn 來啟動 FastAPI 應用：

```
uvicorn main:app --reload
```
這樣就會在 http://localhost:8000 啟動一個開發伺服器。你可以在瀏覽器中訪問它，或者使用 Postman 來測試。

**main:app**	

main 代表 Python 檔案名稱（不包含 .py），app 是該檔案內部的 FastAPI 應用實例。

**--reload**	開發模式自動重新載入（Auto Reload），當 Python 代碼變更時，伺服器會自動重啟，適合開發環境使用。

換句話說，它告訴 uvicorn，我們的 API 定義在 main.py，並且 app 是 FastAPI 的實例。

* 4 . 測試 API

打開瀏覽器，訪問 http://localhost:8000/，應該會顯示 { "message": "Hello, World!" }。

訪問 http://localhost:8000/items/42?q=example，應該會顯示類似 { "item_id": 42, "q": "example" }。

使用 POST 請求到 http://localhost:8000/items/，傳送一個 JSON 格式的請求體：

```
{
    "name": "Apple",
    "description": "A red fruit",
    "price": 1.2,
    "tax": 0.1
}
```

返回的結果將是：

```
{
    "name": "Apple",
    "price": 1.2
}
```