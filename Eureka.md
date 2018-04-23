
SpringCloud体系里的，服务实体向eureka注册时，注册名默认是“IP名:应用名:应用端口名”，即${spring.cloud.client.ipAddress}:${spring.application.name}:${spring.application.instance_id:${server.port}}。在eureka界面下显示如图：
eureka界面显示了版本号，那么我们就能先行定位问题的来源是不是版本的问题。  
说了那么多，那么怎么给eureka界面上实例的显示名字加上版本号呢，或者说自定义格式。有如下步骤：  
（1）要配置的属性为eureka.instance.instance-id。或者eureka.instance.instanceId也可以。好像目前SpringCloud对属性的中划线和驼峰型写法区分并不是很严。  
（2）eureka.instance.instance-id必须写在application.properties或application.yml中。不能写在bootstrap.properties和bootstrap.yml中。可以去了解下springboot加载默认配置文件的顺序，bootstrap是在application之前的。写在bootstrap里的话，自定义的instance-id并不会在eureka界面生效，原理没研究过。  
（3）取值如下，这里以写在application.properties为例：  
***
eureka.instance.instance-id=${spring.cloud.client.ipAddress}:${spring.application.name}:${server.port}:@project.version@

***
这里注意project.version是引用maven里面的属性，因为springboot的parent包将maven中默认的${*}修改成了@*@，所以引用maven属性要用@@，而其他的比如server.port本来就是springboot的属性，直接${}。  
### 如何解决Eureka注册服务慢的问题  
```
#可以使用这个配置项，指定多少秒的刷新频率，eureka默认的服务与注册中心的心跳频率是30s
#作为实例还涉及到与注册中心的周期性心跳，默认持续时间为30秒（通过serviceUrl）。在实例、服务器、客户端都在本地缓存中具有相同的元数据之前，服务不可用于客户端发现（所以可能需要3次心跳）。你可以使用eureka.instance.leaseRenewalIntervalInSeconds 配置，这将加快客户端连接到其他服务的过程。在生产中，最好坚持使用默认值，因为在服务器内部有一些计算，他们对续约做出假设。
eureka.instance.leaseRenewalIntervalInSeconds
```
### 如何解决Eureka Server不踢出已关停的节点的问题
在开发过程中，我们常常希望Eureka Server能够迅速有效地踢出已关停的节点，但是新手由于Eureka自我保护模式，以及心跳周期长的原因，常常会遇到Eureka Server不踢出已关停的节点的问题。解决方法如下：  
(1) Eureka Server端：配置关闭自我保护，并按需配置Eureka Server清理无效节点的时间间隔。  
```
eureka.server.enable-self-preservation          # 设为false，关闭自我保护
eureka.server.eviction-interval-timer-in-ms     # 清理间隔（单位毫秒，默认是60*1000）
```

(2) Eureka Client端：配置开启健康检查，并按需配置续约更新时间和到期时间。

```
eureka.client.healthcheck.enabled           # 开启健康检查（需要spring-boot-starter-actuator依赖）
eureka.instance.lease-renewal-interval-in-seconds       # 续约更新时间间隔（默认30秒）
eureka.instance.lease-expiration-duration-in-seconds    # 续约到期时间（默认90秒）
```

示例：
服务器端配置：
```
eureka:
  server:
    enable-self-preservation: false
    eviction-interval-timer-in-ms: 4000
```

客户端配置：
```
eureka:
  client:
    healthcheck:
      enabled: true
  instance:
    lease-expiration-duration-in-seconds: 30 
    lease-renewal-interval-in-seconds: 10`
```
注意：
更改Eureka更新频率将打破服务器的自我保护功能，生产环境下不建议自定义这些配置。
详见：https://github.com/spring-cloud/spring-cloud-netflix/issues/373

spring-cloud-eureka Demo
[Demo1](https://yujunhao8831.github.io/2017/05/27/Spring-Cloud-Eureka-%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/)
[Demo2](https://my.oschina.net/u/1024107/blog/868308)
[properties](https://www.jianshu.com/p/2c1bdd80fe6c)

### server:
```
eureka:
  instance:
     hostname: ${spring.cloud.client.ipAddress}
     instance-id: ${spring.cloud.client.ipAddress}:${server.port}
     lease-renewal-interval-inSeconds: 10
     lease-expiration-duration-in-seconds: 30
     prefer-ip-address: true
  client:
    registerWithEureka: true
    fetchRegistry: true
    healthcheck:
      enabled: true
    initialInstanceInfoReplicationIntervalSeconds: 15
    serviceUrl:
      defaultZone: http://peer1:9001/eureka/,http://peer2:9001/eureka/
  server:
    enable-self-preservation: false
    eviction-interval-timer-in-ms: 5000
#    response-cache-update-interval-ms: 500
    use-read-only-response-cache: false
    response-cache-auto-expiration-in-seconds: 30
    renewalPercentThreshold: 0.49
```
### client
```
server:
  context-path: /
eureka:
  instance:
    hostname: ${spring.cloud.client.ipAddress}
    instance-id: ${spring.application.name}:${spring.cloud.client.ipAddress}:${server.port}
    statusPageUrlPath: ${server.context-path}/info
    healthCheckUrlPath: ${server.context-path}/health
    lease-renewal-interval-inSeconds: 10
    lease-expiration-duration-in-seconds: 30
    prefer-ip-address: true
    metadata-map:
      management.context-path: ${server.context-path}
  client:
    initialInstanceInfoReplicationIntervalSeconds: 15
    healthcheck:
      enabled: true
    serviceUrl:
      defaultZone: http://peer1:9001/eureka/,http://peer2:9001/eureka/

management:
  health:
    rabbit:
      enabled: false
    redis:
      enabled: false
```
### Zuul
```
eureka:
  instance:
    hostname: ${spring.cloud.client.ipAddress}
    instance-id: ${spring.application.name}:${spring.cloud.client.ipAddress}:${server.port}
    lease-renewal-interval-inSeconds: 10
    lease-expiration-duration-in-seconds: 30
    prefer-ip-address: true
  client:
    initialInstanceInfoReplicationIntervalSeconds: 15
    healthcheck:
      enabled: true
    serviceUrl:
      defaultZone: http://peer1:9001/eureka/,http://peer2:9001/eureka/
    registry-fetch-interval-seconds: 5
zuul:
  host:
    max-total-connections: 5000
    max-per-route-connections: 5
  ribbon-isolation-strategy: THREAD
  thread-pool:
    use-separate-thread-pools: true
    thread-pool-key-prefix: zuulgw
  retryable: true
  ribbon:
    eager-load:
      enable: true
hystrix:
  threadpool:
    default:
      coreSize: 20
      maximumSize: 1000
      allowMaximumSizeToDivergeFromCoreSize: true
  command:
    default:
      execution:
        timeout:
        isolation:
          strategy: THREAD
          thread:
            timeoutInMilliseconds: 1200000

#feign:
##  client:
##    config:
##      default:
##        connectTimeout: 5000
##        readTimeout: 5000
##        loggerLevel: BASIC
#  hystrix:
#   enabled: true

ribbon:
  ServerListRefreshInterval: 2000
  retryableStatusCodes: 404,502
  MaxAutoRetries: 1
  MaxAutoRetriesNextServer: 3
  EnablePrimeConnections: true
  ReadTimeout: 300000
  ConnectTimeout: 300000
  eureka:
    enable: true