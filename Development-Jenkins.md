![Jenkins Logo](https://github.com/aaric/spring-boot-2-achieve/raw/master/docs/images/pipeline-jenkins.png)

> Jenkins是一个开源软件项目，是基于Java开发的一种持续集成工具，用于监控持续重复的工作，旨在提供一个开放易用的软件平台，使软件的持续集成变成可能。Jenkins推出了BlueOcean UI，其目的就是让程序员执行任务时，降低工作流程的复杂度和提升工作流程的清晰度。


(待完善...)


## 附录一：Jenkins检查更新站点问题
```bash
# 修改检查网络配置，切换google为baidu
sh> sudo vim /var/lib/jenkins/updates/default.json
# 设置默认清华大学更新站点
sh> sudo vim /var/lib/jenkins/hudson.model.UpdateCenter.xml
///vim
<?xml version='1.1' encoding='UTF-8'?>
<sites>
  <site>
    <id>default</id>
    <url>https://mirrors.tuna.tsinghua.edu.cn/jenkins/updates/update-center.json</url>
  </site>
</sites>
///
```


## 附录二：解决`Got permission denied while trying...`问题
```bash
# https://blog.mkowalski.net/2018/01/22/build-docker-images-with-jenkins-running-in-docker/
sh> sudo usermod -aG docker jenkins # Reboot Or ReLogin
sh> getent group docker # cat /etc/group | grep docker
```


## 附录三：国内站点hpi文件离线下载
```bash
# Rule:
#   https://mirrors.tuna.tsinghua.edu.cn/jenkins/plugins/_name_/_version_/_name_.hpi
# 1._name_: 插件名称，例如：https://plugins.jenkins.io/mailer，即：mailer
# 2._version_: 插件版本，例如：1.25
sh> wget https://mirrors.tuna.tsinghua.edu.cn/jenkins/plugins/mailer/1.25/mailer.hpi -O mailer-1.25.hpi
```

## 附录四：GitLab Webhooks设置
1. Jenkins依赖插件
    - Gitlab Hook Plugin
    - Build Authorization Token Root Plugin
2. GitLab配置
    - Sidebar Location: Settings -> Integrations
    - Token Generate: `openssl rand -hex 10`
    - Webhooks URL Template: `http://jenkins.incarcloud.com/buildByToken/buildWithParameters?job=JOB_NAME&token=TOKEN_NAME`
