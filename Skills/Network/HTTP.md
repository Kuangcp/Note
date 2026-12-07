---
title: HTTP
date: 2019-03-17 14:23:29
tags: 
    - 网络
categories: 
    - 计算机基础
---

💠

- 1. [HTTP](#http)
    - 1.1. [URI URL](#uri-url)
    - 1.2. [请求方法](#请求方法)
        - 1.2.1. [CONNECT](#connect)
        - 1.2.2. [GET](#get)
        - 1.2.3. [POST](#post)
    - 1.3. [请求Header](#请求header)
        - 1.3.1. [请求 Content-Type](#请求-content-type)
            - 1.3.1.1. [Form](#form)
    - 1.4. [Response响应](#response响应)
        - 1.4.1. [HTTP的响应状态码](#http的响应状态码)
        - 1.4.2. [Header](#header)
    - 1.5. [HTTP 缓存](#http-缓存)
    - 1.6. [Session 和 Cookie](#session-和-cookie)
        - 1.6.1. [Cookie](#cookie)
        - 1.6.2. [Session](#session)
    - 1.7. [Auth](#auth)
        - 1.7.1. [Basic-Auth](#basic-auth)
- 2. [HTTP各个实现版本](#http各个实现版本)
    - 2.1. [HTTP/0.9](#http09)
    - 2.2. [HTTP/1.0](#http10)
    - 2.3. [HTTP/1.1](#http11)
    - 2.4. [HTTP/2](#http2)
        - 2.4.1. [Cleartext Handshake](#cleartext-handshake)
    - 2.5. [HTTP/3](#http3)
        - 2.5.1. [WebTransport](#webtransport)
- 3. [HTTPS](#https)
    - 3.1. [HTTPS 证书认证流程](#https-证书认证流程)
    - 3.2. [SSL 握手](#ssl-握手)
    - 3.3. [HSTS](#hsts)
- 4. [SSE](#sse)
- 5. [Tips](#tips)
    - 5.1. [CORS 跨域](#cors-跨域)

💠 2026-12-08 00:34:15
****************************************
# HTTP
> HyperText Transfer Protocol (超文本传输协议) 他是一种用于分布式、协作式和超媒体信息系统的应用层协议

- [MDN HTTP教程](https://developer.mozilla.org/zh-CN/docs/Web/HTTP)

> [参考: HTTP详解](https://mp.weixin.qq.com/s?__biz=MzI3NzE0NjcwMg==&mid=2650123318&idx=1&sn=a0b20cfeda4bf0445de8c981533aca1b&chksm=f36bb117c41c3801a951407743aa9e850aa2d5e834fb87ecdc472c871b74d60254fe7d03cd4d&mpshare=1&scene=1&srcid=&pass_ticket=C2ojewcjO3f%2B94ARPux0b29jNh%2BTyGIKOzdhalFniunqbWndDpBOllbB79D9AqM0#rd)

- 其实HTTP协议主要就是用来进行客户端和服务器之间进行通信的标准协议。
- HTTP主要规定了客户端如何与服务器建立链接、客户端如何从服务器请求数据、服务器如何响应请求，以及最后连接如何关闭

## URI URL
> [维基百科](https://en.wikipedia.org/wiki/URL) | [百度百科](https://baike.baidu.com/item/URL)

- 统一资源定位符 特别注意URL的组成和编解码  [url中的特殊字符问题](http://www.cnblogs.com/xmphoenix/archive/2011/04/20/2022945.html)
    - 不能在URL的关键位置出现%号，作为参数的值是允许的。
> [What is the maximum length of a URL in different browsers?](https://stackoverflow.com/questions/417142/what-is-the-maximum-length-of-a-url-in-different-browsers) 不同浏览器实现不一样

## 请求方法
- HTTP/1.1协议中共定义了八种方法（有时也叫“动作”）来表明Request-URI指定的资源的不同操作方式：
    - `OPTIONS` 返回服务器针对特定资源所支持的HTTP请求方法。也可以利用向Web服务器发送'*'的请求来测试服务器的功能性。　
    - `GET` 向特定的资源发出请求。注意：GET方法不应当被用于产生“副作用”的操作中，例如在web app.中。其中一个原因是GET可能会被网络蜘蛛等随意访问。　
    - `HEAD` 向服务器索要与GET请求相一致的响应，只不过响应体将不会被返回。这一方法可以**获取响应消息头中的元信息**而不传输内容。`curl -I` 
    - `POST` 向指定资源提交数据进行处理请求（例如提交表单或者上传文件）。数据被包含在请求体中。POST请求可能会导致新的资源的建立和/或已有资源的修改。　
    - `PUT` 向指定资源位置上传其最新内容。　
    - `DELETE` 请求服务器删除Request-URI所标识的资源。　
    - `TRACE` 回显服务器收到的请求，主要用于测试或诊断。　
    - `CONNECT` HTTP/1.1协议中预留给能够将连接改为管道方式的代理服务器。　
    
> 方法名称是区分大小写的。当某个请求所针对的资源不支持对应的请求方法的时候，服务器应当返回状态码405（Method Not Allowed）；当服务器不认识或者不支持对应的请求方法的时候，应当返回状态码501（Not Implemented）。

- [ ] Header中一些常用属性的含义和使用场景

HTTP请求实际是就是文本协议，报文样例：
```
POST /pageList HTTP/1.1\r\n
Host: www.jd.com\r\n
User-Agent: xx\r\n
Content-Length: 121\r\n
\r\n
{"pageSize":2}
```

### CONNECT
代理服务器代理 HTTPS请求时，客户端会先发起一个 `CONNECT host:443 HTTP/1.1` 请求尝试建立连接 [参考Doc: mitmproxy](https://docs.mitmproxy.org/stable/concepts-howmitmproxyworks/)

### GET
> [参考: GET 请求中 URL 的最大长度限制](https://blog.csdn.net/dream_weave/article/details/105143562)  

get 方式下的http请求会限制URL长度，会有多方面不同的限制 请求经过的三层后的短板效应：客户端 代理端 服务端
- 客户端 各大浏览器会有实现上的差异 从 2083 到20000 不等
- 代理端 Nginx Apache IIS
- 服务端 Java的SpringMVC 等

### POST

- 标准的HTTP使用规范是参数全部使用body来传递，但是为了实现授权等功能的通用性，某些大厂会折腾出特殊的接口格式
    - https://api.com/getUserInfo?token=xxx body传输JSON格式的userId等参数

************************
## 请求Header
业务扩展header通常使用x-作为前缀，例如 x-ratelimit-limit-tokens， x-request-id

### 请求 Content-Type
[MDN: Content-Type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Type)

#### Form
[form-data vs -urlencoded](https://gist.github.com/joyrexus/524c7e811e4abf9afe56)  
[application/x-www-form-urlencoded or multipart/form-data?](https://stackoverflow.com/questions/4007969/application-x-www-form-urlencoded-or-multipart-form-data)  

- `application/x-www-form-urlencoded` 常用于表单提交
- `multipart/form-data` 常用于文件上传

`文件上传` 
1. 创建文件 echo "sss" > b.docx
1. 上传文件
```sh
    # firefox 请求Body
    -----------------------------234019508041567584373971060997
    Content-Disposition: form-data; name="file"; filename="b.docx"
    Content-Type: application/wps-office.docx

    sss

    -----------------------------234019508041567584373971060997--

    # chrome 请求Body
    ------WebKitFormBoundarybgjKLu2gfBqPLex4
    Content-Disposition: form-data; name="file"; filename="b.docx"
    Content-Type: application/wps-office.docx


    ------WebKitFormBoundarybgjKLu2gfBqPLex4--
```
- 可以看出 Body 组成部分： 开始标记，文件元信息，结束标记
- Header中会声明边界标记 `Content-Type： multipart/form-data; boundary=-----------------------------234019508041567584373971060997`

************************

## Response响应
### HTTP的响应状态码
> [HTTP 状态码 完整列表](/FrontEnd/ResponseCode.md)

### Header 

> 注意：
- Header的Key和Value统一用`: `分隔，value部分没有格式约束，可以由应用层沟通协定，多值时有用,或;分隔的

> 常用Key
- Transfer-Encoding: chunked 
    - `异常` curl: (56) Illegal or missing hexadecimal sequence in chunked-encoding
    - [MDN: Transfer-Encoding](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Transfer-Encoding)
    - [wiki ](https://en.wikipedia.org/wiki/Chunked_transfer_encoding#Format)
- Range 请求指定的字节分段数据
    - [MDN: Range](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Range)
    - [Listing the contents of a remote ZIP archive, without downloading the entire file](https://rhardih.io/2021/04/listing-the-contents-of-a-remote-zip-archive-without-downloading-the-entire-file/) 无需获取完整压缩包就得到文件列表以及压缩包内部分文件下载
        - 通过传输部分字节解析zip包元信息再多次依据偏移量读取文件，从而获得文件列表和对应字节偏移值实现特定文件的下载
        - 大文件时会有效率的改善，小zip包以及文件数过多时都不适合。 并且要为每种压缩算法定制实现解析逻辑，而且可行的只有zip和7z
- Host
    - Nginx等应用，同一个80端口配置映射不同域名转发到不同的路径就依赖这个来识别的

************************

## HTTP 缓存

************************

## Session 和 Cookie
> 最简单的区别是session存储在服务端，cookie是存储在客户端

例如在Tomcat的实现：Session存储在Tomcat内存中，客户端与服务端建立会话后，生成Session并返回JSESSIONID给客户端
客户端将值存储在cookie中供请求使用（请求会默认携带同域名的cookie），使得无状态的HTTP请求状态化

### Cookie
- Cookie具有不可跨站性(但这是浏览器安全标准，主流浏览器都实现了，但也意味着可以开发恶意浏览器无视该规范)
    - [MDN SameSite](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Headers/Set-Cookie/SameSite)
    - [参考: Cookie 的 SameSite 属性](http://www.ruanyifeng.com/blog/2019/09/cookie-samesite.html)  

************************

> 禁用Cookie如何正常使用Session
首先明确场景，客户端禁用Cookie后，服务端无差别的在response的Header中携带Cookie信息，但是客户端会拒绝写入
1. URL 重写的方式，将SessionId编码进URL 
1. 是否可以使用LocalStorage 或者 SessionStorage 存储SessionId，因为本质上Cookie内的SessionId只是为了能对应于在服务器保存的Session实现有状态的HTTP

### Session
> 通常各种语言，Web服务器的实现逻辑都不一样

1. 例如在Tomcat中，Session的实现默认是存储在内存中(也可以存储在文件，数据库中)，具有过期时间 [Tomcat 中的 Session 和 Cookie ](https://www.cnblogs.com/chuonye/p/10846998.html)
    1. SessionInitializerFilter 过滤器中会调用 request的getSession方法
        - 设置为过滤器的原因 该类的JavaDoc 有说明，例如为了 Websocket
    1. 最终调用 org.apache.catalina.connector.Request#doGetSession 判断是否有Session没有就创建
        - 创建Session的同时会在 request 关联的 response中写入对应的Cookie

1. [参考: PHP中Session 的实现](https://www.runoob.com/w3cnote/php-session-login.html)  

************************

## Auth
### Basic-Auth
用户名:密码 base64编码后 设置到 Authorization 

例如 admin/admin 对应 `Authorization: Basic YWRtaW46YWRtaW4=`


************************

# HTTP各个实现版本
目前HTTP协议主要的版本有3个，分别是HTTP/1.0、HTTP/1.1和HTTP/2

## HTTP/0.9
> HTTP于1990年问世，那时候HTTP非常简单：只支持GET方法；没有首部；只能获取纯文本。

************************

## HTTP/1.0
> 1996年5月，HTTP/1.0 版本发布，为了提高系统的效率，HTTP/1.0规定浏览器与服务器只保持短暂的连接

- 浏览器的每次请求都需要与服务器建立一个TCP连接，服务器完成请求处理后立即断开TCP连接，服务器不跟踪每个客户也不记录过去的请求。  
- HTTP/1.0中浏览器与服务器只保持短暂的连接，连接无法复用。也就是说每个TCP连接只能发送一个请求。发送数据完毕，连接就关闭，如果还要请求其他资源，就必须再新建一个连接。  
- 我们知道TCP连接的建立需要三次握手，是很耗费时间的一个过程。所以，HTTP/1.0版本的性能比较差。
- 对于同一个tcp连接，所有的http1.0请求放入队列中，只有前一个请求的响应收到了，然后才能发送下一个请求。可见，http1.0的队首组塞发生在客户端。

************************

## HTTP/1.1
> HTTP/1.1于1999年诞生。相比较于HTTP/1.0来说，最主要的改进就是引入了持久连接(PersistentConnection)和请求的流水线（Pipelining）处理 

1. 还提供了与身份认证、状态管理和Cache缓存等机制相关的请求头和响应头。
1. 强制客户端提供 host 头域 
1. 加入了一个新的状态码100(Continue) : 为了节约带宽
    - 客户端事先发送一个只带头域的请求，如果服务器因为权限拒绝了请求，就回送响应码401（Unauthorized）；
    - 如果服务器接收此请求就回送响应码100，客户端就可以继续发送带实体的完整请求了。
    - 100 状态代码的使用，允许客户端在发request消息body之前先用request header试探一下server，看server要不要接收request body，再决定要不要发request body。
1. HTTP/1.1在1.0的基础上加入了一些cache的新特性，当缓存对象的Age超过Expire时变为stale对象，cache不需要直接抛弃stale对象，而是与源服务器进行重新激活（revalidation）

> 存在的问题:   
>1. 队首阻塞：TCP连接上只能发送一个请求，前面的请求未完成前，后续的请求都在排队等待  
>1. 多个TCP连接: 虽然HTTP/1.1管线化可以支持请求并发，但是浏览器很难实现，chrome、firefox等都禁用了管线化。所以1.1版本请求并发依赖于多个TCP连接，建立TCP连接成本很高，还会存在慢启动的问题。  
>1. 头部冗余，采用文本格式 HTTP/1.X版本是采用文本格式，首部未压缩，而且每一个请求都会带上cookie、user-agent等完全相同的首部。  
>1. 客户端需要主动请求

***

`持久连接` 即TCP连接默认不关闭，可以被多个请求复用。HTTP 1.1的持久连接，也需要增加新的请求头来帮助实现 例如
- Connection请求头的值为Keep-Alive时，客户端通知服务器返回本次请求结果后保持连接；
    - 使用 Keep-Avlive 方式时， 在传送数据时要么响应头指定 Content-Length，要么用 chunked 编码，这两种方法都可以判断一次请求的数据发送完成。
    - 在一次请求结束之后，TCP 链接才可被复用进行下一次请求，否则根本无法判断当前传送的数据属于哪次请求的
- Connection请求头的值为close时，客户端通知服务器返回本次请求结果后关闭连接。

***

请求的流水线（Pipelining）处理，在一个TCP连接上可以传送多个HTTP请求和响应，减少了建立和关闭连接的消耗和延迟。例如：
> 一个包含有许多图像的网页文件上的多个资源请求和应答可以在一个连接中传输  
> 但每个单独的网页文件的请求和应答仍然需要使用各自的连接。  

- 对于同一个 tcp 连接，http1.1 允许一次发送多个 http1.1 请求，也就是说，不必等前一个响应收到，就可以发送下一个请求.   
- 这样就解决了 http1.0 的客户端的队首阻塞。但是，http1.1 规定，服务器端的响应的发送要根据请求被接收的顺序排队.  
- 也就是说，先接收到的请求的响应也要先发送。这样造成的问题是，如果最先收到的请求的处理时间长的话，响应生成也慢，就会阻塞已经生成了的响应的发送。  
- 也会造成队首阻塞。队首阻塞是发生在服务端的

************************

## HTTP/2
> HTTP/2 是 HTTP 协议自 1999 年 HTTP 1.1 发布后的首个更新，主要基于 SPDY 协议(2012年google提出)  
> [wiki HTTP/2](https://en.wikipedia.org/wiki/HTTP/2)

> [参考: 面试官问：你了解HTTP2.0吗？](https://juejin.im/post/5c0ce870f265da61171c8c66)
> [参考: HTTP/2 幕后原理](https://www.ibm.com/developerworks/cn/web/wa-http2-under-the-hood/index.html)
> [参考: HTTP/2](http://www.hollischuang.com/archives/2066)
> [参考: HTTP/2 服务器推送（Server Push）教程](http://www.ruanyifeng.com/blog/2018/03/http2_server_push.html)  

- [http2 golang](https://http2.golang.org/)
- [golang gin http2](https://github.com/gin-gonic/examples/tree/master/http2)
- [h2o](https://h2o.examp1e.net/)

> 新概念
1. 流（Stream）：已建立的TCP连接上的双向字节流，可以承载一个或多个消息。 一个TCP连接上可以有任意数量的流。
1. 消息（Message）：一个完整的HTTP请求或响应，由一个或多个帧组成。特定消息的帧在同一个流上发送，这意味着一个HTTP请求或响应只能在一个流上发送。
1. 帧（Frame）：通信的基本单位。

> 新实现
1. 二进制格式（Binary Format） 
    - HTTP2性能提升的核心就在于二进制分帧层。HTTP2是二进制协议
    - 1.1响应是文本格式，而2.0把响应划分成了两个帧，HEADERS（首部）和DATA（消息负载） 是帧的类型

1. 多路复用（MultiPlexing）
    - HTTP2建立一个TCP连接，一个连接上面可以有任意多个流（stream），消息分割成一个或多个帧在流里面传输。帧传输过去以后，再进行重组，形成一个完整的请求或响应。这使得所有的请求或响应都无法阻塞。

1. header压缩 (HPACK算法实现)
    - 在1.X版本中，首部用文本格式传输，通常会给每个传输增加500-800字节的开销。现在打开一个网页上百个请求已是常态
    - 而每个请求带的一些首部字段都是相同的，例如cookie、user-agent等。HTTP2为此采用HPACK压缩格式来压缩首部。头部压缩需要在浏览器和服务器端之间：
        - 维护一份相同的静态字典([Static Table Definition](https://httpwg.org/specs/rfc7541.html#static.table.definition))，包含常见的头部名称，以及常见的头部名称和值的组合
        - 维护一份相同的动态字典，可以动态的添加内容
        - 通过静态Huffman编码对传输的首部字段进行编码

1. 服务端推送（server push）
    - 服务器端推送使得服务器可以预测客户端需要的资源，主动推送到客户端。
    - 例如：客户端请求index.html，服务器端能够额外推送script.js和style.css。
    - 实现原理就是客户端发出页面请求时，服务器端能够分析这个页面所依赖的其他资源，主动推送到客户端的缓存，当客户端收到原始网页的请求时，它需要的资源已经位于缓存。
    - [Github: http2-chat-example](https://github.com/ebakhtarov/http2-chat-example )

> HTTP 2.0 才是正常的 ISO 七层协议的实现，增加了第六层表示层  
> 如果一开始就接触 HTTP 2.0，也就不会有所谓的“粘包”问题了，因为TCP发送数据时，数据本身就是结构化数据，实现了自我的边界定位  
> HTTP2 在浏览器各大厂商的设计下，强制要求开启HTTPS，服务端的gRPC是没有这个强制的说法的。

Java: JDK9 才正式支持

### Cleartext Handshake
HTTP1.1 升级到 HTTP2

HTTP： 类似HTTP升级WS，通过 Upgrade header来实现切换协议
HTTPS：依赖TLS握手阶段 ALPN扩展

************************

## HTTP/3
> [wiki: HTTP/3](https://en.wikipedia.org/wiki/HTTP/3)

> [参考: HTTP3.0(QUIC的实现机制)](https://www.cnblogs.com/chenjinxinlove/p/10104854.html)  
> [参考: 一文看完 HTTP3 的演化历程](https://www.infoq.cn/article/IgME_4ebP3d46m3tHbaT)  
> [参考: HTTP3](https://http3-explained.haxx.se/zh/)  
> [HTTP/1 to HTTP/2 to HTTP/3](https://medium.com/@sandeep4.verma/http-1-to-http-2-to-http-3-647e73df67a8)  

HTTP/3 是一种基于 IETF QUIC（一种基于 UDP 的多路复用和安全传输）的新 HTTP 语法。

定义：QUIC 里的“多流”是什么
- 1 条 QUIC 连接（UDP 四元组）可并行开出 N 条双向流（Stream）
- 每条流有独立 ID、滑动窗口、收发状态；可同时存在可靠、半可靠、不可靠三种语义
- 流之间无 TCP 式队头阻塞：丢包只影响本流，其他流继续传输

“多流”=一条 QUIC 里并行跑多条独立管道；优势是无队头阻塞、低延迟、高并发，代价是实现复杂；凡是要“既快又稳还实时”的场景——网页、会议、游戏、远程控制——都值得开启多流

### WebTransport
基于 QUIC/HTTP3 的“多通道传输框架”——既能像 WebSocket 一样跑可靠有序流，也能像 UDP 一样发不可靠数据报，天然避免队头阻塞

| 维度          | WebSocket (TCP) | WebTransport (QUIC/UDP)                                                   |
| ----------- | --------------- | ------------------------------------------------------------------------- |
| **握手时延**    | 1× RTT（TCP+TLS） | 0× RTT（复用 HTTP/3 会话）                                                      |
| **队头阻塞**    | 有（TCP 流级别）      | **无**（QUIC 多路复用）                                                          |
| **传输语义**    | 仅**可靠有序**流      | **可靠流**+**不可靠数据报**+**多并发流**                                               |
| **并发能力**    | ~6–10 流         | **理论上百条流**                                                                |
| **弱网表现**    | 丢包重传，延迟飙升       | **前向纠错+更激进重传**，延迟低 40–50%                                                 |
| **API 复杂度** | 事件驱动，简单         | **流式+数据报双模式**，学习成本更高                                                      |
| **浏览器生态**   | 100 % 支持        | **Chrome/Edge≥97 完全支持**；Safari≥16.4 **部分支持**（无服务器推送流）；Firefox≥114 **实验性** |
| **服务器生态**   | 任意语言，成熟         | **.NET 10 / Node.js / Go 已有生产级实现**；其余语言需封装 QUIC                           |


************************

# HTTPS
> [SSL & TLS](/Algorithm/Cryptography.md#ssl-tls)

## HTTPS 证书认证流程
1. 服务器生成一对密钥，私钥自己留着，公钥交给数字证书认证机构（CA）
1. CA进行审核，并用CA自己的私钥对服务器提供的公钥进行签名生成数字证书
1. 在 HTTPS 建立连接时，客户端从服务器获取数字证书，用CA的公钥（根证书）对数字证书进行验证，比对一致，说明该数字证书确实是CA颁发的
    - 得此结论有一个前提就是：客户端的CA公钥确实是CA的公钥(反例：中间人攻击)，即该CA的公钥与CA对服务器提供的公钥进行签名的私钥确实是一对。
    - 而CA又作为权威机构保证该公钥的确是服务器端提供的，从而可以确认该证书中的公钥确实是合法服务器端提供的。

注：为保证第3步中提到的前提条件，CA的公钥必须要安全地转交给客户端（CA根证书必须先安装在客户端）  
因此，CA的公钥一般来说由浏览器开发商内置在浏览器的内部。于是，该前提条件在各种信任机制上，基本保证成立。

## SSL 握手
旧版本HTTPS都是使用SSL，但是现在基本都是使用TLS 的 1.2 1.3，口语惯例还是称为 SSL握手

> [httpstat](https://github.com/davecheney/httpstat)  可以看到先DNS，然后TCP，然后TLS

SNI（服务器名称指示）是 TLS 协议的一个扩展字段，位于 ClientHello 消息里。当你的浏览器（客户端）试图和服务器建立 HTTPS 连接时，TLS 握手的第一步就是客户端发送 ClientHello。因为此时加密通道尚未建立，这条消息本身是明文的，所以里面包含的 SNI（也就是你要访问的域名）也就完全暴露了。

> 为什么需要 SNI（为什么非发不可）？

一个公网 IP 上常常托管着很多个不同的网站。服务器在收到连接请求时，需要知道客户端到底想访问哪一个，才能返回对应的、正确的 TLS 证书。SNI 就是用来告诉服务器“我要访问的是 example.com”的，这样服务器才能在同一个 IP 上，为不同的域名提供不同的证书。  

> ECH（Encrypted Client Hello，用来解决这个问题

它的思路是把整个 ClientHello（包括里面的真实 SNI）用服务器的公钥加密起来，再在外面套一个只包含“无害”域名的外壳发出去。   

> 但是还没握手成功，客户端怎么会有服务端的公钥呢？  

ECH 依赖一个“带外公钥分发”机制。服务器的 ECH 公钥（以及相关配置，统称 ECHConfig）会提前发布在 DNS 里，具体是放在 HTTPS 或 SVCB 类型的 DNS 记录中，作为一个专门的 ech 参数
所以流程是这样的：
1. 你的浏览器要访问 example.com。
1. 在发起任何 TLS 连接之前，它先做一次 DNS 查询（这一步也得是加密的才可以，例如 DoH 或 DoT），问“example.com 的 HTTPS 记录里有什么”。
1. DNS 返回结果里就包含了服务器的 ECH 公钥。
1. 浏览器用这个公钥，把真实的 ClientHello（含真实 SNI）加密，然后才开始 TLS 握手。

> DoH 或者 DoT ，那么dns加密查询这一步又是怎么完成加密的握手呢，也是tls握手？ 这不就死锁了，不停嵌套下去  

关键在于：建立 DoH/DoT 连接时，客户端要连接的 DNS 服务器地址（通常是 IP 地址或已配置的域名），是预先写在系统或浏览器配置里的，不需要再通过 DNS 去查询。  
以 DoH 为例，你的浏览器或系统在设置里通常直接指定了一个 DoH 服务器的 URL，比如 https://dns.google/dns-query。这个 URL 里的主机名 dns.google 怎么变成 IP 呢？RFC 8484 明确指出了两种引导方式：
    1. 使用 IP 地址形式的 URI：直接配置 https://8.8.8.8/dns-query 这样的地址，完全绕开域名解析。
    1. 通过传统 DNS 或其他 DoH 服务器先解析一次：系统可以用之前正常的明文 DNS，或者已经建立好的另一个 DoH 连接，去查询 dns.google 的 IP。这只是一次性的引导查询，不是每次解析都嵌套。
一旦这个初始的 IP 拿到了，后续的 TLS 握手、建立 HTTPS 连接、以及通过这个连接发送 DNS 查询，就都顺畅了。整个过程是：先用传统方式（或已知 IP）找到加密 DNS 服务器的门，然后敲开门，之后所有 DNS 问题都在门内解决了。

最终链路： 引导（查 dns.google IP）→ 建立 DoH 连接 → 通过 DoH 查询 example.com 的 HTTPS 记录（拿到 ECH 公钥）→ 用公钥加密真实的 ClientHello（含真实 SNI）→ 发起 TLS 连接。

## HSTS
> HTTP `Strict Transport Security` 强制让客户端使用HTTPS进行通信 

通常能在请求的 Response 的 Header 中看到 `Strict-Transport-Security: max-age=`	

> [MDN HSTS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)

************************

# SSE
> 本质是使用HTTP流式长连接(和下载文件类似). 并制定了一些简单的数据交互格式
> [Server-sent events - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)  

> [Server-Sent Events 教程 - 阮一峰的网络日志](https://www.ruanyifeng.com/blog/2017/05/server-sent_events.html)  
- [Server-Sent Events（服务器推送） 教程](https://blog.p2hp.com/archives/7660)
- [sse demo](https://github.com/jokerwangJL/ssedemo)

> [Blog/articles/浏览器/浏览器通信/五、Server Sent Events.md at master · yuyuyuzhang/Blog](https://github.com/yuyuyuzhang/Blog/blob/master/articles/%E6%B5%8F%E8%A7%88%E5%99%A8/%E6%B5%8F%E8%A7%88%E5%99%A8%E9%80%9A%E4%BF%A1/%E4%BA%94%E3%80%81Server%20Sent%20Events.md)  

SSE的客户端自动重连机制 实现原理 为建立新sse连接时，前端发送事件携带前一次sse的id 服务端需要缓存id实现状态的继续，但是无法准确得知前端收到事件的断点处的游标，还需自定义事件增加一个游标参数

坑点：
- SSE 规范允许一个事件跨多行。相当于客户端自己要处理类似tcp的粘包逻辑 但是要好一些，有明确的分隔符 \n 或 \r\n

************************
# Tips
## CORS 跨域
> [浏览器的同源策略](https://developer.mozilla.org/zh-CN/docs/Web/Security/Same-origin_policy)`重点在于这个是浏览器的实现规范，众多浏览器厂商约定实现，如果是自定义的HTTP客户端，可以不按此规范实现也就不用考虑这个限制`

> [mozilla CORS](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS)
> [阮一峰 跨域资源共享 CORS 详解](http://www.ruanyifeng.com/blog/2016/04/cors.html)
> [CORS详解.md](https://github.com/hstarorg/HstarDoc/blob/master/%E5%89%8D%E7%AB%AF%E7%9B%B8%E5%85%B3/CORS%E8%AF%A6%E8%A7%A3.md)

浏览器的安全策略：当使用 JS（如 fetch/XMLHttpRequest）异步请求跨域资源时，浏览器为了安全，会先检查响应头。 如果是img iframe直接加载 图片或者pdf没有这个跨域检查。

如果用到云厂商的对象存储和CDN，就需要考虑两层了，对象存储自身需要放开 Origin，Method，Allow Header， 然后CDN需要开启Vary Origin。  
因为CDN是缓存，如果有一次直接命令行或者浏览器直接打开地址触发下载，这个时候请求的Header不会带 Origin，响应也不会带上 Access-Control-Allow-Origin ，但是内容被缓存在了CDN上，等到业务网站要渲染那这个地址，就会出现跨域报错了，得强制刷新这个地址的cdn缓存或者开启Vary Origin。

