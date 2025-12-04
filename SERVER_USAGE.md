# 服务器启动说明

我已经修改了服务器启动代码，现在您可以通过命令行参数来选择服务器地址和端口了。

## 使用方法

```bash
# 默认方式（与之前相同）
python app.py

# 指定服务器地址
python app.py --host 127.0.0.1

# 指定服务器端口
python app.py --port 8080

# 同时指定地址和端口
python app.py --host 192.168.1.100 --port 8000
```

## 参数说明

- `--host`: 服务器主机地址（默认：0.0.0.0）
- `--port`: 服务器端口（默认：5000）

## 示例

### 仅允许本地访问
```bash
python app.py --host 127.0.0.1
```

### 允许局域网访问
```bash
python app.py --host 192.168.1.100
```

### 使用自定义端口
```bash
python app.py --port 8080
```

### 完整配置示例
```bash
python app.py --host 192.168.1.100 --port 8080
```

现在您可以根据需要灵活选择服务器地址了！