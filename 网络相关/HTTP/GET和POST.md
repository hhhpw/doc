


![POST](../../images/post.jpeg)
### GET 和 POST 请求区别


**对于 GET 方式的请求，浏览器会把 http header 和 data 一并发送出去，服务器响应 200（返回数据）；
而对于 POST，浏览器先发送 header，服务器响应 100 continue，浏览器再发送 data，服务器响应 200 ok（返回数据）**
**GET 产生一个 TCP 数据包；POST 产生两个 TCP 数据包**

post请求默认是不可以去设置缓存，但可以手动去设置如exprise、cache-control

### 相同点
1. 两者都是基于Http，明文传输


### 不同点
1. get能被书签收藏、post不能
2. get能触发浏览器缓存
3. get参数保留在浏览器中
4. get url参数有限制 2048
5. get 使用ASCII字符，post可以使用二进制
6. get 参数在URL上可见，post不显示在url上
7. get产生一个TCP数据包，post产生两个