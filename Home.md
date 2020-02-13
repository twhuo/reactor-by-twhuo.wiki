Welcome to the reactor-by-twhuo wiki!

简单看看 WebFlux 是如何分发请求的
使用过 Spring MVC 的小伙伴们，应该到知道 Spring MVC 的前端控制器是 DispatcherServlet, 而 WebFlux 是 DispatcherHandler，它实现了 WebHandler 接口：

![WebFlux WebHandler接口](https://exception-image-bucket.oss-cn-hangzhou.aliyuncs.com/155541700035115)

来看看DispatcherHandler类中处理请求的 handle 方法：

![WebFlux handle 源码分析](https://exception-image-bucket.oss-cn-hangzhou.aliyuncs.com/155541732828610)

①：ServerWebExchange 对象中放置每一次 HTTP 请求响应信息，包括参数等；
②：判断整个接口映射 mappings 集合是否为空，空则创建一个 Not Found 的错误；
③：根据具体的请求地址获取对应的 handlerMapping;
④：调用具体业务方法，也就是我们定义的接口方法；
⑤：处理返回的结果；

reactor源码分析

类图 与 时序图：
![reactor类图与时序图](https://img-blog.csdnimg.cn/2019013119594279.jpg?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L2ZneWlidXBp,size_16,color_FFFFFF,t_70)