

## 一、基础信息类
| 响应头信息（英文） | 响应头信息（中文） | 描述 |
|-------------------|-------------------|------|
| Date              | 时间戳             | 响应生成的日期和时间，例如：`Wed, 18 Apr 2024 12:00:00 GMT`。 |
| Server            | 服务器软件信息            | 服务器软件的名称和版本，例如：`Apache/2.4.1 (Unix)`。 |
| Connection        | 连接状态              | 管理连接的选项，如`keep-alive`或`close`，`keep-alive`表示连接不会在传输后关闭。 |

## 二、内容描述类
| 响应头信息（英文） | 响应头信息（中文） | 描述 |
|-------------------|-------------------|------|
| Content-Type      | 内容类型          | 响应体的媒体类型（MIME类型），如`text/html; charset=UTF-8`、`application/json`等。 |
| Content-Length    | 内容长度          | 响应体的大小，单位是字节，例如：3145。 |
| Content-Encoding  | 内容编码          | 响应体的压缩编码，如`gzip`、`deflate`等。 |
| Content-Language  | 内容语言          | 响应体的语言，例如：`zh-CN`。 |
| Content-Location  | 内容位置          | 响应体的 URI，例如：`/index.html`。 |
| Content-Range     | 内容范围          | 响应体的字节范围，用于分块传输，例如：`bytes 0-999/8000`。 |

## 三、缓存控制类
| 响应头信息（英文） | 响应头信息（中文） | 描述 |
|-------------------|-------------------|------|
| Cache-Control     | 缓存控制          | 控制响应的缓存行为，如`no-cache`表示必须重新请求。 |
| Last-Modified     | 最后修改时间      | 资源最后被修改的日期和时间，例如：`Wed, 18 Apr 2024 11:00:00 GMT`。 |
| ETag              | 实体标签          | 资源的特定版本的标识符，例如：`"33a64df551425fcc5e6"`。 |
| Expires           | 过期时间          | 响应体的过期日期和时间，例如：`Thu, 18 Apr 2024 12:00:00 GMT`。 |
| Age               | 经过时间          | 响应生成后经过的秒数，从原始服务器生成或到代理服务器，例如：24。 |
| Vary              | 变化              | 告诉下游代理如何使用响应头信息来确定响应是否可以从缓存中获取，例如：`Accept`。 |
| Pragma            | 实现特定的指令    | 包含实现特定的指令，如`no-cache`。 |

## 四、重定向与资源定位类
| 响应头信息（英文） | 响应头信息（中文） | 描述 |
|-------------------|-------------------|------|
| Location          | 位置              | 用于重定向的 URI，例如：`/newresource`。 |
| Accept-Ranges     | 接受范围          | 指定可接受的请求范围类型，例如：`bytes`。 |

## 五、安全与认证类
| 响应头信息（英文） | 响应头信息（中文） | 描述 |
|-------------------|-------------------|------|
| Set-Cookie        | 设置 Cookie       | 设置客户端的 cookie，例如：`sessionId=abc123; Path=/; Secure`。 |
| WWW-Authenticate  | 认证信息          | 认证信息，通常用于 HTTP 认证，例如：`Basic realm="Access to the site"`。 |
| Strict-Transport-Security | 严格传输安全 | 指示浏览器仅通过 HTTPS 与服务器通信，例如：`max-age=31536000; includeSubDomains`。 |
| X-Frame-Options   | 框架选项          | 控制页面是否允许在框架中显示，防止点击劫持攻击，例如：`SAMEORIGIN`。 |
| X-Content-Type-Options | 内容类型选项 | 指示浏览器不要尝试猜测资源的 MIME 类型，例如：`nosniff`。 |
| X-XSS-Protection  | XSS保护           | 控制浏览器的 XSS 过滤和阻断，例如：`1; mode=block`。 |
| Public-Key-Pins   | 公钥固定          | HTTP 头信息，用于 HTTP 公钥固定（HPKP），一种安全机制，用于防止中间人攻击。 |

## 六、资源能力类
| 响应头信息（英文） | 响应头信息（中文） | 描述 |
|-------------------|-------------------|------|
| Allow             | 允许方法          | 列出资源允许的 HTTP 方法，例如：`GET, POST, HEAD`等。 |
