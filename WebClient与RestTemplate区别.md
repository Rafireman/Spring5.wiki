参考这篇文章：[WebClientVSRestTemplate](https://www.baeldung.com/spring-webclient-resttemplate)

## 阻塞VS非阻塞


&emsp;
大部分系统都有用HTTP访问其他系统的需求，尤其是在如今的云时代，以目前我在做的产品为例，每个微服务都包含对第三方接口的调用，而AI和抓图模块的Http调用量是系统的性能瓶颈。
&emsp;

&emsp;
平时对这些地方做优化，都是用线程池，来一个请求就往线程池里丢，线程池可以异步执行，保证了Web请求的执行效率，配上最大线程和阻塞队列，可以限制系统请求量，保证不会被后续请求压垮。但是实际压测，也带来了问题：性能堪忧。
&emsp;

&emsp;
这个很好理解，假设：在长IO阻塞请求里，一个线程从接收到请求到执行完毕退出耗时5S，有效CPU执行时间可能只有0.5S，其他时间都在等待IO返回，这时，线程本身是被挂起的，空占了内存资源，还会消耗CPU轮询时间，在大并发下，除了提高线程池线程数，没有更好的办法，而线程数本身也是瓶颈。
&emsp;

&emsp;
而RestTemplate作为我们传统的HTTP请求方案，阻塞式的调用已经不太适应现在的业务场景了，WebClient非阻塞式调用，应运而生。

### RestTemplate 阻塞式客户端
&emsp;
很长时间内，Spring提供RestTemplate作为Web客户端，在底层，它使用基于thread-per-request模型的Java Servlet API。
&emsp;
这意味着线程在接收到响应报文之前会一直阻塞。阻塞式代码会导致每个线程消耗更多的内存和CPU时间片，在长IO下（例如抓取IOT设备的图片或者其他信息，设备可能网络不好，或者不在线，或者调用链路很长，都会消耗大量IO等待时间），这种请求会迅速堆积，因此应用会创建大量线程，消耗掉线程池或者占用掉所有内存，单个请求消耗时间也会因为CPU频繁切换线程上下文而迅速增加。

### WebClient 非阻塞客户端
&emsp;
另一方面，WebClient提供了一个Spring提供的异步，非阻塞解决方案。
接下来的内容有点难理解：
当RestTemplate使用调用线程来应对每一个HTTP请求时，WebClient会创建类似【任务】的对象来封装每个事件，在底层，Reactive framework会把【任务】用队列装起来，直到有响应报文返回时才会执行他们。
Reactive framework使用一个事件驱动的架构，它提供了通过响应流API组合异步逻辑的方法。相对于同步阻塞式方案，响应式的方式能够使用更少的线程和系统资源来执行更多的逻辑。
总结一下：和CPU分时复用线程一样，WebClient使用线程分时复用IO请求，未返回结果的Http请求就挂在队列里等着，直到相应报文返回，触发回调事件，线程再去处理。这就是WebClient能使用少量线程的原因。

## 对比
为了演示两者的区别，这里会提供大量并发客户端请求，看一看阻塞方案的性能是如何随着并发量增加而下降的，而非阻塞方案是如何保证稳定的性能的。

首先，导入Spring boot的WebFlux依赖：

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webflux</artifactId>
    </dependency>




