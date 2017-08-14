## tornado 和 django 的路由不同之处
在web框架中，路由表中的任意一项是一个元组,每个元组包含pattern(模式)和handler(处理器)。当httpserver接收到一个http请求，server从接收到的请求中解析出url path(http协议start line中)，然后顺序遍历>
 
由于有了url路由机制，web应用开发者不必和复杂的http server层代码打交道，只需要写好web应用层的逻辑(handler)即可。
 
 
路由系统其实就是 url和handler 的对应关系
 
 * django 中 url 对应 函数，
 * Tornado中 url 对应 类。