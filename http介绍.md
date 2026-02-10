HTTP 是一种网络通信协议，用于客户端和服务器之间传输数据。

它采用请求 - 响应模型：客户端发起请求，服务器返回响应。如下图所示：

![HTTP 通信模型](client-server_http_communication.png)

## 工作流程
- 建立连接：客户端与服务器建立网络连接。
- 发送请求：客户端向服务器发送请求信息。
- 处理响应：服务器处理请求并返回数据。
- 关闭连接：数据传输完成后关闭连接。
## 消息结构
### 请求消息
客户端发送一个HTTP请求到服务器，结构如下图所示：
![HTTP 请求消息](http_request_message_structure.png)
#### 1. 请求行（Request Line）
是HTTP请求的第一行，格式为：`方法 请求URI HTTP版本`。
- **方法**：指定要执行的操作
- **请求URI**：统一资源标识符，标识要请求的资源路径。
- **HTTP版本**：如 HTTP/1.1（常用）、HTTP/2。

#### 2. 请求头（Request Headers）
请求头是键值对形式的附加信息，用于告知服务器客户端的环境、请求数据的格式等。
#### 3. 空行
请求头和请求体之间必须有一个**空行**（仅包含回车和换行符），用于标识请求头的结束，即使没有请求体，这个空行也不能省略。
#### 4. 请求体（可选）
请求体是可选的数据包，仅在 POST、PUT 等请求方法中使用，用于向服务器提交数据（如表单信息、JSON数据等）。
### 响应消息
HTTP 响应由**状态行**、**响应头**、**空行**、**响应体（可选）** 组成。如下图所示：
![HTTP 响应消息](http_response_message_sturcture.png)
#### 1. 状态行（Status Line）
- **HTTP 版本**：与请求中的版本一致
- **状态码**：三位数，表示请求结果（200 成功、404 未找到等）
- **状态信息**：状态码的文字描述
#### 2. 响应头（Response Headers）
存放服务器相关信息、数据描述等键值对。  
#### 3. 空行
响应头与响应体之间的分隔行，表示响应头结束。
#### 4. 响应体（可选）
服务器返回给客户端的实际数据，如网页 HTML、图片、JSON 等。


### 示例
```http
# 客户端请求
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:91.0) Gecko/20100101 Firefox/91.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Encoding: gzip, deflate
Connection: keep-alive

# 服务器响应
HTTP/1.1 200 OK
Date: Wed, 18 Apr 2024 12:00:00 GMT
Server: Apache/2.4.1 (Unix)
Last-Modified: Wed, 18 Apr 2024 11:00:00 GMT
Content-Length: 12345
Content-Type: text/html; charset=UTF-8

<!DOCTYPE html>
<html>
<head>
    <title>Example Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
</body>
</html>
```
