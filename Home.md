spring cloud alibaba的推出并开源，自己心里还是很高兴的，搭建微服务架构又多了一个选择，毕竟是阿里的微服务生态，还是值得研究的，所以自己基于现有的spring cloud alibaba搭建一个微服务脚手架，并持续关注最新更新，有错误的地方还请踊跃提出，共同讨论，共同进步。
  
**一.基于Spring Cloud Alibaba Nacos做配置系统**
  1.  首选需要下载并启动nacos服务,此处参考官网即可。 参考链接[nacos官网](https://nacos.io/zh-cn/docs/quick-start.html)
  1.  nacos 配置可以基于mysql做持久化， 需要执行nacos server conf文件下面的nacos-mysql创建数据库和表结构，并在application.properties下面增加如下配置：
            spring.datasource.platform=mysql
            db.num=1
            db.url.0=jdbc:mysql://192.168.216.201:3306/nacos? 
            characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true
            db.user=nacos
            db.password=nacos
1. nacos配置demo测试可以参考nacos模块。

**二.基于Spring Cloud Alibaba Nacos做注册发现，Spring Cloud Alibaba Sentinel做降级熔断策略**
 1.  system、system1、system2模块模拟集群提供者。
1.   user模块模拟消费者调用者，客户端采用feign+ribbon调用和负责均衡，sentinel做熔断降级，同时sentinel的基于nacos配置。


  
  
  
