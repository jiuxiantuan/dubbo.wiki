## Dubbo monitor ignore support
为`<dubbo:monitor/>`标签添加ignore支持，以便在某些没有必要部署dubbo monitor的环境中关闭监控功能
#### 升级dubbo
```
<dependency>
  <groupId>com.alibaba</groupId>
  <artifactId>dubbo-jx</artifactId>
  <version>1.1.0-RELEASE</version>
</dependency>
```

#### 添加ingore属性
```
<dubbo:monitor protocol="registry" ignore="true" />
```
##### 迁移至config toolkit，方便不同环境隔离配置
配置中心dubbo组添加配置
```
dubbo.monitor.ignore=true
```

config toolkit参考: [https://github.com/dangdangdotcom/config-toolkit]

##### 重新修改dubbo monitor标签
```
<dubbo:monitor protocol="registry" ignore="#{dubboProps['dubbo.monitor.ignore']}" />
```