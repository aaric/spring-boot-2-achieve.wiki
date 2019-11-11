![Pipeline Overview](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-overview.png "Overview")

## 概述
> 一个好的框架如同法律一样，为开发者提供快速集成和安全考量方面的支持情况下，还应该约束开发者的编码行为，培养开发者的良好习惯，支持开发流程有一个更好的良性循环。


## YML
```yml
# ===================================================================
# INCARCLOUD SPRING BOOT PROPERTIES
#
# This sample file is provided as a guideline. Do NOT copy it in its
# entirety to your own application.               ^^^
# ===================================================================

# Incarcloud settings
incarcloud:
  document: # API文档配置
    author: # 著作者信息
      name: 英卡科技
      website-url: www.incarcloud.com
      email: incar@incarcloud.com
    api: # 项目信息
      title: 英卡项目在线API文档
      description: 本文档包含该项目全部业务接口，注意保密。
      service-url: http://localhost:9090/doc.html
      version:1.0-milestone
  auth: # JWT配置，推荐APP项目使用该鉴权模式
    jwt:
      secret-key: secret
      token-header-cid: x-access-cid
      token-header-name: x-access-token
      token-lease-seconds: 7*24*60*60 # one week
  file: # FTP OR FastDFS
    ftp: # FTP配置
      port: 127.0.0.1
      hostname: 21
      account: anonymous
      secret: anonymous
      connectTimeout: 60000
      dataTimeout: 60000
  email: # Email配置
    host: smtp.incarcloud.com
    port: 25
    account: account@incarcloud.com
    secret: secret
  sms: # Aliyun OR Huawei, Others...
    dysms: # Dysms配置
      endpoint: cn-hangzhou
      regionId: cn-hangzhou
      connectTimeout: 10000
      readTimeout: 10000
      signName: 英卡科技
      accessKeyId: yourid
      accessKeySecret: yoursecret
  push: # 极光推送 OR 个推服务
    jpush: # JPush配置
      appKey: yourkey
      masterSecret: yoursecret
      apnsProduction: false
  map: # 高德地图 OR 百度地图 OR 腾讯地图, Others...
    amap: # 高德地图配置
      restapi: # REST API
        hostname: restapi.amap.com
        key: yourkey
      apilocate: # Locate API
        hostname: apilocate.amap.com
        key: yourkey
  pay: # 第三方支付
    alibaba: # 支付宝
      appId: yourappid
      appPrivateKey: yourappprivatekey
      alipayGatewayUrl: youralipaygatewayurl
      alipayPublicKey: youralipaypublickey
      callbackNotifyUrl: yourcallbacknotifyurl
      webReturnUrl: yourwebreturnurl
    weixin: # 微信支付
      appId: yourappid
      mchId: yourmchid
      apiSecret: yourapisecret
      # cat apiclient_cert.p12 | base64 -w 0
      apiPkcs12Cert: yourapipkcs12cert
      apiDomainString: yourdomainString
      callbackNotifyUrl: yourcallbacknotifyurl
```


## 起步
1. [Gradle](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Gradle "Gradle")
    - [CheckStyle](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Gradle#checkstyle "CheckStyle")
    - [FindBugs](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Gradle#findbugs "FindBugs")
    - [Cobertura OR Jacoco](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Gradle#cobertura-or-jacoco "Cobertura OR Jacoco")

2. [开发流程](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework "开发流程")
    - [国际化](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#%E5%9B%BD%E9%99%85%E5%8C%96 "国际化")
    - [数据校验](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#%E6%95%B0%E6%8D%AE%E6%A0%A1%E9%AA%8C "数据校验")
    - [安全框架](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#%E5%AE%89%E5%85%A8%E6%A1%86%E6%9E%B6 "安全框架")
        - [Spring Security](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#spring-security "Spring Security")
        - [JWT](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#jwt "JWT")
    - [缓存](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#%E7%BC%93%E5%AD%98 "缓存")
    - [基础服务](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#%E5%B8%B8%E7%94%A8%E6%9C%8D%E5%8A%A1 "基础服务")
        - [FTP](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#ftp "FTP")
        - [Email](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#email "Email")
        - [SMS](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#sms "发送短信")
        - [APP推送](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#app%E6%8E%A8%E9%80%81 "极光推送")
        - [位置服务](https://github.com/aaric/spring-boot-2-achieve/wiki/Framework#%E4%BD%8D%E7%BD%AE%E6%9C%8D%E5%8A%A1 "高德地图")

3. [编程开发与持续集成工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development "编程开发与持续集成工具")
    - [Git: 版本控制工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Git "Git")
    - [Gradle: 自动化构建工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Gradle "Gradle")
    - [Jira: 项目管理工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Jira "Jira")
    - [Nexus: Maven仓库](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Nexus "Nexus")
    - [Jenkins: 开源CI&CD工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Jenkins "Jenkins")
    - [SonarQube: 代码质量管理工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-SonarQube "SonarQube")
    - [Docker: 应用容器引擎](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Docker "Docker")
    - [Harbor: Docker Registry Server](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Harbor "Harbor")
    - [Kubeadm: Kubernetes安装工具](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-Kubeadm-Flannel "Kubeadm")
    - [PostgreSQL: 关系型数据库管理系统（ORDBMS）](https://github.com/aaric/spring-boot-2-achieve/wiki/Development-DB-Postgres "Postgres")


## 考虑应用与服务器安全
1. [渗透测试开发建议](https://github.com/aaric/spring-boot-2-achieve/wiki/Security#%E6%B8%97%E9%80%8F%E6%B5%8B%E8%AF%95 "渗透测试")
2. [等级保护服务器建议](https://github.com/aaric/spring-boot-2-achieve/wiki/Security#%E7%AD%89%E7%BA%A7%E4%BF%9D%E6%8A%A4 "等级保护")


## FQA
1. [为什么要建立在一个框架上面协同开发？](https://github.com/aaric/spring-boot-2-achieve/wiki/FQA "FQA")
2. [为什么要使用可持续集成工具和质量管理工具？](https://github.com/aaric/spring-boot-2-achieve/wiki/FQA "FQA")
