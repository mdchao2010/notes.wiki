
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