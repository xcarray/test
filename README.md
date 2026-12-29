# FastAPI 空工程

在项目根目录使用 Python 3.12 创建虚拟环境并启动开发服务器。

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8100
```

打开 http://127.0.0.1:8100/docs 查看 Swagger UI。工程尚未定义业务路由，访问根路径 `/` 会返回 404。
